# LLM Observability Questions

- [How do you implement observability for LLM applications?](#how-do-you-implement-observability-for-llm-applications)

## How do you implement observability for LLM applications?

### Short Answer

LLM observability monitors not only whether the system is technically running, but also whether it produces useful, grounded, safe, and cost-effective results. I implement it across infrastructure metrics, distributed traces for retrieval/model/tool calls, and asynchronous quality evaluation. Every request receives a correlation ID, and dashboards connect latency, tokens, cost, quality, safety, and task outcomes to the model, prompt, retrieval, and application versions that produced them.

### What Should Be Monitored?

| Category | Example metrics |
| --- | --- |
| Operational | Throughput, availability, error rate, P95/P99 latency, timeouts |
| LLM performance | Time to first token, tokens per second, input/output tokens |
| Cost | Cost per request, session, tenant, and successful task |
| Response quality | Faithfulness, relevance, hallucination rate, task success |
| Safety | Prompt injection, PII leakage, harmful output, unauthorized tool calls |
| Agent behavior | Tool success, iterations, task completion, human intervention, loop timeouts |

Traditional monitoring may report HTTP 200 even when the answer is hallucinated or unsafe. LLM observability therefore combines system health with AI-specific quality and safety signals.

### Distributed Tracing

Give each request a trace ID and record spans for each meaningful operation:

```mermaid
flowchart LR
    A[User request] --> B[API span]
    B --> C[Retrieval span]
    C --> D[Reranker span]
    D --> E[LLM generation span]
    E --> F[Tool or agent spans]
    F --> G[Quality evaluation span]
    G --> H[Response]
```

Capture, subject to privacy policy:

- Model and provider version.
- Prompt and configuration version.
- Input and output token counts.
- Latency, cost, retries, and errors.
- Retrieved document IDs and relevance scores.
- Tool names, arguments, results, and authorization outcomes.
- Agent decisions, iteration count, and termination reason.
- Faithfulness, relevance, safety, and other evaluation scores.

Tracing makes it possible to distinguish a slow vector search from a slow model call, a retrieval failure from a generation failure, and a tool failure from an orchestration bug.

### Continuous Evaluation

Do not run an expensive judge synchronously on every request by default. Evaluate asynchronously using risk-based sampling:

```mermaid
flowchart TD
    A[Production response] --> B[Redact sensitive data]
    B --> C[Rule-based checks]
    B --> D[Sampled LLM-as-a-Judge]
    B --> E[Human feedback]
    C --> F[Evaluation results]
    D --> F
    E --> F
    F --> G[Dashboards and alerts]
    F --> H[Regression dataset]
```

Use offline evaluation before deploying changes to models, prompts, embeddings, retrieval, or tools. Use online sampled evaluation and human feedback after deployment. Convert confirmed failures into regression cases.

### Dashboards and Alerts

A useful dashboard combines technical, quality, safety, and business measures:

| Metric | Example alert condition |
| --- | --- |
| P95 latency | Above the service objective |
| Error rate | Above the agreed threshold |
| Faithfulness | Below the calibrated quality floor |
| Cost per request | Significantly above baseline |
| Agent iterations | Exceeds the configured limit |
| Sensitive-data leakage | Any confirmed occurrence |
| Task success | Drops below the business target |

Thresholds must be calibrated against baselines, evaluation reliability, SLAs, and risk. A single aggregate score can hide failures for one tenant, language, model, or task category, so dashboards should support those dimensions.

### Technology Stack

| Tool | Purpose |
| --- | --- |
| OpenTelemetry | Vendor-neutral traces and instrumentation |
| Langfuse or LangSmith | LLM traces, prompts, evaluations, and cost tracking |
| Prometheus and Grafana | Metrics, dashboards, and alerts |
| RAGAS or DeepEval | RAG and LLM quality evaluation |
| Datadog or Dynatrace | Infrastructure and application monitoring |

### Production Best Practices

- Propagate correlation IDs through APIs, retrieval, LLM calls, tools, and workers.
- Version prompts, models, embedding models, retrievers, and evaluation rubrics.
- Mask PII, PHI, credentials, tokens, and confidential content before logging.
- Use adaptive sampling to control observability cost.
- Retain detailed failed traces according to data-protection and retention policies.
- Track metrics by tenant, model, use case, application version, and deployment.
- Separate real-time operational alerts from asynchronous quality evaluation.
- Use shadow traffic and canary deployments for model or prompt changes.
- Monitor provider rate limits, fallback use, queue depth, and circuit-breaker state.

### Interview Perspective

> I implement LLM observability across infrastructure metrics, LLM-specific distributed tracing, and continuous quality evaluation. I instrument retrieval, reranking, model calls, tool execution, and agent decisions with OpenTelemetry and an LLM tracing platform. I monitor latency, tokens, cost, errors, task completion, faithfulness, relevance, hallucinations, and safety. Quality evaluation runs asynchronously using rules, sampled LLM judges, and human feedback. Dashboards and alerts connect regressions to model, prompt, retrieval, or deployment changes, and confirmed failures become regression tests.

The key distinction is that traditional observability tells us whether the system is running; LLM observability also tells us whether it is producing reliable, safe, and economically acceptable results.
