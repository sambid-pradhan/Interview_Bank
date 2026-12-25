# Vector Database Questions

- [Explain the trade-offs between different vector database options](#explain-the-trade-offs-between-different-vector-database-options)

## Explain the trade-offs between different vector database options

### Short Answer

I choose a vector database by balancing retrieval quality, latency, scale, metadata filtering, consistency, security, operational complexity, and total cost of ownership. I start with the simplest option that meets the workload: pgvector for an existing PostgreSQL application, a managed vector service for fast production delivery, Qdrant for filtered or self-hosted RAG, Milvus for very large distributed workloads, and search engines when hybrid keyword and vector search is central. I validate the shortlist with production-like benchmarks at the same recall target.

### Categories of Solutions

| Category | Examples | Main strength |
| --- | --- | --- |
| Dedicated vector databases | Pinecone, Qdrant, Milvus, Weaviate | Vector search at scale |
| Existing database extensions | PostgreSQL + pgvector, MongoDB Atlas Vector Search | Vectors and application data together |
| Search engines | Elasticsearch, OpenSearch, Azure AI Search | Keyword, vector, filtering, and ranking |
| Embedded libraries | FAISS, Chroma, LanceDB | Local development and custom retrieval |

### Comparison of Popular Options

| Option | Key strength | Main trade-off | Good fit |
| --- | --- | --- | --- |
| pgvector | SQL, ACID, joins, existing operations | Vector scaling competes with database workloads | Existing PostgreSQL applications |
| Pinecone | Fully managed and low operational burden | Vendor dependency and less infrastructure control | Managed production RAG |
| Qdrant | Flexible deployment and metadata filtering | Self-hosting requires operations | Filtered, multi-tenant RAG |
| Milvus | Distributed architecture and many indexes | Higher deployment complexity | Large-scale vector workloads |
| Weaviate | Vector-first hybrid search and integrations | Additional configuration and infrastructure | Semantic and hybrid search |
| Elasticsearch/OpenSearch | Mature full-text search and filtering | Cluster resource and management overhead | Enterprise hybrid search |
| Azure AI Search | Azure integration and semantic ranking | Azure dependency and service tiers | Azure-native enterprise RAG |
| Chroma | Simple developer experience | Production scaling needs evaluation | Prototypes and local RAG |
| FAISS | Flexible CPU/GPU similarity search | Not a complete database management layer | Custom or offline retrieval |

FAISS is a similarity-search library rather than a standalone database, so application code must provide storage, metadata, authorization, replication, and operations.

### Architecture Decision Guide

```mermaid
flowchart TD
    A[Vector search requirement] --> B{Already using PostgreSQL?}
    B -->|Yes, moderate scale| C[Evaluate pgvector]
    B -->|No| D{Managed service preferred?}
    D -->|Yes| E[Evaluate managed vector database]
    D -->|No| F{Large distributed workload?}
    F -->|Yes| G[Evaluate Milvus or equivalent]
    F -->|No| H{Hybrid keyword search central?}
    H -->|Yes| I[Evaluate search engine or hybrid vector database]
    H -->|No| J[Evaluate Qdrant or another focused vector database]
```

### Important Technical Trade-offs

#### Latency, Recall, and Indexing

| Index | Speed | Recall | Trade-off |
| --- | --- | --- | --- |
| Flat/exact | Slower at scale | Exact | Scans all candidates |
| HNSW | Fast | Typically high | Graph memory overhead |
| IVF | Fast when tuned | Tunable | Requires training and cluster selection |
| IVF-PQ | Fast and memory-efficient | Potentially lower | Compression can reduce precision |
| Disk-based ANN | Workload-dependent | Tunable | SSD I/O and cache behavior |

The database choice cannot be separated from index settings, hardware, filters, and recall targets.

#### Memory and Cost

For 10 million 1,536-dimensional Float32 vectors:

```text
10,000,000 × 1,536 × 4 bytes = 61.44 GB raw vectors
```

This excludes metadata, indexes, replicas, backups, and operational overhead. FP16, INT8, or product quantization can lower storage, but may affect recall. Managed pricing and self-hosted infrastructure should both include engineering, backup, monitoring, and incident-response costs.

#### Metadata Filtering and Authorization

Post-filtering can be unsafe and reduce recall: retrieve global top-k first, then filter by tenant, and too few authorized results may remain. Prefer database-supported pre-filtering or permission-aware search where possible.

For enterprise RAG, benchmark filtered recall and enforce authorization before content reaches the reranker or LLM. Measure tenant isolation, ACL filtering, deletion, updates, and index behavior—not just unfiltered nearest-neighbor latency.

#### Managed Versus Self-Hosted

| Factor | Managed | Self-hosted |
| --- | --- | --- |
| Setup | Easier | More engineering effort |
| Infrastructure control | Limited | Greater |
| Scaling | Provider-assisted or automatic | Team-managed |
| Maintenance | Lower | Backups, upgrades, monitoring, and DR are your responsibility |
| Data residency | Limited to supported regions | More deployment flexibility |
| Cost | Usage or subscription | Infrastructure plus engineering cost |
| Customization | Provider-dependent | Greater |

Self-hosting is not automatically cheaper once operations and reliability requirements are included.

### Hybrid Search

When exact terms, identifiers, or lexical matching matter, combine vector search with keyword search:

```mermaid
flowchart LR
    A[User query] --> B[Vector search]
    A --> C[BM25 keyword search]
    B --> D[Merge and deduplicate]
    C --> D
    D --> E[Score fusion or RRF]
    E --> F[Reranker]
    F --> G[Final results]
```

Weaviate, Elasticsearch, OpenSearch, and Azure AI Search are attractive candidates when full-text search, filtering, and ranking are first-class requirements. Hybrid search is not exclusive to those systems; it must still be benchmarked on the workload.

### How to Benchmark Candidates

Use the same embeddings, corpus, chunking, query set, hardware budget, and target recall. Measure:

| Metric | What it measures |
| --- | --- |
| Recall@K and NDCG@K | Retrieval quality and ranking |
| P95/P99 latency | Tail search performance |
| QPS | Sustained throughput |
| Ingestion throughput | Insert and update speed |
| Index-build time | Time to create or rebuild indexes |
| Filtered recall | Quality under tenant and metadata filters |
| Data freshness | Time until updates become searchable |
| Memory and CPU | Infrastructure requirements |
| Cost per 1,000 queries | Operational efficiency |

Also test high availability, disaster recovery, consistency, concurrent reads and writes, deletion, tenant isolation, embedding-model migration, and end-to-end RAG answer quality. Compare latency at the same recall target; otherwise a lower-quality system may appear faster.

### Initial Selection Guide

| Requirement | Initial candidates |
| --- | --- |
| Existing PostgreSQL application | pgvector |
| Rapid prototype or local retrieval | Chroma or FAISS |
| Managed production with minimal operations | Pinecone or another managed service |
| Self-hosted filtered multi-tenant RAG | Qdrant |
| Large distributed vector workload | Milvus |
| Vector-first hybrid search | Weaviate or Qdrant |
| Existing enterprise search platform | Elasticsearch or OpenSearch |
| Azure-native application | Azure AI Search |
| Custom GPU retrieval engine | FAISS |

These are starting points, not universal rankings. Several options overlap, so the final decision should come from a workload benchmark and operational review.

### Interview Perspective

> I evaluate vector databases across retrieval quality, latency, scalability, filtering, consistency, security, operational complexity, and total cost. If the application already uses PostgreSQL and has moderate requirements, I start with pgvector. For managed production I evaluate a managed vector service; for self-hosted filtered and multi-tenant RAG I consider Qdrant; for large distributed workloads I evaluate Milvus; and for hybrid search I consider Weaviate, Elasticsearch, OpenSearch, or Azure AI Search. I benchmark recall, P99 latency, QPS, filtered recall, ingestion, freshness, memory, and cost using the same data and target recall. I choose the simplest solution that meets the quality, scale, security, and operational requirements.
