# Scenario-Based Interview Question #3
## Choosing Between MongoDB and SQL

### Scenario

You are the backend engineer designing a new **Spring Boot** service. Your team lead asks you to pick the primary datastore.

Half the team says *"Just use PostgreSQL, it's safe."*
The other half says *"MongoDB is faster and schema-less, let's use that."*

## Interview Question

> **When would you choose MongoDB over a relational (SQL) database, and when would you not?**
> **How do you justify the decision?**

---

# Answer

The right answer is **never "MongoDB is faster" or "SQL is always safer."**
The choice depends on the **shape of the data**, the **access patterns**, the **consistency requirements**, and the **scaling needs**.

I decide by asking a fixed set of questions about the workload.

---

# 1. The Decision Questions

| Question | Points to SQL | Points to MongoDB |
|---|---|---|
| What does the data look like? | Well-defined, stable, tabular | Nested, hierarchical, or varies record to record |
| How is data read? | Ad-hoc queries, joins across many entities, reporting | Mostly "fetch one aggregate by id" (an order with its items, a user profile) |
| How strict is consistency? | Multi-row / multi-table ACID transactions are core (money, inventory, ledgers) | Most writes touch one document; eventual consistency is acceptable in places |
| How often does the schema change? | Rarely; migrations are fine | Frequently; different versions of records must coexist |
| How will it scale? | Vertical scaling + read replicas is enough | Very high write volume, needs horizontal scaling (sharding) |
| Relationships? | Many-to-many, heavily related data | Data is mostly self-contained; relationships are few |

---

# 2. When I Choose SQL (PostgreSQL / MySQL / Oracle)

- **Financial data** — payments, ledgers, account balances.
- **Strong relationships** — orders ↔ customers ↔ products ↔ invoices, with integrity enforced by **foreign keys**.
- **Complex reporting** — ad-hoc `JOIN`s, `GROUP BY`, window functions, BI tools.
- **Strict constraints** — `UNIQUE`, `CHECK`, `NOT NULL` enforced by the database, not just the application.
- **Stable schema** that the business understands as tables.

> SQL gives you **data integrity by default**. You must *opt out* of safety.

---

# 3. When I Choose MongoDB

- **Flexible / polymorphic data** — each record can have different fields.
- **Aggregate-oriented access** — the whole object is read and written together, so storing it as one document avoids joins.
- **Rapidly evolving schema** — new fields can be added without a migration; old and new documents coexist.
- **High write throughput and horizontal scale** — built-in sharding and replica sets.
- **Naturally JSON data** — events, logs, API payloads, user-generated content.

> MongoDB gives you **flexibility and scale by default**. You must *opt in* to safety (schema validation, transactions, write concerns).

---

# 4. Important Clarifications Interviewers Look For

- **"MongoDB has no transactions" is outdated.** Multi-document ACID transactions exist since MongoDB 4.0 (4.2 for sharded clusters). But they cost performance, so good Mongo design keeps related data in **one document**, where writes are atomic anyway.
- **"Schema-less" does not mean "no schema."** The schema moves into the application (and optionally `$jsonSchema` validation). Someone still has to own it.
- **Joins exist (`$lookup`) but are not the point.** If you need joins everywhere, you probably modelled for SQL and should use SQL.
- **PostgreSQL has `JSONB`.** If you only need a *few* flexible fields inside otherwise relational data, Postgres + `JSONB` may beat introducing a second database.
- **Polyglot persistence is normal.** A system can keep payments in SQL and the product catalog in MongoDB.

---

# Example 1: E-Commerce Product Catalog

### Interview Question

> You are building the product catalog for an e-commerce platform selling **phones, laptops, clothing, and furniture**.
> A phone has `ram`, `storage`, `screenSize`. A shirt has `size`, `fabric`, `fit`. A sofa has `material`, `seats`, `dimensions`.
> New categories are added every month. The product page loads **one product with all its details** and is read millions of times a day.
>
> **Why would you choose MongoDB instead of SQL here?**

### Answer

**The problem with SQL here**

Every option for variable attributes is painful in a relational model:

```text
Option A: One wide table          -> hundreds of mostly-NULL columns
Option B: One table per category  -> new table + migration + new code every month
Option C: EAV (entity-attribute-value)
          product_attributes(product_id, attr_name, attr_value)
          -> loses types, needs many joins/pivots, hard to index and query
```

**Why MongoDB fits**

Each product is stored as **one self-contained document**, with only the fields it needs:

```json
{
  "_id": "SKU-1001",
  "category": "phone",
  "name": "Galaxy X",
  "price": 54999,
  "attributes": { "ram": "8GB", "storage": "256GB", "screenSize": 6.5 },
  "images": ["front.jpg", "back.jpg"],
  "variants": [
    { "color": "black", "stock": 12 },
    { "color": "blue",  "stock": 4 }
  ]
}
```

```json
{
  "_id": "SKU-2001",
  "category": "shirt",
  "name": "Oxford Shirt",
  "price": 1499,
  "attributes": { "size": "M", "fabric": "cotton", "fit": "slim" }
}
```

Justification:

1. **Polymorphic data** — phones and shirts live in the same collection with different fields. No NULL columns, no EAV.
2. **New category = no migration** — the catalog team can add attributes without a schema change and redeploy.
3. **Read pattern matches the document** — the product page fetches one document by `_id`. No joins across images, variants and attributes.
4. **Indexes still work** — e.g. a compound index on `category` + `attributes.ram`, or a wildcard index on `attributes.$**` for filtering.
5. **Read scale** — replica sets serve the heavy read traffic.

**What stays in SQL**

Orders, payments and the final stock reservation stay in a relational DB, because they need **multi-entity ACID transactions**. The catalog is read-heavy and flexible; the checkout is transactional and strict.

> **Key interview line:** *"I chose MongoDB because the data is polymorphic and read as a whole aggregate. I kept checkout in SQL because it needs cross-entity transactions."*

---

# Example 2: IoT Device Telemetry / Activity Events

### Interview Question

> You are building a backend for **50,000 smart meters**. Each device sends a reading every **10 seconds**.
> Different device models send different fields (some send `voltage` and `current`, newer ones also send `powerFactor` and `temperature`).
> Data older than **90 days** should be deleted automatically. The dashboard shows the last 24 hours for one device.
>
> **Why would you choose MongoDB instead of SQL here?**

### Answer

**Understand the load first**

```text
50,000 devices x 6 readings/min = 300,000 writes/min ≈ 5,000 writes/sec
Per day ≈ 432 million readings
```

This is a **write-heavy, append-only, ever-growing** workload.

**The problem with SQL here**

- A single relational primary becomes the write bottleneck; scaling usually means vertical scaling or manual partitioning/sharding.
- New device models with new fields need `ALTER TABLE` on a huge table.
- Deleting old rows (`DELETE WHERE ts < now() - 90 days`) on billions of rows is expensive unless you set up and maintain partitioning.
- We don't need joins or multi-row transactions — every reading is independent.

**Why MongoDB fits**

```json
{
  "deviceId": "MTR-55021",
  "model": "v2",
  "ts": "2026-12-14T10:15:20Z",
  "voltage": 231.4,
  "current": 5.2,
  "powerFactor": 0.97,
  "temperature": 41.3
}
```

Justification:

1. **Horizontal write scaling** — shard the collection on `deviceId` (or a hashed key) so writes spread across shards instead of hitting one primary.
2. **Flexible fields per device model** — v1 and v2 readings coexist without migrations.
3. **Automatic expiry** — a **TTL index** on `ts` (`expireAfterSeconds: 7776000`) deletes data older than 90 days with no cron job.
4. **Time-series collections** (MongoDB 5.0+) store readings in compressed buckets, reducing storage and speeding up time-range queries.
5. **Query matches the model** — "last 24 hours for one device" is an indexed range query on `{ deviceId: 1, ts: -1 }`. No joins.
6. **No cross-document transactions needed** — each reading is a single, atomic document insert.

**What stays in SQL**

Customer accounts, billing and tariffs stay relational — they need integrity and transactions. Telemetry is high-volume, independent and disposable; billing is low-volume and must be correct.

> **Key interview line:** *"I chose MongoDB because the workload is append-only, write-heavy and needs to scale horizontally, with no joins or multi-row transactions. TTL indexes handle retention for free."*

---

# What Interviewers Are Evaluating

- Do you decide based on **data shape and access patterns**, not hype?
- Do you know MongoDB's real trade-offs (transactions, schema ownership, joins)?
- Do you know SQL's alternatives (`JSONB`, partitioning) before switching databases?
- Can you propose **polyglot persistence** instead of one database for everything?

---

# Key Takeaways

```text
Relational, transactional, join-heavy, stable schema   -> SQL
Aggregate-oriented, polymorphic, write-heavy, scaling  -> MongoDB
Mostly relational + a few flexible fields              -> SQL with JSONB
Different parts of the system have different needs     -> Use both
```

---

# Follow-up Challenge

> Your team chose MongoDB for the order service. Six months later, the business wants **monthly revenue reports by region, category and customer segment**, and **refunds must update the order, payment and inventory atomically**.
>
> Was MongoDB the wrong choice? What would you do now — multi-document transactions, a CDC pipeline into a SQL/analytics store, or a migration?
