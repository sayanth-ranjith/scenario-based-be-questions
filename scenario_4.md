# Scenario-Based Interview Question #4
## Database CPU Spikes Every Hour (Cache Stampede)

### Scenario

You own a **Spring Boot** product service behind a load balancer, running **10 pods**. It uses **Redis** as a cache in front of **PostgreSQL**.

The homepage calls `GET /products/trending`. The result is cached in Redis under the key `trending-products` with a **TTL of 1 hour**. The query behind it is heavy: it joins several tables and takes about **2 seconds**.

Traffic is around **3,000 requests per second**, and the cache hit rate is **99.9%**.

Every hour, at almost the same minute:

- Database CPU jumps from **20% to 100%**
- p99 latency of the whole service goes from **50 ms to 15 seconds**
- The DB connection pool is exhausted and other unrelated endpoints start timing out
- After 30–60 seconds everything recovers by itself

No deployment happened, and traffic is flat during these spikes.

```text
Clients (3,000 req/s)
        |
  Load Balancer
        |
  Product Service (10 pods)
     |          |
   Redis    PostgreSQL
```

## Interview Question

> **What is happening, how would you confirm it, and how would you fix it so it never happens again?**

---

# Answer

This is a classic **cache stampede** (also called **thundering herd** or **dog-piling**).

The cache is not failing. It is doing exactly what it was told: expire the key after one hour. The problem is **what happens in the gap between "key expired" and "new value written"**.

---

# 1. What Is Actually Happening

```text
10:59:59  trending-products in Redis       -> all requests hit cache
11:00:00  key expires
11:00:00  request 1 misses -> runs the 2s query
11:00:00  request 2 misses -> runs the 2s query
  ...      (3,000 requests per second keep arriving)
11:00:02  request 1 finally writes the cache
```

In those **2 seconds**, about **6,000 requests** all miss the cache and **all run the same heavy query**.

```text
3,000 req/s x 2 s = ~6,000 identical queries
```

Then it gets worse:

1. 6,000 heavy queries saturate DB CPU.
2. The query that used to take 2s now takes 20s because the DB is overloaded.
3. The gap before the cache is refilled becomes longer, so **even more** requests miss.
4. All DB connections are busy, so **unrelated endpoints** that also need the DB start timing out.
5. Eventually one query finishes, the cache is written and the system recovers by itself.

A **popular key + expensive load + high traffic** is the perfect recipe for a stampede.

---

# 2. How to Confirm It

Don't guess. Show evidence that lines up with the TTL.

| Signal | What you expect to see |
|---|---|
| Redis metrics | Cache **miss** count spikes at the same minute every hour |
| DB metrics | Same query (`pg_stat_statements` / slow query log) executed thousands of times in a few seconds |
| Connection pool (HikariCP) | `active` connections at max, `pending` threads climbing |
| Timing | Spikes happen exactly **TTL** apart from when the key was first written |
| Redis `TTL trending-products` | Counts down to the spike time |

One quick check: temporarily change the TTL in a lower environment. If the spikes move with it, you've confirmed it.

---

# 3. Fixes (from simplest to strongest)

## Fix 1: Single-flight / request coalescing (inside one pod)

Only **one thread per pod** loads the value. Others wait for that same result.

```java
private final ConcurrentHashMap<String, CompletableFuture<List<Product>>> inFlight =
        new ConcurrentHashMap<>();

public List<Product> trending() {
    List<Product> cached = redis.get("trending-products");
    if (cached != null) return cached;

    CompletableFuture<List<Product>> mine = new CompletableFuture<>();
    CompletableFuture<List<Product>> existing = inFlight.putIfAbsent("trending-products", mine);
    if (existing != null) {
        return existing.join();               // someone else is loading, wait for them
    }
    try {
        List<Product> value = repository.loadTrending();   // only this thread hits the DB
        redis.set("trending-products", value, Duration.ofHours(1));
        mine.complete(value);
        return value;
    } catch (RuntimeException e) {
        mine.completeExceptionally(e);
        throw e;
    } finally {
        inFlight.remove("trending-products", mine);       // always clean up
    }
}
```

In Spring, `@Cacheable(sync = true)` gives you this per-JVM behaviour. Caffeine's `LoadingCache` does it by default.

**Result:** 6,000 queries → **10 queries** (one per pod).

**Limit:** it only protects within a single pod. With 10 pods you still get 10 loads, and with 100 pods you get 100.

---

## Fix 2: Distributed lock (across all pods)

Only **one pod in the whole cluster** rebuilds the cache.

```text
SET lock:trending-products <podId> NX PX 10000
```

- The pod that gets the lock runs the query and refreshes the cache.
- Other pods either **wait briefly and re-read the cache**, or **serve the old value** (see Fix 3).
- Always set a lock **expiry** (`PX`), so a crashed pod doesn't hold the lock forever.
- Release it only if you still own it (compare the value before deleting, usually in a Lua script). Redisson's `RLock` handles this for you.

**Result:** 6,000 queries → **1 query**.

---

## Fix 3: Serve stale while revalidating (soft TTL + hard TTL)

Never let the key truly disappear while it's hot. Store the value with a **logical expiry** inside it, and keep the Redis TTL longer.

```json
{
  "value": [ ... ],
  "softExpiresAt": "2026-12-16T11:00:00Z"
}
```

```text
Redis TTL (hard)  = 2 hours
softExpiresAt     = 1 hour
```

- Before `softExpiresAt`: return the value.
- After `softExpiresAt`: **return the old value immediately**, and let **one** caller (using the lock from Fix 2) refresh it in the background.
- Users never wait for the 2-second query. Being a few seconds stale is fine for "trending products".

---

## Fix 4: Refresh-ahead / scheduled warm-up

For a small number of known hot keys, don't wait for anyone to miss.

```java
@Scheduled(fixedRate = 50, timeUnit = TimeUnit.MINUTES)
@SchedulerLock(name = "refreshTrending")   // ShedLock: only one pod runs it
public void refreshTrending() {
    redis.set("trending-products", repository.loadTrending(), Duration.ofHours(1));
}
```

The key is refreshed **before** it expires, so it never misses.

---

## Fix 5: TTL jitter (for many keys expiring together)

If you cache **thousands** of keys that were all written at startup with the same TTL, they all expire at the same moment.

```java
Duration ttl = Duration.ofMinutes(60 + ThreadLocalRandom.current().nextInt(0, 10));
```

Spreading expiry over 10 minutes spreads the load. Jitter alone does **not** fix a single hot key, though. You still need Fix 1–4 for that.

---

## Fix 6: Protect the database regardless

Even with a good cache, assume it will fail one day.

- **Bulkhead:** give the heavy query its own small connection pool or a semaphore, so it can't starve other endpoints.
- **Statement timeout:** stop runaway queries from holding connections forever.
- **Optimise the query itself:** a materialized view, a precomputed summary table or a better index can turn 2s into 50ms. A cheaper load makes the stampede window much smaller.

---

# 4. Which Fix Would I Actually Choose?

| Situation | Choice |
|---|---|
| One or a few very hot keys, staleness OK | **Stale-while-revalidate + distributed lock** (Fix 2 + 3), or scheduled refresh (Fix 4) |
| Many keys, moderate traffic | **Single-flight per pod** (`@Cacheable(sync = true)`) + **TTL jitter** |
| Data must never be stale | Distributed lock, others wait briefly and re-read. Accept a small latency hit. |
| Always | Bulkhead + statement timeout on the DB side |

For this scenario: **stale-while-revalidate with a Redis lock**, plus **single-flight per pod**, plus a **bulkhead** on the heavy query.

---

# What Interviewers Are Evaluating

- Do you recognise the pattern from the **symptom timing** (exactly every TTL)?
- Do you explain **why** it cascades (slower DB → longer gap → more misses)?
- Do you confirm with **metrics** before fixing?
- Do you know the difference between **per-JVM** and **cluster-wide** protection?
- Do you think about **staleness trade-offs** for the business?
- Do you protect the **database** even if the cache layer fails?

---

# Key Interview Statement

> A cache doesn't just reduce load, it **hides** load. When a hot key expires, all that hidden load hits the database at the same instant. The fix is to make sure **only one caller rebuilds a value**, and ideally that **nobody waits** while it's being rebuilt.

---

# Key Takeaways

```text
Spikes exactly every TTL              -> suspect cache stampede
One pod, many threads                 -> single-flight (sync = true, Caffeine)
Many pods                             -> distributed lock (Redis SET NX PX, Redisson)
Staleness acceptable                  -> soft TTL + serve stale + background refresh
Known hot keys                        -> scheduled refresh-ahead
Many keys written together            -> TTL jitter
Always                                -> bulkhead + timeouts + cheaper query
```

---

# Follow-up Challenge

> You implemented a Redis distributed lock. The pod holding the lock does a **long GC pause of 15 seconds**. The lock's expiry is **10 seconds**, so another pod acquires the lock and starts loading too. When the first pod wakes up, it writes **older data** over the newer value.
>
> How do you prevent this? (Hint: think about **fencing tokens**, or why the cache write should compare versions instead of blindly overwriting.)
