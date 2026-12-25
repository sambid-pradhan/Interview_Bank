# Model Selection Questions

- [How do you evaluate and compare embedding models?](#how-do-you-evaluate-and-compare-embedding-models)
- [Explain reasoning models and controllable thinking. When are they worth the cost?](#explain-reasoning-models-and-controllable-thinking-when-are-they-worth-the-cost)

## How do you evaluate and compare embedding models?

### Short Answer

I evaluate embedding models on the target workload rather than selecting only from public benchmark scores. I build a domain-specific golden dataset with relevant documents, irrelevant documents, and hard negatives, then compare retrieval quality, latency, throughput, dimensionality, storage, cost, context length, multilingual behavior, and deployment constraints. After shortlisting, I validate the candidates in the complete RAG pipeline with the same chunking, index, reranker, prompts, and generator.

### Evaluation Dimensions

| Dimension | What to measure |
| --- | --- |
| Retrieval quality | Recall@K, Precision@K, MRR, NDCG, Hit Rate |
| Semantic understanding | Paraphrases, contextual meaning, query-document matching |
| Domain relevance | Terminology and concepts specific to the workload |
| Multilingual capability | Cross-language retrieval and language coverage |
| Dimensions | Vector storage, memory, and index size |
| Latency and throughput | Query embedding time and documents embedded per second |
| Cost | Initial indexing and ongoing query or API cost |
| Context length | Maximum input length and long-document behavior |
| Deployment | Managed API, self-hosting, privacy, scaling, and region |

### Build a Golden Dataset

Create representative queries with labeled relevance:

| Query | Candidate document | Relevance |
| --- | --- | --- |
| What is the eligibility for dental coverage? | Dental eligibility policy | Highly relevant |
| What is the eligibility for dental coverage? | Dental claims procedure | Partially relevant |
| What is the eligibility for dental coverage? | Vision eligibility policy | Hard negative |
| What is the eligibility for dental coverage? | Attendance policy | Irrelevant |

Include historical queries, subject-matter-expert examples, paraphrases, multilingual queries, numerical questions, unanswerable questions, production failures, and adversarial cases. Hard negatives are especially important because they test subtle distinctions rather than simple keyword overlap.

### Retrieval Metrics

Suppose there are three relevant documents, but the model returns two of them in its top five results. Then:

```text
Precision@5 = 2 / 5 = 40%
Recall@5    = 2 / 3 = 66.7%
```

| Metric | What it answers |
| --- | --- |
| Precision@K | How many retrieved documents are relevant? |
| Recall@K | How many relevant documents were retrieved? |
| MRR | How early does the first relevant document appear? |
| NDCG@K | Are the most relevant documents ranked first? |
| Hit Rate@K | Did at least one relevant document appear? |

MRR is useful when finding the first correct document matters, such as an FAQ system. NDCG handles graded relevance, where a document can be highly relevant, partially relevant, or irrelevant.

### Controlled Evaluation Pipeline

```mermaid
flowchart TD
    A[Golden queries and corpus] --> B[Fixed chunking strategy]
    B --> C[Embedding model candidate]
    C --> D[Separate vector index]
    A --> E[Query embedding from same candidate]
    E --> D
    D --> F[Top-K retrieval]
    F --> G[Ranking metrics]
    F --> H[Latency, throughput, and cost metrics]
    G --> I[Candidate comparison]
    H --> I
```

For a fair comparison:

1. Use the same corpus, chunking strategy, metadata filters, and query set.
2. Generate document embeddings with each candidate model.
3. Build a separate index for each model.
4. Generate query embeddings with the corresponding model.
5. Retrieve the same K values and compare against relevance labels.
6. Measure indexing time, query latency, throughput, vector count, and cost.

Initially use exact nearest-neighbor search to isolate embedding quality from approximate-index behavior. Then evaluate shortlisted models with the production HNSW, IVF, or other index configuration.

### Example Comparison

| Metric | Model A | Model B | Model C |
| --- | ---: | ---: | ---: |
| Recall@5 | 89% | **94%** | 84% |
| Precision@5 | 72% | **78%** | 68% |
| MRR | 0.85 | **0.91** | 0.79 |
| NDCG@10 | 0.82 | **0.89** | 0.76 |
| P95 embedding latency | 45 ms | 95 ms | **25 ms** |
| Dimensions | 1,536 | 3,072 | **768** |
| Relative cost | Moderate | High | Low |

Model B may be appropriate for accuracy-critical retrieval, Model C for high-volume workloads if it meets the quality threshold, and Model A for a balanced workload. The best model is determined by the application’s quality, latency, cost, privacy, and capacity requirements—not by one metric.

### Storage and Indexing Cost

For Float32 vectors, raw vector storage is approximately:

```text
Storage = number of vectors × dimensions × 4 bytes
```

For 10 million vectors:

| Dimensions | Raw Float32 storage |
| ---: | ---: |
| 768 | 30.72 GB |
| 1,536 | 61.44 GB |
| 3,072 | 122.88 GB |

These figures exclude metadata, HNSW or IVF overhead, replicas, backups, and operational storage. Higher dimensionality does not guarantee better retrieval. Quantization, reduced dimensions, or a smaller model may provide a better cost-quality trade-off.

### Public Benchmarks Versus Domain Evaluation

Public benchmarks help shortlist candidates:

| Benchmark | Purpose |
| --- | --- |
| MTEB | Broad embedding tasks |
| BEIR | Information retrieval across domains |
| MIRACL | Multilingual information retrieval |
| STS | Semantic textual similarity |

Public scores do not guarantee performance on healthcare policies, financial reports, legal contracts, or an organization’s terminology. Public benchmarks are for shortlisting; domain-specific evaluation is for selection.

### End-to-End RAG Validation

Good standalone retrieval metrics do not automatically produce better answers. After shortlisting, hold the generator, prompts, reranker, context budget, and evaluation dataset constant and compare the complete pipeline:

| Retrieval evaluation | End-to-end RAG evaluation |
| --- | --- |
| Recall@K | Answer correctness |
| Precision@K | Faithfulness |
| MRR and NDCG | Answer relevancy and completeness |
| Retrieval latency | P95 end-to-end latency |
| Embedding cost | Cost per successful answer |

If two models produce equivalent answer quality after reranking, I may select the cheaper, faster, or easier-to-deploy model even if its standalone retrieval score is slightly lower.

### Production Selection Checklist

- Confirm that the model supports the required languages and domain vocabulary.
- Match the similarity metric and normalization assumptions to the model.
- Measure cold-start, batch, and online embedding latency.
- Estimate initial indexing and ongoing query costs.
- Include vector storage, index overhead, replicas, and backups in capacity planning.
- Check rate limits, data residency, privacy, and self-hosting requirements.
- Test document updates and re-embedding migration time.
- Version the model and embedding space; changing models generally requires re-embedding affected documents.
- Evaluate quality at the same retrieved-token budget.
- Use deterministic and end-to-end tests before deployment.

### Useful Tools

MTEB and BEIR help with standardized comparison; Sentence Transformers supports custom evaluation; `pytrec_eval` calculates ranking metrics; FAISS supports exact and ANN benchmarking; and RAGAS or DeepEval can measure end-to-end RAG quality.

### Interview Perspective

> I compare embedding models using a domain-specific golden dataset with queries, relevant documents, irrelevant documents, and hard negatives. I keep chunking, indexing, filters, and evaluation queries constant, then measure Recall@K, Precision@K, MRR, NDCG, latency, throughput, dimensions, storage, and cost. I first use exact search to isolate embedding quality, then validate shortlisted models with the production ANN index. Finally, I run an end-to-end RAG evaluation because better embedding metrics do not always produce better answers. I choose the most cost-efficient model that satisfies retrieval quality, privacy, and production SLAs.

## Explain reasoning models and controllable thinking. When are they worth the cost?

### Short Answer

Reasoning models are optimized to spend additional inference-time computation on difficult problems before producing a final answer. They may decompose a problem, explore alternatives, evaluate intermediate results, and correct mistakes. Controllable thinking lets an application vary that reasoning effort by request, using a qualitative level such as low, medium, or high or, where supported, a numerical thinking budget. The setting is not necessarily a guaranteed token count.

### Reasoning Models Versus Conventional Models

```mermaid
flowchart LR
    A[Input] --> B[Conventional model]
    B --> C[Direct generation]
    C --> D[Answer]

    A --> E[Reasoning model]
    E --> F[Additional inference computation]
    F --> G[Decompose and explore]
    G --> H[Evaluate and correct]
    H --> D
```

Reasoning models are useful when the correct answer requires dependent steps, planning, constraint handling, or verification. Conventional models can still perform reasoning, but reasoning models are specifically optimized to use more test-time computation when it is valuable.

### Controllable Reasoning Effort

| Effort | Typical behavior | Example |
| --- | --- | --- |
| Minimal or none | Little dedicated reasoning | Intent classification |
| Low | Limited reasoning | Entity extraction or simple summarization |
| Medium | Balanced quality and cost | Complex RAG query |
| High | Extensive planning and checking | Multi-agent planning or code debugging |
| Maximum | Highest compute allocation | Difficult mathematical or engineering problem |

The available levels and semantics vary by provider. Higher effort does not guarantee a correct answer; it must be evaluated on the target workload.

### Why Does Reasoning Cost More?

Additional internal reasoning tokens or inference compute increase token usage, latency, and infrastructure consumption. For example, with 1,000 input tokens, 500 visible output tokens, and 2,000 additional reasoning tokens, a request may cost substantially more than the same request without the extra computation. Exact pricing depends on the provider and billing model.

Consider total operational cost, not only inference cost. A more expensive model can be cheaper overall if it reduces failed tasks, retries, manual correction, or harmful business decisions.

### When Is It Worth the Cost?

| Workload | Initial choice |
| --- | --- |
| Classification | Minimal or low |
| Entity extraction | Low |
| Simple summarization | Low |
| FAQ RAG | Low |
| Multi-hop RAG | Medium or high |
| Complex document comparison | Medium or high |
| Multi-agent planning | High |
| Code generation and debugging | Medium or high |
| Mathematical problem-solving | High |
| Complex business-rule interpretation | High with validation |
| High-risk decisions | High with deterministic checks and human approval |

Reasoning is usually worthwhile when the task has multiple dependent steps, the correct solution is not obvious, errors are expensive, or better reasoning reduces retries and manual intervention. It is usually unnecessary for straightforward, repetitive transformations.

### Adaptive Reasoning in Production

I would avoid enabling maximum reasoning for every request. Instead, route by task complexity or progressively escalate after validation failure.

```mermaid
flowchart TD
    A[Incoming task] --> B[Classify complexity]
    B --> C[Select low, medium, or high effort]
    C --> D[Invoke model]
    D --> E{Validation passed?}
    E -->|Yes| F[Return response]
    E -->|No and budget remains| G[Escalate reasoning effort]
    G --> D
    E -->|No budget remains| H[Human review or failure]
```

```python
for effort in ["low", "medium", "high"]:
    response = call_llm(prompt, reasoning_effort=effort)

    if validate(response):
        return response

return escalate_to_human()
```

Validation may include JSON Schema checks, business rules, unit tests, groundedness checks, tool results, or deterministic calculations. Progressive escalation saves cost when most requests are easy, but repeated calls can increase latency, so it needs a budget and an evaluation.

### Evaluate the Business Outcome

Compare configurations using success rate, cost per successful task, latency, retry rate, manual-review rate, and failure severity. For example, a high-effort model may cost three times more per inference but reduce manual corrections enough to lower total operational cost.

The key optimization target is not cost per token; it is total cost per successful and safe business outcome.

### Production Considerations

- Route tasks using a calibrated complexity classifier or explicit workflow type.
- Keep reasoning budgets, deadlines, and monetary limits bounded.
- Validate outputs instead of assuming more reasoning means correctness.
- Use smaller or conventional models for simple steps.
- Track visible output tokens, reasoning usage where available, latency, retries, and cost.
- Apply deterministic checks to numerical, structured, and high-risk outputs.
- Use human-in-the-loop review for decisions with material business or safety impact.
- Evaluate quality and cost by task category; aggregate averages can hide regressions.

### Interview Perspective

> Reasoning models spend additional inference-time computation on complex problem-solving, while controllable thinking lets us adjust that effort by task. I would use low effort for classification, extraction, and simple FAQ retrieval, and higher effort for multi-hop RAG, code debugging, mathematical problems, multi-agent planning, and complex business rules. In production, I would implement adaptive routing or validation-driven escalation rather than using high effort for every request. I would compare accuracy, latency, retries, manual review, and total cost per successful outcome, with deterministic validation and human approval for high-risk decisions.

## How do you choose between LLMs for a production workload?

### Short Answer

I would not choose an LLM solely from public benchmarks or token price. I would build a workload-specific evaluation set and compare task quality, latency, cost per successful task, tool-calling reliability, availability, and enterprise governance. For diverse workloads, I would use routing or cascading so routine tasks use an efficient model while complex or high-risk tasks use a more capable model. Model names, pricing, and limits are version-sensitive and must be verified against current provider documentation before deployment.

### Evaluation Dimensions

| Dimension | Metrics or questions |
| --- | --- |
| Quality | Task accuracy, groundedness, hallucination rate, completeness |
| Latency | Time to first token, P50, P95, and P99 latency |
| Cost | Input/output tokens, retries, tool calls, and cost per successful task |
| Agentic capability | Tool selection, argument validity, task completion, recovery |
| Reliability | Error rate, rate limits, availability, throughput, fallback behavior |
| Governance | Data retention, residency, compliance, privacy, and version lifecycle |
| Capability fit | Context length, output limit, modalities, structured output, reasoning controls |

For an agentic application, end-to-end task completion is more meaningful than isolated response quality. A model that writes a good answer but fails to call tools correctly may be worse for the actual workload.

### Build a Workload-Specific Dataset

Create a representative golden set, for example 500–1,000 validated scenarios, covering:

- Simple and complex reasoning.
- Domain-specific questions and long-context tasks.
- Structured JSON generation.
- Function calling and multi-step tool execution.
- Ambiguous, edge-case, unanswerable, and adversarial inputs.
- Prompt-injection and data-governance cases.

Run candidates with equivalent tools, validation criteria, context, and workload mixes. Allow model-specific configuration where the provider requires it, but record every prompt, model version, reasoning setting, tool schema, and retry policy for reproducibility.

### Example Comparison

| Metric | Model A | Model B | Model C |
| --- | ---: | ---: | ---: |
| Task completion | 97% | 98% | 94% |
| Tool-calling accuracy | 98% | 97% | 95% |
| P95 latency | 4.2 s | 4.5 s | 1.8 s |
| JSON validity | 99% | 99% | 98% |
| Cost per task | $0.040 | $0.045 | $0.015 |

These values are hypothetical. If the business requires at least 96% task completion, Models A and B qualify for the primary workload, while Model C may still be appropriate for simpler, high-volume tasks.

### Cost at Production Scale

Calculate the complete execution cost, not only the advertised token rate:

```text
Cost per successful task = total execution cost / successful tasks
```

Include input and output tokens, reasoning tokens where billed, retries, tool calls, retrieval, caching, infrastructure, human review, and failed-task remediation. A cheaper model that retries frequently or requires manual correction can be more expensive overall than a higher-priced model with a better success rate.

### Model Routing Strategies

```mermaid
flowchart TD
    A[Incoming task] --> B[Classify task and risk]
    B --> C{Task route}
    C -->|Routine| D[Efficient model]
    C -->|Complex or high risk| E[More capable model]
    C -->|Validation failed| F[Escalate or fallback model]
    D --> G[Validate output]
    E --> G
    G --> H{Passed?}
    H -->|Yes| I[Return result]
    H -->|No| F
```

| Strategy | Description | Trade-off |
| --- | --- | --- |
| Static routing | Map predefined task types to models | Easy to test and operate; less flexible |
| Dynamic routing | Choose by complexity, risk, latency, or budget | More adaptive; harder to calibrate |
| Cascading | Start with a cheaper model and escalate after failure | Can reduce cost; adds latency on failures |

I would start with static routing because it is easier to test, debug, and monitor. I would add dynamic routing only when the workload diversity justifies its complexity.

### Production Architecture

Use an LLM gateway to provide a common interface across providers and centralize:

- Provider authentication and request normalization.
- Model and prompt versioning.
- Rate-limit handling, retries, and circuit breakers.
- Fallback models and outage routing.
- Token, latency, error, and task-success metrics.
- Shadow tests, canaries, and continuous evaluation.

Keep provider-specific prompts and output adapters versioned. A multi-model architecture creates extra maintenance and debugging work, so adopt it only when quality, cost, latency, or availability benefits justify the operational complexity.

### Interview Perspective

> I choose production LLMs through workload-specific benchmarking rather than public leaderboards or token price alone. I build a golden dataset covering normal, complex, tool-using, adversarial, and high-risk tasks, then compare task completion, accuracy, structured-output validity, latency, reliability, governance, and cost per successful task. For heterogeneous workloads, I use static routing first and consider dynamic routing or cascading when the evaluation shows a benefit. I deploy through an LLM gateway with versioning, fallbacks, circuit breakers, observability, shadow testing, and canary releases. The objective is the lowest total cost for a successful, safe business outcome while meeting production SLAs.
