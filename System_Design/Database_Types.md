# Database Types for System Design

> **Interview definition:** A database is a system for storing, retrieving, and updating data. In system design, choose a database by the application's access patterns, consistency and transaction requirements, scale, latency targets, and operational constraints.

![Database selection starts from the dominant access pattern and branches into relational, key-value, document, wide-column, graph, time-series, search, and vector models.](assets/database-types-access-patterns.png)

## Mental Model

The useful question is not, "Which database is best?" It is:

> What data will the application store, and how will it read and change that data?

```text
Workload and access patterns
          ↓
Data model and query requirements
          ↓
Transactions and consistency
          ↓
Scale, latency, availability, and durability
          ↓
Operational cost and team experience
          ↓
Choose the simplest database that satisfies the constraints
```

An e-commerce platform may need strongly consistent order updates, fast shopping-cart lookups, flexible product attributes, keyword search, recommendations, and operational metrics. Those workloads have different shapes. A large system may use several storage technologies, but each additional one creates another system to deploy, secure, back up, monitor, and keep synchronized.

## Database Categories Overlap

Database labels describe capabilities and data models, not strict product boundaries.

- PostgreSQL is relational but also supports JSON documents, full-text search, and vector extensions.
- Redis is commonly described as a key-value store, but its values include several data structures.
- DynamoDB is a key-value and document database.
- TimescaleDB adds time-series capabilities to PostgreSQL.
- Elasticsearch supports full-text, structured, and vector search.

"SQL versus NoSQL" is therefore too coarse for a design decision. Compare the exact guarantees and limits of the products being considered.

## 1. Relational Databases

**Examples:** PostgreSQL, MySQL, SQL Server.

A relational database organizes data into tables with defined columns, types, keys, and constraints. Relationships are represented through keys and queried with joins.

Consider users and orders:

| user_id (PK) | name | city |
|---:|---|---|
| 101 | Rahul | Pune |
| 102 | Amit | Mumbai |

| order_id (PK) | user_id (FK) | amount |
|---:|---:|---:|
| 501 | 101 | 2,000 |
| 502 | 101 | 5,000 |
| 503 | 102 | 3,000 |

- A **primary key** uniquely identifies a row.
- A **foreign key** references a row in another table and can enforce referential integrity.
- A **schema** defines columns, types, defaults, and constraints.

```sql
SELECT u.name, o.amount
FROM users AS u
JOIN orders AS o ON o.user_id = u.user_id
WHERE u.user_id = 101;
```

The query uses the relationship between `orders.user_id` and `users.user_id`. Filtering by the stable user ID avoids ambiguity if multiple users share a name.

### Transactions and ACID

Suppose a service transfers 5,000 from Account A to Account B. Deducting from A and crediting B must behave as one logical operation.

```sql
BEGIN;

UPDATE accounts
SET balance = balance - 5000
WHERE account_id = 'A' AND balance >= 5000;

UPDATE accounts
SET balance = balance + 5000
WHERE account_id = 'B';

COMMIT;
```

ACID describes important transaction properties:

- **Atomicity:** all changes commit or none do.
- **Consistency:** a committed transaction preserves declared rules and invariants.
- **Isolation:** concurrent transactions behave according to the selected isolation level.
- **Durability:** committed data survives the failures covered by the database's durability design.

Relational systems commonly use B-tree indexes for ordered lookups, write-ahead logs for recovery, and locks or multi-version concurrency control for concurrent access. Exact behavior varies by database and configuration.

**Good fit:** financial records, orders, inventory, identity, access control, and data with important cross-entity constraints.

**Trade-offs:** joins and distributed transactions become harder across shards; schema migrations require planning; a poorly chosen index or query can still perform badly.

## 2. Key-Value Databases

**Examples:** Redis, Amazon DynamoDB. Memcached is primarily a distributed cache rather than a durable general-purpose database.

A key-value store retrieves a value through a unique key:

```text
"session:abc123" → {"user_id": 101, "role": "admin"}
"cart:101"       → {"items": [42, 87], "total": 3500}
```

```redis
SET session:abc123 '{"user_id":101,"role":"admin"}' EX 3600
GET session:abc123
```

Direct lookup is efficient because the application already knows the key. Some implementations use hash tables internally, but it is unsafe to generalize every distributed key-value database as a single in-memory hash table. Partitioning, replication, persistence, indexes, and consistency rules differ by product.

A simple key-value access pattern is not naturally suited to a request such as:

> Find every Pune user with income above 50,000 who placed at least five orders.

Supporting that query requires secondary indexes, additional materialized keys, a scan, or another database.

**Good fit:** caches, sessions, shopping carts, rate-limit counters, feature flags, idempotency keys, and direct entity lookup.

**Trade-offs:** access is often key-oriented; hot keys can overload one partition; in-memory storage is expensive; durability and transaction guarantees vary.

## 3. Document Databases

**Examples:** MongoDB, Couchbase.

A document database stores structured documents, typically in a JSON-like representation such as BSON. Documents can contain nested objects and arrays.

```json
{
  "product_id": 101,
  "name": "Running shoes",
  "price": 2000,
  "attributes": {
    "sizes": [8, 9, 10],
    "color": "black"
  }
}
```

```json
{
  "product_id": 102,
  "name": "Laptop",
  "price": 80000,
  "attributes": {
    "memory": "16 GB",
    "storage": "512 GB"
  }
}
```

Both products can live in one collection even though their attributes differ. Unlike an opaque key-value store, a document database understands fields inside the value and can index and query them.

```javascript
db.products.find({
  "attributes.memory": "16 GB",
  price: { $lt: 100000 }
})
```

### Embedding or referencing

Document modeling still requires a relationship decision:

- **Embed** related data when it is bounded, generally read together, and owned by the parent document.
- **Reference** data when it grows without bound, changes independently, or participates in complex many-to-many relationships.

"Schema flexible" does not mean "schema free." Applications still depend on field names, types, validation, and migration rules. Uncontrolled document shapes move schema problems into application code.

**Good fit:** product catalogs, content management, user profiles, configuration, and aggregates naturally read as one object.

**Trade-offs:** duplication can make updates harder; cross-document constraints and joins may be limited or more expensive; large unbounded documents create operational problems.

## 4. Wide-Column Databases

**Examples:** Apache Cassandra, Apache HBase, Google Cloud Bigtable.

Wide-column systems store distributed, sparse rows organized around partition and clustering keys. They are designed for large workloads with known queries, not for arbitrary relational joins.

For a messaging system, a dominant query might be:

> Return the latest 50 messages from conversation 101.

```sql
CREATE TABLE messages_by_conversation (
    conversation_id UUID,
    time_bucket DATE,
    message_timestamp TIMESTAMP,
    message_id UUID,
    body TEXT,
    PRIMARY KEY (
        (conversation_id, time_bucket),
        message_timestamp,
        message_id
    )
) WITH CLUSTERING ORDER BY (message_timestamp DESC);
```

In this Cassandra example:

- The **partition key** `(conversation_id, time_bucket)` determines data placement.
- The **clustering columns** order rows and make them unique inside the partition.
- The time bucket prevents a busy conversation from growing into one unbounded partition.

```mermaid
flowchart LR
    Q[Latest messages for conversation 101] --> P[Partition key: conversation + day]
    P --> N[Responsible replicas]
    N --> R[Rows ordered by timestamp DESC]
    R --> L[Return first 50]
```

Cassandra data modeling is query-driven. It is normal to duplicate data into different tables to serve different queries without joins.

Its write path uses a commit log and an in-memory memtable; flushed data becomes immutable SSTables that are later compacted. This log-structured approach supports high write throughput, but compaction consumes I/O and storage headroom.

**Good fit:** messaging timelines, event ingestion, IoT data, activity feeds, and high-volume workloads with stable query patterns.

**Trade-offs:** query-first modeling and denormalization; limited joins; hot or oversized partitions; consistency and compaction require deliberate tuning.

## 5. Graph Databases

**Examples:** Neo4j, Amazon Neptune.

A property graph represents:

- **Nodes:** entities such as people, accounts, or products.
- **Relationships:** directed connections such as `KNOWS`, `PAID`, or `DEPENDS_ON`.
- **Properties:** key-value attributes on nodes and relationships.

```mermaid
graph LR
    ME[Person 101] -->|KNOWS| A[Priya]
    ME -->|KNOWS| B[Arjun]
    A -->|KNOWS| C[Suggested connection]
    B -->|KNOWS| C
```

A connection recommendation query can express a multi-hop pattern directly:

```cypher
MATCH (me:Person {id: 101})-[:KNOWS]->(:Person)-[:KNOWS]->(candidate:Person)
WHERE candidate <> me
  AND NOT (me)-[:KNOWS]->(candidate)
RETURN candidate, count(*) AS mutual_connections
ORDER BY mutual_connections DESC;
```

A relational database can also represent and query graphs. The graph model becomes attractive when variable-depth traversal and relationship patterns dominate the workload. Do not claim that a graph database is automatically faster than SQL; performance depends on data shape, indexes, traversal depth, selectivity, and implementation.

**Good fit:** fraud rings, knowledge graphs, recommendations, identity relationships, network topology, and dependency analysis.

**Trade-offs:** graph partitioning is difficult because traversals cross boundaries; broad traversals can explode in cost; ordinary tabular transactions may be simpler in a relational database.

## 6. Time-Series Databases

**Examples:** InfluxDB, TimescaleDB, Prometheus.

Time-series systems organize timestamped observations. A series is commonly identified by a metric name plus a set of dimensions or labels.

```text
container_cpu_usage{cluster="prod", pod="worker-1"}
```

| Timestamp | Pod | CPU |
|---|---|---:|
| 10:00:00 | worker-1 | 25% |
| 10:00:10 | worker-1 | 32% |
| 10:00:20 | worker-1 | 45% |
| 10:00:30 | worker-1 | 60% |

Monitoring 1,000 pods every 10 seconds produces 100 samples per second for one metric, or 8.64 million samples per day. Real platforms collect many metrics.

Time-series engines optimize for append-heavy ingestion, time-range filtering, aggregation, compression, retention, and downsampling. For example, a platform might keep raw samples for seven days and hourly aggregates for one year.

High-cardinality labels are a common failure mode. A label such as `user_id` or `request_id` can create an enormous number of distinct series and increase memory and index cost.

Prometheus is specialized monitoring storage with a dimensional model; it is not a replacement for a general application database.

**Good fit:** infrastructure metrics, sensor readings, market data, application latency, and operational telemetry.

**Trade-offs:** limited fit for transactional relationships; retention and downsampling affect detail; high series cardinality can overwhelm the system.

## 7. Full-Text Search Engines

**Examples:** Elasticsearch, OpenSearch, Apache Solr.

Search engines retrieve and rank text. They analyze documents into tokens and build an **inverted index**, which maps terms to the documents containing them.

| Term | Posting list |
|---|---|
| `black` | D1, D3 |
| `running` | D1, D2 |
| `shoes` | D1, D2 |
| `jacket` | D3 |

For the query `black running shoes`, the engine finds candidate documents through the posting lists and ranks them. Elasticsearch uses BM25 by default for lexical relevance, incorporating factors such as term frequency, document frequency, and document length.

Search systems also support analyzers, stemming, filters, facets, highlighting, and typo-tolerant techniques. They are commonly maintained as a derived index rather than the sole source of truth for orders or payments.

```mermaid
flowchart LR
    DB[(Primary database)] -->|Change stream or outbox| I[Indexer]
    I --> S[(Search index)]
    U[Search request] --> S
```

This architecture introduces synchronization delay. A product update may commit successfully in the primary database before it appears in search results.

**Good fit:** e-commerce search, document retrieval, log exploration, and enterprise search.

**Trade-offs:** index storage and ingestion cost; relevance tuning; refresh delay; difficult source-of-truth transactions.

## 8. Vector Databases and Vector Search

**Examples:** Qdrant, Milvus, Pinecone, Weaviate, and PostgreSQL with pgvector.

An embedding model converts an item into a high-dimensional vector. Nearby vectors are treated as similar according to a distance or similarity function.

```text
"Footwear suitable for jogging"
               ↓ embedding model
[0.82, 0.15, 0.67, ...]
               ↓ nearest-neighbor search
Running shoes, sports sneakers, gym shoes
```

Common measures include cosine distance, inner product, and Euclidean distance. The correct measure must match how the embedding model was trained and how vectors are normalized.

An exact search compares the query with every candidate and returns exact nearest neighbors. Approximate nearest-neighbor indexes such as HNSW and IVFFlat reduce search work but trade some recall for lower latency. Index build time, memory use, filtering, update patterns, and recall targets matter as much as raw vector count.

Vector search rarely replaces metadata filtering or keyword search. Production retrieval often combines:

1. Tenant, authorization, language, or date filters.
2. Lexical and vector candidate retrieval.
3. Score fusion or reranking.

**Good fit:** retrieval-augmented generation, semantic search, recommendations, image similarity, and duplicate detection.

**Trade-offs:** embedding generation and migration cost; approximate recall; large memory footprint; filter interactions; model changes can require re-embedding.

## Comparison

| Type | Natural access pattern | Main strength | Main caution |
|---|---|---|---|
| Relational | Joins, filters, and transactions | Constraints and flexible structured queries | Cross-shard joins and transactions add complexity |
| Key-value | `key → value` | Simple low-latency lookup | Limited discovery without extra indexes |
| Document | Retrieve and query nested aggregates | Flexible object-shaped data | Duplication and cross-document relationships |
| Wide-column | Partition-key lookup and ordered range | Distributed write scale for known queries | Query-first modeling and hot partitions |
| Graph | Multi-hop relationship traversal | Relationship and path queries | Partitioning and unbounded traversals |
| Time-series | Time range plus labels | Ingestion, compression, retention, aggregation | High cardinality and specialized query model |
| Search | Terms, filters, and relevance ranking | Full-text retrieval | Derived-index synchronization and tuning |
| Vector | Nearest neighbors by embedding | Semantic similarity | Recall, memory, filtering, and embedding lifecycle |

## Polyglot Persistence

Using different databases for different workloads is called **polyglot persistence**.

```mermaid
flowchart TB
    API[Application services]
    SQL[(Relational database<br/>orders and users)]
    KV[(Key-value store<br/>sessions and cache)]
    SEARCH[(Search engine<br/>product discovery)]
    TS[(Time-series store<br/>metrics)]
    VECTOR[(Vector index<br/>semantic retrieval)]

    API --> SQL
    API --> KV
    SQL -->|Outbox or change stream| SEARCH
    API --> TS
    API --> VECTOR
```

This architecture can fit a mature platform, but it should not be the default starting point. Every added data system creates:

- Another consistency boundary
- Backup and restore procedures
- Monitoring, upgrades, and capacity planning
- Security and access-control configuration
- Client libraries and operational expertise
- Failure modes in data synchronization

Start with one primary database when it can satisfy the important workloads. Add a specialized store after measurements show a clear need and after defining how it will be rebuilt or recovered.

## How to Choose in an Interview

Use a requirements-first process:

1. **List the critical entities and operations.** What is written and read?
2. **Write the dominant access patterns.** Include keys, filters, joins, ranges, sorting, traversals, and similarity queries.
3. **Define correctness.** Which operations require transactions, uniqueness, referential integrity, or strong consistency?
4. **Estimate scale.** Data size, read and write rates, item size, growth, and hot-key risk.
5. **Set latency and availability targets.** Include peak load and failure behavior.
6. **Choose a data model and partition key.** Explain how common queries reach data efficiently.
7. **Plan indexes and replicas.** State which queries each index supports and how replication affects consistency.
8. **Explain operations.** Backups, restore testing, schema evolution, observability, and cost.
9. **Prefer the simplest sufficient design.** Introduce another database only for a concrete requirement.

An interview-ready answer might be:

> I would start from the access patterns and correctness requirements rather than choosing SQL or NoSQL by label. Orders and payments need transactions and constraints, so a relational database is a strong default. Sessions with short TTLs may fit a key-value store. Product search may use a derived full-text index, accepting a defined synchronization delay. I would estimate scale and identify partition keys, hot spots, and failure behavior before adding specialized databases. If PostgreSQL with JSONB, full-text search, or pgvector meets the initial workload, I would keep the architecture simpler until measurements justify another system.

## Common Misconceptions

### Is NoSQL always faster than SQL?

No. Performance depends on the query, data model, indexes, partitioning, hardware, consistency settings, and implementation. A primary-key lookup in PostgreSQL can be faster than a badly partitioned NoSQL query.

### Can relational databases scale horizontally?

Yes. Read replicas, application-level sharding, extensions, and distributed SQL systems provide horizontal scaling. The complexity appears in cross-shard joins, transactions, rebalancing, and global constraints.

### Does NoSQL mean no transactions or eventual consistency?

No. Many non-relational databases offer transactions or configurable consistency with product-specific scope and limits. Read the actual guarantee instead of inferring it from the category.

### Does a flexible schema remove migrations?

No. When document shape changes, applications, indexes, validation, and old records still need compatibility or migration handling.

### Should search or cache be the source of truth?

Usually not. Caches are disposable accelerators, and search indexes are commonly rebuildable views of authoritative data. Some systems legitimately use them differently, but durability and consistency must be designed explicitly.

### When should a specialized database be introduced?

When a demonstrated workload cannot meet its requirements economically or reliably with the current system, and the benefit outweighs the operational and consistency cost.

## Common Mistakes

- Choosing a database from popularity rather than access patterns.
- Saying "NoSQL scales" without explaining the partition key and query path.
- Using Redis as the only durable store without evaluating persistence and recovery guarantees.
- Allowing unbounded embedded arrays in documents.
- Creating a Cassandra partition that grows forever.
- Treating high-cardinality values as time-series labels.
- Making a search index authoritative without a consistency design.
- Assuming approximate vector search always returns the exact nearest neighbors.
- Adding several databases before the workload requires them.
- Ignoring backups, restores, migrations, and team experience.

## Check Your Understanding

### 1. A messaging application retrieves the latest 50 messages for a conversation. What is a reasonable wide-column design?

<details>
<summary>Answer</summary>

Partition by conversation plus a bounded time bucket, then cluster by message timestamp in descending order. The exact database choice still depends on scale, consistency, and operational requirements.

</details>

### 2. Why is a document database different from a basic key-value store?

<details>
<summary>Answer</summary>

A document database understands fields inside the document and supports field-level indexes and queries. A basic key-value access pattern retrieves an opaque value through its key.

</details>

### 3. When is a graph database a strong candidate?

<details>
<summary>Answer</summary>

When multi-hop relationships, paths, and graph patterns dominate the workload, such as fraud-ring detection or dependency analysis.

</details>

### 4. Why can a user ID be dangerous as a Prometheus label?

<details>
<summary>Answer</summary>

Every distinct label set creates a separate time series. A user ID may create millions of series and exhaust index or memory capacity.

</details>

### 5. Should a new application deploy a separate vector database immediately?

<details>
<summary>Answer</summary>

Not automatically. If the existing relational database with a vector extension satisfies the initial scale and latency requirements, it is usually the simpler starting point. Introduce a specialized system when measurements justify it.

</details>

## Interview Takeaway

> Model the reads and writes before choosing the storage engine. The best database is the simplest one that meets the workload's correctness, scale, latency, availability, and operational requirements.

Related topics:

- [Checksums and Data Integrity](Checksums.md): detecting corruption in storage and transfer
- [Fault Tolerance](Fault_Tolerance.md): replication, recovery, and failure domains
- [Load Balancing Algorithms](Load_Balancing.md): distributing requests across service instances

## Sources

- [PostgreSQL: JSON types](https://www.postgresql.org/docs/current/datatype-json.html)
- [Redis: Keys and values](https://redis.io/docs/latest/develop/using-commands/keyspace/)
- [MongoDB: Data modeling](https://www.mongodb.com/docs/manual/data-modeling/)
- [Apache Cassandra: Data modeling introduction](https://cassandra.apache.org/doc/stable/cassandra/developing/data-modeling/intro.html)
- [Neo4j: Graph database concepts](https://neo4j.com/docs/getting-started/appendix/graphdb-concepts/)
- [Prometheus: Data model](https://prometheus.io/docs/concepts/data_model/)
- [Elastic: How full-text search works](https://www.elastic.co/docs/solutions/search/full-text/how-full-text-works)
- [pgvector: Vector similarity search for PostgreSQL](https://github.com/pgvector/pgvector)
