# RAG Architecture Questions

- [How do you handle multi-tenant RAG systems?](#how-do-you-handle-multi-tenant-rag-systems)
- [How would you handle documents with tables, charts, and images in a RAG system?](#how-would-you-handle-documents-with-tables-charts-and-images-in-a-rag-system)
- [Explain vector database indexing algorithms](#explain-vector-database-indexing-algorithms)
- [What is reranking and when would you skip it?](#what-is-reranking-and-when-would-you-skip-it)
- [How would you evaluate a RAG system?](#how-would-you-evaluate-a-rag-system)
- [Explain chunking strategies and when to use each](#explain-chunking-strategies-and-when-to-use-each)

## How would you handle documents with tables, charts, and images in a RAG system?

### Short Answer

I would use a multimodal Retrieval-Augmented Generation (RAG) pipeline with layout-aware document parsing. Text, tables, charts, and images need different extraction and indexing strategies: text can be semantically chunked, tables should remain structured, and visual content should be analyzed with optical character recognition (OCR) and vision-language models. I would retrieve searchable summaries or embeddings, fetch the original evidence from object storage, and pass that evidence to a multimodal language model with page-level citations.

### Why Is This Needed?

Naive text extraction often destroys the relationships that make complex documents useful. A table may lose its row and column boundaries, a chart may retain axis labels but lose the relationship between values, and an architecture diagram may become an unsearchable image. Treating every page as plain text therefore reduces retrieval quality and can produce incorrect numerical answers.

### High-Level Architecture

```mermaid
flowchart TD
    A[PDF / Word / PowerPoint] --> B[Layout-aware parsing]
    B --> C[Text]
    B --> D[Tables]
    B --> E[Charts]
    B --> F[Images and diagrams]

    C --> G[Semantic chunks]
    D --> H[Markdown / HTML / JSON]
    E --> I[Vision and data extraction]
    F --> I

    H --> J[Table summaries and row representations]
    I --> K[Visual descriptions and extracted data]
    G --> L[Embeddings]
    J --> L
    K --> L

    L --> M[(Vector database)]
    D --> N[(Object storage)]
    E --> N
    F --> N

    O[User query] --> P[Hybrid retrieval]
    M --> P
    P --> Q[Reranker]
    Q --> R[Fetch original evidence]
    N --> R
    R --> S[Multimodal LLM]
    S --> T[Answer with citations]
```

### Content-Specific Processing

| Content | Extraction | Indexing |
| --- | --- | --- |
| Text | Layout-aware extraction and semantic chunking | Text embeddings with section and page metadata |
| Tables | Markdown, HTML, or structured JSON while preserving headers, units, and footnotes | Table summaries, row-level representations, and the original table |
| Charts | Chart title, axes, legends, data points, trends, and anomalies using a vision model | Chart descriptions and extracted numerical data |
| Images and diagrams | OCR, captioning, and visual relationship extraction | Searchable descriptions or multimodal embeddings |
| Scanned pages | OCR plus layout detection | Content-specific processing with confidence scores |

### Handling Tables

Suppose a report contains this table:

| Year | Revenue | Profit |
| --- | ---: | ---: |
| 2022 | $10M | $2M |
| 2023 | $15M | $3M |
| 2024 | $20M | $5M |

I would preserve it as structured data rather than flattening it into a string such as `Year Revenue Profit 2022 10 2 ...`. I would also generate a concise summary and embed both the summary and useful row-level representations. Every large-table chunk should repeat the column headers and retain units, footnotes, document ID, page number, and bounding-box coordinates.

For the question “What was the profit in 2023?”, retrieval can find the table through its summary or row representation, then fetch the original structured table. The answer is `$3 million`. For filtering, aggregation, or other numerical operations, I would use SQL or a controlled Python execution tool instead of asking the language model to calculate from prose.

### Handling Charts

A vision-language model can extract a chart’s title, chart type, axes, legends, data points, and trends into a structured representation:

```json
{
  "chart_type": "bar_chart",
  "title": "Annual Revenue",
  "x_axis": "Year",
  "y_axis": "Revenue in millions USD",
  "data": {"2022": 10, "2023": 15, "2024": 20},
  "summary": "Revenue doubled between 2022 and 2024."
}
```

I would embed the description and retain the original chart in object storage. If the answer depends on exact values, I would prefer underlying source data over visual estimation, validate extracted numbers where possible, and label uncertain values rather than presenting them as exact.

### Handling Images and Diagrams

For a system architecture diagram, a vision model can produce a searchable description such as: “A user sends requests through an API Gateway to a FastAPI backend. FastAPI communicates with PostgreSQL for persistent storage and Redis for caching.” That description can be embedded, while the original image is retained for visual verification and citation.

### Storage and Retrieval Design

Use a common identifier to connect every searchable representation with its original content. This is commonly implemented with a multi-vector retriever pattern:

```json
{
  "chunk_id": "chunk_101",
  "parent_id": "table_001",
  "document_id": "annual_report",
  "content_type": "table",
  "page_number": 12,
  "section": "Financial Performance",
  "summary": "Annual revenue and profit from 2022 to 2024",
  "source_uri": "s3://documents/tables/table_001.json"
}
```

The vector database stores embeddings and metadata, while object storage keeps the original PDF, structured tables, charts, and images. The key principle is: retrieve using searchable representations, but generate answers using original evidence.

At query time, I would combine keyword and vector search, rerank candidates, resolve parent-child relationships, fetch the original table or image, and send only the relevant evidence to the multimodal model. Metadata should support citations back to the document, page, section, and, when available, bounding box.

### Summary-Based Versus Native Multimodal RAG

| Approach | Strength | Trade-off | Best fit |
| --- | --- | --- | --- |
| Summary-based RAG | Simpler text retrieval and operational stack | Visual details may be lost during summarization | Business reports and mostly textual documents |
| Native multimodal RAG | Preserves more direct visual signals and supports text-to-image retrieval | More complex models, indexing, and evaluation | Visually rich documents and visual search |

I would usually start with summary-based retrieval and add native multimodal retrieval when evaluation shows that descriptions consistently miss important visual information.

### Production Considerations

- Preserve context by associating each table or image with nearby headings, paragraphs, captions, and page coordinates.
- Detect and merge tables that continue across pages while repeating headers in each chunk.
- Avoid sending decorative logos and repeated images to vision models to control cost and latency.
- Validate extracted numbers against source data and use deterministic tools for calculations.
- Track extraction confidence and make uncertain visual interpretations explicit.
- Evaluate modalities separately: retrieval Recall@K, table extraction accuracy, numerical correctness, citation accuracy, and answer faithfulness.
- Apply access control to both vector metadata and the original objects; retrieving an embedding must not bypass document permissions.

Useful technology choices include Docling, Unstructured, or PyMuPDF for parsing; Azure Document Intelligence or AWS Textract for OCR; Camelot or pdfplumber for tables; vision-language models for visual understanding; Qdrant, Milvus, or pgvector for vector search; and S3 or Azure Blob Storage for original artifacts.

### Interview Perspective

> I would implement a multimodal RAG pipeline with layout-aware parsing so text, tables, charts, and images are processed according to their structure. Text would be semantically chunked, tables would be stored as Markdown or JSON with repeated headers and metadata, and charts or diagrams would receive searchable descriptions from vision-language models. I would use a multi-vector retriever: summaries and extracted representations go into the vector database, while original evidence stays in object storage. At query time, hybrid retrieval and reranking identify the relevant content, the system fetches the original evidence, and a multimodal language model answers with page-level citations. For numerical questions, I would use source data and deterministic SQL or Python tools rather than relying on language-model arithmetic.

Likely follow-ups include:

- How do you prevent chart-reading errors?
- How do you retrieve rows from very large tables?
- When would native image embeddings be better than generated captions?
- How do you evaluate multimodal retrieval independently from answer generation?

### Key Takeaways

- Do not flatten complex documents into plain text; preserve layout and relationships.
- Use different extraction and indexing strategies for text, tables, charts, and images.
- Retrieve summaries or embeddings, but generate from original evidence.
- Use deterministic tools for numerical operations and validate visual extraction.
- Preserve metadata and permissions so answers remain traceable and secure.

## How do you handle multi-tenant RAG systems?

### Short Answer

I would design a multi-tenant Retrieval-Augmented Generation (RAG) system around data isolation, authorization, and resource isolation. The backend must derive tenant identity from a validated identity token, attach tenant and document permissions during ingestion, and enforce those permissions during retrieval before content reaches the reranker or language model. I would use shared collections for smaller tenants, separate namespaces for stronger logical separation, and dedicated deployments for high-volume or regulated customers. Caches, conversation memory, object storage, workers, quotas, logs, and cost tracking must also be tenant-aware.

### High-Level Architecture

```mermaid
flowchart TD
    A[Users from multiple tenants] --> B[API Gateway]
    B --> C[Identity provider]
    C --> D[Tenant resolution and authorization]
    D --> E[RAG orchestrator]
    E --> F[Tenant-aware cache]
    E --> G[Query embedding]
    G --> H[Authorized vector search]
    H --> I[(Vector database)]
    H --> J[(Metadata and ACL database)]
    I --> K[Reranker]
    K --> L[Secondary permission validation]
    L --> M[Prompt construction]
    M --> N[LLM gateway]
    N --> O[Answer with citations]
    E --> P[Audit and observability]
    N --> Q[Usage and cost tracking]
```

The LLM must never be responsible for tenant isolation. Authorization belongs in the application and data-access layers.

### Data Isolation Strategies

#### Shared collection with mandatory metadata filters

All vectors share a collection, and each vector contains `tenant_id` plus document-level access metadata:

```python
results = vector_db.search(
    vector=query_embedding,
    filter={
        "tenant_id": authorized_context.tenant_id,
        "workspace_id": authorized_context.workspace_id,
        "allowed_groups": {"$in": authorized_context.groups},
    },
    top_k=10,
)
```

This is cost-effective and easy to operate for many small tenants, but a missing filter can cause data leakage and shared resources create noisy-neighbor risk. Filters should be enforced by trusted server-side code or database policy, not supplied by the client.

#### Separate namespace or collection per tenant

Each tenant uses a logical namespace or partition, selected by a backend tenant router:

```python
results = vector_db.search(
    namespace=authorized_context.tenant_id,
    vector=query_embedding,
    top_k=10,
)
```

This makes deletion and logical separation clearer, but introduces namespace management and does not necessarily isolate the underlying compute resources.

#### Dedicated database or deployment per tenant

Dedicated infrastructure provides the strongest performance and operational isolation, tenant-specific encryption, and independent scaling. It also has the highest cost and is difficult to manage for thousands of tenants.

| Strategy | Isolation | Cost | Complexity | Best fit |
| --- | --- | --- | --- | --- |
| Shared collection | Filter-based | Low | Low | Many small tenants |
| Namespace or collection | Logical | Medium | Medium | Enterprise SaaS |
| Dedicated deployment | Infrastructure-level | High | High | Regulated or high-volume tenants |

In practice, I would use a hybrid model and keep a tenant registry that maps each tenant to its isolation type, namespace or deployment, data region, models, quotas, and configuration.

### Authentication and Tenant Resolution

Never trust a `tenant_id` sent directly by a client. Validate the access token’s signature, issuer, audience, and expiry, then resolve tenant membership and permissions on the backend. A trusted request context might contain:

```json
{
  "user_id": "user_123",
  "tenant_id": "company_a",
  "workspace_id": "workspace_01",
  "roles": ["employee"],
  "groups": ["finance"],
  "permissions_version": 12
}
```

That context should be propagated through ingestion, retrieval, caching, object storage, conversation memory, background jobs, and audit logs. If a user belongs to multiple tenants, the backend must validate membership in the selected tenant.

### Tenant-Aware Ingestion and Access Control

During ingestion, authenticate the uploader, validate upload permission, store the original document in tenant-scoped storage, parse and chunk it, and attach tenant, workspace, document, classification, and access-control metadata before embedding it.

```json
{
  "tenant_id": "company_a",
  "workspace_id": "workspace_01",
  "document_id": "doc_123",
  "allowed_groups": ["finance", "management"],
  "classification": "confidential",
  "document_version": 3,
  "page_number": 12,
  "source_uri": "s3://documents/company_a/doc_123.pdf"
}
```

Tenant isolation alone is insufficient when users within one tenant have different permissions. Combine Role-Based Access Control (RBAC), Attribute-Based Access Control (ABAC), and document-level Access Control Lists (ACLs). Enforce the tenant and ACL filters in the vector query, then perform a secondary permission check before reranking or prompt construction. Permission changes should invalidate affected caches and update authorization metadata without requiring re-embedding.

### Why Pre-Filtering Matters

Filtering only after global top-k retrieval is unsafe and can reduce recall. Unauthorized documents may enter intermediate components, and relevant authorized documents may rank below them. The secure sequence is:

1. Resolve the authenticated tenant and user permissions.
2. Apply tenant and ACL constraints during vector retrieval.
3. Validate permissions again before reranking and generation.
4. Return citations only for authorized source objects.

### Tenant-Aware Caching

A cache key containing only the question can leak one tenant’s answer to another tenant. Include the authorized scope and versions in the key:

```python
cache_key = hash_key(
    tenant_id,
    workspace_id,
    user_id,
    permissions_version,
    knowledge_base_version,
    model_version,
    query,
)
```

Embedding caches, retrieval caches, response caches, semantic caches, and conversation memory all need tenant-aware keys and access checks. For highly confidential content, disabling response caching may be preferable.

### Preventing Noisy Neighbors

One tenant’s traffic should not degrade every other tenant’s service. Use tenant-specific rate limits, concurrency limits, token quotas, weighted fair scheduling, separate ingestion and online-retrieval worker pools, and dedicated infrastructure for consistently high-volume tenants. Track queue depth, throttling, latency, and token usage per tenant.

### Security, Compliance, and Operations

Use tenant-scoped IAM policies for object storage, row-level security where applicable in PostgreSQL, mandatory vector filters, protected Redis keys, encrypted transport and storage, sensitive-data masking in logs, and trusted tenant context for background workers. Also plan for data residency, retention, tenant-specific encryption keys, secure offboarding, complete deletion, prompt-injection defenses, and permission synchronization.

Every request should carry a tenant identifier in traces and metrics. Monitor requests, active users, retrieval quality, P95/P99 latency, token usage, storage, inference cost, unauthorized-access attempts, isolation-test failures, and service errors per tenant.

### Testing Tenant Isolation

Create automated tests with synthetic tenant-specific facts. Important cases include:

- A user changes the tenant ID in the request.
- A tenant filter is missing or malformed.
- Two tenants ask the same question.
- A user loses access to a document.
- A user guesses another tenant’s document or conversation ID.
- One tenant generates excessive traffic.
- A tenant is deleted and its data must be removed according to policy.

The system should fail closed when authorization context is missing, and the target for cross-tenant data leakage is zero.

### Interview Perspective

> I would design a multi-tenant RAG system around data isolation, access control, and resource isolation. Users authenticate through an identity provider, and the backend derives the tenant and permission context from the validated token rather than trusting a client-supplied tenant ID. Smaller tenants can share a collection with mandatory metadata filters, enterprise tenants can use namespaces, and customers requiring stronger isolation can receive dedicated deployments. Every ingested chunk carries tenant and document-level ACL metadata, and retrieval enforces those filters before content reaches the reranker or LLM. Caches, conversation memory, object storage, workers, quotas, observability, and cost tracking must also be tenant-aware. Finally, I would run automated cross-tenant leakage tests and benchmark noisy-neighbor behavior.

Likely follow-ups include how to scale to thousands of tenants, how ACL changes affect retrieval, how to migrate a tenant between isolation models, how semantic caching avoids leakage, and how to implement complete tenant deletion.

## Explain vector database indexing algorithms

### Short Answer

Vector indexes organize high-dimensional embeddings so a database can find nearest neighbors without comparing a query with every stored vector. A flat index gives exact results but has linear search cost. Approximate nearest-neighbor (ANN) indexes such as HNSW, IVF, IVF-PQ, and DiskANN search a smaller candidate set, trading some recall for lower latency, memory use, or better scale. I would choose an index by benchmarking recall, latency, throughput, update behavior, memory, and cost against an exact-search baseline.

### Why Is Indexing Needed?

Suppose a RAG system stores 10 million embeddings with 1,536 dimensions. Exhaustive search requires roughly:

```text
10,000,000 × 1,536 = 15.36 billion dimension-level comparisons per query
```

That becomes expensive for interactive workloads. Vector indexes reduce the number of candidates that must be compared while preserving enough of the nearest-neighbor quality for the application.

### Main Categories

```mermaid
flowchart TD
    A[Vector search indexes] --> B[Exact nearest neighbor]
    A --> C[Approximate nearest neighbor]
    B --> D[Flat / brute force]
    C --> E[Graph-based]
    C --> F[Clustering-based]
    C --> G[Hashing-based]
    E --> H[HNSW]
    E --> I[DiskANN]
    F --> J[IVF]
    G --> K[LSH]
```

| Category | Search behavior | Examples | Main trade-off |
| --- | --- | --- | --- |
| Exact nearest neighbor | Compares every candidate | Flat | Highest latency at scale, exact recall |
| Approximate nearest neighbor | Searches selected candidates | HNSW, IVF, DiskANN, LSH | Lower latency with potentially lower recall |

### Flat Index

A flat index stores the vectors and compares the query with every vector using a metric such as cosine similarity, dot product, or Euclidean distance. Its search complexity is `O(N × D)`, where `N` is the number of vectors and `D` is the dimensionality.

It is simple, exact, and useful for small collections, offline jobs, and benchmarking ANN recall. Its cost grows linearly with the number of vectors, so it is usually unsuitable for large, high-throughput production search.

### HNSW: Hierarchical Navigable Small World

HNSW is a graph-based ANN index. Vectors are nodes connected to nearby nodes, and the graph is built in multiple layers. Sparse upper layers allow long-distance navigation; the dense bottom layer provides local refinement.

```mermaid
flowchart TD
    Q[Query] --> A[Entry point in sparse upper layer]
    A --> B[Move to a closer neighbor]
    B --> C[Descend to the next layer]
    C --> D[Explore candidates in Layer 0]
    D --> E[Return top K]
```

When inserting a vector, HNSW assigns it a random maximum layer, searches for nearby existing vectors, and connects it to selected neighbors. Important parameters are:

| Parameter | Meaning | Increasing it usually causes |
| --- | --- | --- |
| `M` | Maximum graph connectivity per node | Better recall and more memory |
| `efConstruction` | Candidate exploration while building the graph | Better index quality and slower construction |
| `efSearch` | Candidate exploration during a query | Better recall and higher query latency |

HNSW is a strong default for real-time RAG and semantic search when sufficient RAM is available. Its drawbacks are graph memory overhead, expensive construction, and additional maintenance for heavy deletion or update workloads.

### IVF: Inverted File Index

IVF is a clustering-based index. During construction, it trains cluster centroids, assigns each vector to its nearest centroid, and stores vectors in inverted lists. At query time, it searches only the nearest clusters.

The key parameters are:

- `nlist`: total number of clusters.
- `nprobe`: number of clusters searched for each query.

For example, with 10 million vectors, `nlist=1000`, and `nprobe=10`, an evenly distributed dataset would search approximately 100,000 vectors instead of 10 million. Increasing `nprobe` improves recall but increases latency. If all clusters are probed, IVF-Flat approaches exhaustive search.

IVF works well for large, relatively stable datasets, but it requires training and may miss relevant vectors near cluster boundaries. Changes in the data distribution can require retraining.

### Product Quantization and IVF-PQ

Product Quantization (PQ) is primarily a compression technique. It divides each vector into subvectors, learns a codebook for each subspace, and stores the ID of the nearest centroid rather than every full-precision value.

For 10 million 1,536-dimensional Float32 vectors, the raw vectors require approximately 61.44 GB:

```text
10,000,000 × 1,536 × 4 bytes = 61.44 GB
```

With 96 one-byte PQ codes per vector, the encoded vectors require roughly 0.96 GB before codebooks, IDs, metadata, and index overhead. The compression introduces approximation error, so a common design is to retrieve candidates using compressed vectors and rerank them with full-precision vectors.

IVF-PQ combines both ideas:

1. IVF narrows the search to selected clusters.
2. PQ reduces the memory and comparison cost within those clusters.
3. Full-precision reranking restores quality for the final candidates.

It is useful for very large or memory-constrained collections, but it requires more tuning and can reduce recall if compression is too aggressive.

### LSH: Locality-Sensitive Hashing

Locality-Sensitive Hashing uses hash functions designed so similar vectors have a higher probability of landing in the same bucket. The query is hashed with the same functions, and only matching or nearby buckets are searched. Multiple hash tables are often needed to improve recall.

LSH can be useful for candidate generation, duplicate detection, and specific similarity metrics. For dense modern embedding retrieval, graph-based indexes are often more competitive, especially when high recall is required.

### DiskANN

DiskANN is designed for very large collections where keeping the complete graph and all vectors in RAM is too expensive. It uses compressed or cached in-memory representations to guide graph traversal and fetches additional graph nodes or vectors from SSD storage.

Its main benefit is lower RAM consumption at billion-scale sizes. The trade-offs are greater infrastructure complexity and latency that depends on SSD performance and cache behavior.

### Comparison

| Index | Technique | Recall | RAM use | Training | Best fit |
| --- | --- | --- | --- | --- | --- |
| Flat | Exhaustive comparison | Exact | High at scale | No | Small datasets and baselines |
| HNSW | Hierarchical graph | High and tunable | High | No | Real-time RAG and frequent inserts |
| IVF-Flat | Clustering | Tunable | Moderate to high | Yes | Large, relatively stable datasets |
| IVF-PQ | Clustering plus compression | Tunable | Low | Yes | Memory-constrained large datasets |
| DiskANN | SSD-backed graph | High and tunable | Lower RAM | Usually | Billion-scale collections |

### How Would You Choose an Index?

| Requirement | Initial choice |
| --- | --- |
| Small knowledge base or exact results | Flat |
| Low-latency enterprise RAG | HNSW |
| Large and stable dataset | IVF-Flat |
| Tight memory budget | IVF-PQ |
| Billion-scale embeddings | DiskANN or IVF-PQ |
| Frequent incremental insertion | HNSW, subject to update and deletion testing |

I would benchmark each candidate using the same query set and exact-search ground truth. Important metrics include Recall@K, P95/P99 latency, queries per second, memory consumption, index-build time, insertion and deletion throughput, filter performance, and infrastructure cost.

For example, if exact search returns `[1, 2, 3, 4, 5]` and an ANN index returns `[1, 2, 3, 4, 8]`, then:

```text
Recall@5 = 4 / 5 = 80%
```

This measures agreement with exact retrieval; it does not replace business-level relevance and answer-faithfulness evaluation.

### Interview Perspective

> Vector databases use indexes to avoid exhaustive nearest-neighbor comparisons over every embedding. A Flat index is exact but scales linearly with the collection size. For production RAG, I would usually start by evaluating HNSW because its hierarchical graph provides low-latency, high-recall search and supports incremental inserts. IVF searches only the nearest clusters, while Product Quantization compresses vectors and is often combined with IVF when memory is constrained. For billion-scale datasets, I would consider DiskANN to use SSDs instead of requiring the complete index in RAM. The final choice should be based on measured recall, tail latency, throughput, memory, update frequency, and cost against an exact-search baseline.

The most important concepts to know for interviews are HNSW, IVF, Product Quantization, IVF-PQ, and DiskANN.

## What is reranking and when would you skip it?

### Short Answer

Reranking is a second-stage retrieval step that re-evaluates the relevance of an initial candidate set and reorders it before the context is sent to the language model. A fast bi-encoder, vector search, BM25, or hybrid search first retrieves a relatively large set, such as 30–50 candidates. A more precise cross-encoder then scores the query and each candidate together, allowing the system to select the best 5–10 documents. I would skip reranking when its accuracy improvement does not justify the added latency, cost, or operational complexity.

### Why Is Reranking Needed?

Embedding similarity can identify generally related text without fully understanding the relationship between the query terms. For example, a query asking for the notice period during probation might initially rank a 90-day permanent-employee policy above the correct 15-day probation policy. Reranking can move the more specific document to the top.

The first stage primarily optimizes recall; reranking primarily optimizes precision within the final context size. A reranker cannot recover a relevant document that the first-stage retriever never returned.

### Retrieval Pipeline

```mermaid
flowchart TD
    A[User query] --> B[Vector and BM25 retrieval]
    B --> C[Merge and deduplicate]
    C --> D[Top 30–50 candidates]
    A --> E[Cross-encoder reranker]
    D --> E
    E --> F[Top 5–10 documents]
    F --> G[Prompt construction]
    A --> G
    G --> H[LLM]
    H --> I[Answer with citations]
```

### Bi-Encoder Versus Cross-Encoder

A bi-encoder independently embeds the query and each document. Document embeddings can be precomputed and indexed, making it suitable for millions of documents, but it does not model query-document token interactions directly.

A cross-encoder receives the query and document together and produces a relevance score. Joint attention usually improves relevance judgments, but every candidate pair must be evaluated at query time.

| Property | Bi-Encoder | Cross-Encoder |
| --- | --- | --- |
| Input | Query and document independently | Query and document together |
| Output | Embeddings | Relevance score |
| Query-document token interaction | Limited | Direct |
| Search speed | Fast | Slower |
| Typical role | Initial retrieval | Reranking candidates |
| Scale | Millions of documents | Dozens of candidates |

Using a cross-encoder directly over 10 million documents would require 10 million query-document evaluations per request. Two-stage retrieval makes the precise model affordable.

### Reranking Methods

- **Cross-encoder reranking:** Dedicated models such as BGE Reranker, Cohere Rerank, Jina Reranker, or MS MARCO cross-encoders score candidate pairs.
- **LLM-based reranking:** A language model ranks candidates pointwise, pairwise, or listwise. This can handle complex domain reasoning but adds token cost, latency, and possible ordering bias.
- **Late interaction:** Models such as ColBERT retain token-level representations and aggregate token matches with MaxSim. They offer richer matching than one-vector retrieval at the cost of additional storage and computation.
- **Rule-based reranking:** Freshness, source authority, document version, and business signals can adjust ordering. Access control must remain a separate mandatory filter, not a ranking preference.

### When Should I Use Reranking?

Reranking is valuable when the knowledge base contains many similar documents, small wording differences matter, hybrid search returns candidates from different sources, the query is complex, or the LLM context window is limited. It is especially useful for legal, financial, healthcare, policy, and versioned enterprise documents.

### When Would I Skip It?

- Initial retrieval already meets the measured precision and answer-quality target.
- The application has strict latency requirements, such as voice assistants or autocomplete.
- The knowledge base is small, stable, and well structured with little ambiguity.
- The query contains an exact identifier that should use a database or metadata lookup.
- High throughput makes evaluating many candidate pairs too expensive.
- The real problem is recall: the correct document is missing from the candidate set. In that case, improve chunking, embeddings, hybrid search, query rewriting, metadata filters, candidate depth, or ANN parameters first.

The decision should be based on an ablation benchmark. For example, a small precision improvement that adds hundreds of milliseconds to P95 latency may not justify reranking for an interactive application.

### Adaptive Reranking

Adaptive reranking means the system decides whether to rerank each query instead of applying reranking to every query.

For example:

| Query type | Example | Action |
| --- | --- | --- |
| Exact lookup | “What is the status of invoice `INV-12345`?” | Query the database directly; skip semantic reranking |
| Easy retrieval | “What is the office holiday list?” and one result is clearly stronger than the others | Use the initial top results; skip reranking |
| Ambiguous retrieval | “Compare leave rules for contractors and full-time employees.” | Rerank the candidate documents before generation |

The flow is:

```mermaid
flowchart TD
    A[User query] --> B{Exact identifier?}
    B -->|Yes| C[Direct database lookup]
    B -->|No| D[Initial vector or hybrid retrieval]
    D --> E{Retrieval confidence high?}
    E -->|Yes| F[Use initial top results]
    E -->|No| G[Rerank candidates]
    F --> H[LLM generation]
    G --> H
    C --> I[Response]
    H --> I
```

An implementation might look like this:

```python
def retrieve_context(query):
    # Deterministic lookups do not need semantic reranking.
    if is_exact_identifier(query):
        return direct_lookup(query)

    candidates = hybrid_search(query, top_k=50)
    confidence = calibrated_retrieval_confidence(query, candidates)

    # Easy queries avoid the extra model call.
    if confidence >= 0.90:
        return candidates[:5]

    # Ambiguous queries get the more expensive relevance check.
    return rerank(query, candidates, top_k=5)
```

The `0.90` threshold is illustrative and must be calibrated using labeled evaluation data. Do not treat raw cosine similarity as a universal confidence score. Better signals include the gap between the top scores, agreement between keyword and vector search, query complexity, historical accuracy for similar queries, and the number of competing candidates.

### Evaluation and Cost

Use a labeled query set with relevant documents and expected answers. Compare vector search, hybrid search, and hybrid search with reranking using Recall@K, Precision@K, Mean Reciprocal Rank (MRR), Normalized Discounted Cumulative Gain (NDCG), answer correctness, faithfulness, P95/P99 latency, throughput, and cost per query.

Reranking can sometimes reduce total cost: retrieve 50 candidates, rerank them, and send only the best 5 to the LLM instead of sending 20 mediocre chunks. The additional reranker cost may be offset by reduced LLM context tokens and better answer quality.

### Interview Perspective

> Reranking is a second-stage retrieval technique. I would use vector or hybrid search with a bi-encoder to retrieve roughly 30–50 candidates, then use a cross-encoder to score each query-document pair and select the most relevant 5–10 documents for generation. This combines scalable first-stage recall with more precise query-document interaction. I would skip reranking when initial retrieval is already accurate, latency or throughput requirements are strict, queries are exact lookups, or the quality improvement does not justify the added cost. If the correct document is not in the candidate set, I would improve recall rather than add a reranker. In production, I would evaluate adaptive reranking using retrieval metrics, answer quality, tail latency, and cost per query.

Likely follow-ups include how cross-encoders differ from bi-encoders, how many candidates to rerank, whether reranking improves recall, how ColBERT differs from a cross-encoder, and how to scale reranking to high query volumes.

## How would you evaluate a RAG system?

### Short Answer

I would evaluate a Retrieval-Augmented Generation (RAG) system at four levels: retrieval quality, generation quality, end-to-end usefulness, and operational performance. I would build a golden dataset containing representative questions, expected answers, and relevant source documents, then measure whether the right evidence is retrieved, ranked, used faithfully, and converted into a correct answer. I would combine deterministic metrics, LLM-based evaluation, human review, production monitoring, and CI/CD regression gates.

### Why Is RAG Evaluation Different?

A RAG answer can fail even when the language model itself is capable. The retriever may miss the correct document, the reranker may order candidates poorly, the prompt may omit useful evidence, the model may ignore or contradict the context, or the knowledge base may be outdated. Component-level evaluation helps identify the actual failure point instead of treating every bad answer as an LLM problem.

### Golden Evaluation Dataset

Each evaluation record should include a question, expected answer, relevant document or chunk IDs, question type, difficulty, and whether the question is answerable:

```json
{
  "question_id": "eval_101",
  "question": "What is the notice period during probation?",
  "ground_truth": "The notice period is 15 days.",
  "relevant_document_ids": ["DOC_03"],
  "relevant_chunk_ids": ["CHUNK_031"],
  "question_type": "factual",
  "difficulty": "easy",
  "answerable": true
}
```

Build the dataset from historical queries, subject-matter experts, validated synthetic questions, production failures, adversarial cases, and unanswerable questions. Include factual, multi-hop, numerical, comparison, ambiguous, temporal, paraphrased, and adversarial queries. Synthetic examples must be reviewed before becoming trusted ground truth.

### Evaluation Architecture

```mermaid
flowchart TD
    A[Golden dataset] --> B[User query]
    B --> C[Vector and hybrid retrieval]
    C --> D[Candidate documents]
    D --> E[Reranker]
    E --> F[Final context]
    F --> G[LLM]
    G --> H[Generated answer]
    D --> I[Retrieval metrics]
    F --> I
    F --> J[Groundedness metrics]
    H --> J
    H --> K[Correctness and relevance]
    A --> I
    A --> K
    H --> L[Latency and cost metrics]
    I --> M[Evaluation dashboard]
    J --> M
    K --> M
    L --> M
```

Evaluate initial retrieval, reranking, final context construction, and generation separately before relying on end-to-end scores.

### Retrieval Metrics

| Metric | Question answered |
| --- | --- |
| Precision@K | How much of the retrieved context is relevant? |
| Recall@K | How much relevant information was retrieved? |
| Hit Rate@K | Did at least one relevant item appear? |
| Mean Reciprocal Rank (MRR) | How early did the first relevant item appear? |
| NDCG@K | Were highly relevant items ranked first? |
| Context Precision | Did relevant chunks appear ahead of irrelevant chunks? |
| Context Recall | Does the context contain the evidence needed for the answer? |

For example, if four documents are relevant and the top five results contain three of them, then `Precision@5 = 3/5 = 60%` and `Recall@5 = 3/4 = 75%`. I generally want high recall in initial retrieval and high precision after reranking.

MRR is useful when the first relevant result matters: ranks 1, 2, and 4 produce reciprocal ranks of 1.0, 0.5, and 0.25. NDCG is useful for reranking because it gives more credit to highly relevant documents appearing near the top.

### Generation Metrics

| Metric | What it measures |
| --- | --- |
| Faithfulness or groundedness | Whether factual claims are supported by retrieved context |
| Answer relevancy | Whether the response addresses the question |
| Answer correctness | Whether it matches the reference or verified fact |
| Completeness | Whether all required parts are covered |
| Citation accuracy | Whether each citation supports its associated claim |
| Refusal accuracy | Whether the system answers answerable questions and abstains when evidence is unavailable |

Faithfulness and correctness are different. An answer can faithfully repeat an outdated policy and therefore be grounded but incorrect. Conversely, an answer can be correct from the model’s prior knowledge but unsupported by the retrieved context, making it unfaithful. Evaluate both.

For numerical or structured answers, prefer deterministic validation. For open-ended answers, use scoring rubrics, semantic comparison, LLM-as-a-Judge, and human review. A judge should return structured scores, evidence, and unsupported claims, and evaluated documents must be treated as untrusted data so prompt injection in a document cannot control the judge.

### RAGAS-Style Metrics

Common RAG evaluation frameworks measure Context Precision, Context Recall, Faithfulness, and Answer Relevancy. Reference-based metrics may also use the expected answer or relevant documents. These metrics are useful diagnostics, but they should be calibrated against human judgments and supplemented with business-level correctness and refusal tests.

### Diagnosing Failures

```mermaid
flowchart TD
    A[Incorrect answer] --> B{Correct evidence exists?}
    B -->|No| C[Knowledge-base or freshness issue]
    B -->|Yes| D{Retrieved in candidate set?}
    D -->|No| E[Retrieval issue]
    D -->|Yes| F{Survived reranking and context selection?}
    F -->|No| G[Reranking or context issue]
    F -->|Yes| H[Generation, grounding, or reasoning issue]
```

| Observation | Likely cause |
| --- | --- |
| Low Recall@K | Chunking, embedding, filtering, or retrieval problem |
| High candidate recall but low final precision | Reranker or context-selection problem |
| High context recall but low faithfulness | Model adds unsupported claims |
| High faithfulness but low correctness | Source data is outdated or wrong |
| High correctness but low faithfulness | Model relied on unsupported internal knowledge |
| High quality but high latency | Retrieval, reranking, generation, or infrastructure is too expensive |

### Offline, Online, and Operational Evaluation

Offline evaluation compares chunking, embedding models, vector indexes, hybrid weights, rerankers, prompts, and LLMs against the same golden dataset. Online evaluation monitors user feedback, answer acceptance, reformulation, escalation, citation interaction, task completion, sampled traces, hallucination reports, P95/P99 latency, and cost per successful answer.

Also measure throughput, availability, timeout rate, time to first token, tokens per second, cache hit rate, data freshness, embedding and inference cost, and security signals such as unauthorized retrieval or cross-tenant leakage.

### CI/CD Release Gates

Run the golden dataset whenever retrieval logic, chunking, embeddings, prompts, rerankers, or models change. Compare against a baseline and block release when important thresholds regress. Example gates might include Recall@10 above 90%, Faithfulness above 95%, Answer Correctness above 90%, P95 latency below the service objective, and zero cross-tenant leakage. These values are illustrative and must be calibrated to business risk.

### Interview Perspective

> I would evaluate a RAG system across retrieval, generation, end-to-end quality, and operations. I would create a golden dataset with representative answerable and unanswerable questions, expected answers, and relevant source documents. Retrieval would be measured with Recall@K, Precision@K, MRR, and NDCG, while generation would be evaluated for faithfulness, relevance, correctness, completeness, and citation accuracy. I would use deterministic checks for structured facts, LLM judges calibrated against human review for open-ended answers, and production monitoring for latency, cost, freshness, and user outcomes. Finally, I would run these evaluations in CI/CD and use quality, latency, security, and cost gates before deploying changes.

Likely follow-ups include the difference between faithfulness and correctness, how to create a golden dataset, how to validate an LLM judge, how to evaluate without ground truth, and how to distinguish retrieval failures from generation failures.

## Explain chunking strategies and when to use each

### Short Answer

Chunking splits large documents into smaller units that can be embedded, indexed, and retrieved independently. The goal is to balance focused retrieval against enough context for the language model to answer correctly. I would start with structure-aware or recursive chunking, then add overlap, parent-child retrieval, semantic boundaries, or contextual enrichment when evaluation shows that the baseline loses important relationships.

### Why Is Chunking Important?

Embedding an entire long document can mix unrelated topics and dilute the signal for a specific query. Chunks that are too small may lose conditions, exceptions, or references; chunks that are too large may contain irrelevant content and consume more context tokens. Chunking affects retrieval accuracy, embedding quality, storage, latency, cost, and hallucination risk.

```mermaid
flowchart TD
    A[Large document] --> B[Layout-aware parsing]
    B --> C[Chunking strategy]
    C --> D[Focused chunks]
    D --> E[Embedding model]
    E --> F[(Vector database)]
    G[User query] --> H[Similarity or hybrid search]
    F --> H
    H --> I[Relevant context]
    I --> J[LLM answer]
```

### Main Strategies

| Strategy | How it splits | Good starting use case |
| --- | --- | --- |
| Fixed-size | Every N tokens or characters | Simple, homogeneous text and baselines |
| Recursive | Paragraphs, newlines, sentences, words | General-purpose enterprise RAG |
| Sentence-based | Complete sentence groups | FAQs, articles, short policies |
| Sliding window | Overlapping fixed or natural chunks | Narratives and boundary-sensitive text |
| Semantic | Topic changes detected from embedding similarity | Multi-topic reports and transcripts |
| Structure-aware | Headings, sections, tables, captions, layout | Contracts, manuals, PDFs, Markdown |
| Parent-child | Small retrieval chunks linked to larger context | Policies and conditional business rules |
| Proposition-based | Atomic, self-contained facts | Precise fact retrieval |
| Agentic | An LLM groups related content | Complex unstructured documents |
| Late chunking | Encode a long context, then pool chunk spans | Cross-paragraph references |
| Contextual chunking | Add document-level context before embedding | Ambiguous or repetitive chunks |

### Fixed-Size and Recursive Chunking

Fixed-size chunking is predictable and fast, but it can split a sentence or separate an eligibility condition from its benefit. For example, a chunk ending with “Employees become eligible after completing” is not useful without the next chunk’s “one year of service.”

```python
chunk_size = 500
chunk_overlap = 0
```

Recursive chunking tries separators in a hierarchy, commonly paragraphs, newlines, sentences, words, and finally characters. It preserves natural boundaries where possible and is an inexpensive default:

```python
from langchain_text_splitters import RecursiveCharacterTextSplitter

splitter = RecursiveCharacterTextSplitter.from_tiktoken_encoder(
    encoding_name="cl100k_base",
    chunk_size=512,
    chunk_overlap=64,
    separators=["\n\n", "\n", ". ", " ", ""],
)

chunks = splitter.split_text(document)
```

Recursive splitting still depends on document formatting and does not understand meaning. I would use it as the baseline for general-purpose RAG, then compare it with more specialized approaches.

### Sliding-Window Chunking

Sliding-window chunking overlaps neighboring chunks so information near a boundary appears in both. With a chunk size of 500 tokens and 100-token overlap, the ranges are approximately `1–500`, `401–900`, and `801–1300`.

Overlap reduces fragmented evidence but increases vector count, embedding cost, duplicate retrievals, and context redundancy. A reasonable starting point is 10–20% overlap, but well-structured sections may need none.

### Semantic Chunking

Semantic chunking splits where the topic changes rather than at a fixed length:

1. Split the document into sentences or small windows.
2. Generate embeddings for adjacent segments.
3. Calculate semantic distance between neighbors.
4. Mark large distances as candidate boundaries.
5. Group related segments while enforcing minimum and maximum sizes.

For example, several machine-learning sentences should remain together, while a transition to Kubernetes should create a new chunk. It can improve coherence for multi-topic documents, but adds ingestion embedding work and requires threshold calibration. It does not automatically outperform recursive chunking.

### Structure-Aware Chunking

Structure-aware chunking uses titles, headings, paragraphs, lists, tables, captions, code blocks, clauses, and page layout. Include the hierarchy in the embedding text:

```json
{
  "document_id": "employee_handbook",
  "chunk_id": "chunk_003",
  "heading": "Resignation Policy",
  "subheading": "Probation",
  "page_number": 15,
  "embedding_text": "Employee Handbook > Resignation Policy > Probation\nEmployees must serve 15 days' notice."
}
```

For large sections, combine structure-aware parsing with recursive splitting. Preserve table headers, repeat headers across row groups, keep image captions with visual descriptions, split contracts by clauses, and split source code by functions or classes.

### Parent-Child Chunking

Parent-child chunking separates retrieval precision from generation context. Embed small child chunks, link them to a larger parent section, retrieve the children, and then fetch the parent before generating:

```mermaid
flowchart TD
    A[Parent section - 2000 tokens] --> B[Child - annual leave]
    A --> C[Child - sick leave]
    A --> D[Child - carry-forward rule]
    B --> E[(Vector index)]
    C --> E
    D --> E
    F[Query] --> E
    E --> G[Matching child IDs]
    G --> H[Fetch deduplicated parents]
    H --> I[LLM with broader context]
```

This is useful for contracts, insurance policies, compliance documents, and technical manuals where a precise sentence may depend on nearby exceptions. The trade-offs are extra storage, retrieval complexity, and potentially more context tokens.

### Proposition, Agentic, Late, and Contextual Chunking

- **Proposition-based:** Convert text into atomic, self-contained facts. It is precise for factual questions but can be expensive and may lose qualifications or relationships.
- **Agentic:** Ask an LLM to group related statements, create summaries, or maintain topic chunks. It can handle unstructured content but is costly, less deterministic, and needs validation.
- **Late chunking:** Encode a long document with a long-context embedding model first, then pool token embeddings for chunk spans. This preserves cross-paragraph context but requires a suitable model and more ingestion compute.
- **Contextual chunking:** Add a short, document-supported description to each chunk before embedding, such as the report, date, section, and entity it belongs to. Keep the original chunk separately as authoritative evidence.

The distinction is:

| Technique | Main question |
| --- | --- |
| Semantic chunking | Where should I split? |
| Contextual chunking | What context does this chunk need? |
| Late chunking | How can the embedding retain surrounding context? |
| Parent-child chunking | How can I retrieve precisely but generate with enough context? |

### Choosing Chunk Size

There is no universal optimal size. Start with the document type, query complexity, embedding model, context budget, and latency requirements. Illustrative starting points are:

| Document | Starting size | Overlap | Strategy |
| --- | ---: | ---: | --- |
| FAQs | 64–256 tokens | 0% | Question-answer pairs |
| General enterprise text | 512–1024 | 10–15% | Structure-aware + recursive |
| Legal or insurance policies | 256–512 | 10–20% | Clause-based + parent-child |
| Research papers | 512–1024 | 10–20% | Structure-aware + semantic |
| Meeting transcripts | 256–512 | 15–20% | Speaker-aware + semantic |
| Source code | Variable | Minimal | Function or AST-based |
| Tables | Variable | Repeat headers | Structure-aware row groups |

Small chunks improve semantic focus and retrieval granularity but increase vector count and can lose context. Large chunks preserve context but may add noise and consume more LLM tokens.

### How to Evaluate Chunking Strategies

Use a golden dataset and compare strategies under a consistent retrieved-token budget. Measure Recall@K, Precision@K, MRR, NDCG, context recall, answer faithfulness, correctness, completeness, ingestion time, embedding cost, vector count, index size, retrieval latency, end-to-end latency, and cost per query. Label source passages or evidence spans in the original documents so different chunk boundaries can be compared fairly.

### Recommended Production Approach

For a heterogeneous enterprise knowledge base, I would:

1. Parse layout and identify headings, sections, tables, images, and code.
2. Apply content-specific structure-aware chunking.
3. Start with approximately 512-token text chunks and 10–15% overlap.
4. Use recursive splitting inside oversized sections.
5. Preserve hierarchy, page information, source IDs, and access metadata.
6. Add parent-child retrieval for policies and conditional rules.
7. Add contextual enrichment when chunks are ambiguous in isolation.
8. Build both vector and keyword indexes where useful.
9. Version chunking configuration and reindex reproducibly.
10. Introduce semantic, agentic, or late chunking only when evaluation shows a meaningful improvement.

### Interview Perspective

> Chunking splits large documents into meaningful units for embedding and retrieval. Fixed-size splitting is simple but can break semantic boundaries, while recursive splitting preserves paragraphs and sentences and is a strong general-purpose baseline. Semantic chunking detects topic changes, structure-aware chunking uses headings and layout, and parent-child chunking embeds small pieces for precise retrieval but fetches a larger parent for generation. For ambiguous references, contextual or late chunking can preserve document-level meaning. I would start around 512 tokens with 10–15% overlap, then benchmark alternatives using retrieval quality, answer correctness, latency, storage, and cost. The right strategy depends on the document type and measured performance rather than a universal chunk size.

Likely follow-ups include how to choose chunk size and overlap, how semantic breakpoints are detected, how parent-child retrieval works, how to handle tables spanning pages, and how to update documents without re-embedding everything.
