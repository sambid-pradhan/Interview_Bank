# LLMOps Questions

- [Describe CI/CD for LLM applications](#describe-cicd-for-llm-applications)
- [How do you handle rate limits and quotas?](#how-do-you-handle-rate-limits-and-quotas)
- [How do you handle model updates and deprecations from providers?](#how-do-you-handle-model-updates-and-deprecations-from-providers)
- [How do you design a feedback loop for continuous improvement?](#how-do-you-design-a-feedback-loop-for-continuous-improvement)

## Describe CI/CD for LLM applications

### Short Answer

CI/CD for LLM applications extends traditional software delivery with prompt, model, embedding, retrieval, tool, dataset, and evaluation versioning. It combines normal software tests with golden-dataset evaluations, security checks, latency and cost checks, and quality gates. Candidates that pass are deployed progressively through shadow or canary releases, monitored for both system health and response quality, and rolled back when regressions appear.

### Traditional CI/CD Versus LLM CI/CD

| Traditional CI/CD | LLM CI/CD |
| --- | --- |
| Version application code | Version code, prompts, models, tools, and configuration |
| Unit and integration tests | Software tests plus statistical and semantic evaluations |
| Deterministic assertions | Quality thresholds and regression tolerances |
| Application artifacts | Application, prompt, model, index, and evaluation artifacts |
| Performance testing | Latency, tokens, throughput, and cost testing |
| Infrastructure monitoring | Infrastructure, quality, safety, and drift monitoring |
| Code rollback | Rollback code, prompts, models, retrieval, and configuration |

### End-to-End Pipeline

```mermaid
flowchart LR
    A[Git: code, prompts, configs, evals] --> B[CI tests]
    B --> C[Golden dataset evaluation]
    C --> D[Security, latency, and cost checks]
    D --> E{Quality gates passed?}
    E -->|No| F[Block release]
    E -->|Yes| G[Build versioned artifact]
    G --> H[Dev and staging]
    H --> I[Shadow or canary deployment]
    I --> J[Production monitoring]
    J --> K{Regression?}
    K -->|Yes| L[Rollback and investigate]
    K -->|No| M[Promote traffic]
    L --> N[Update regression dataset]
    N --> B
```

### Version Everything

An LLM application’s behavior depends on more than source code. Version:

- Application code and container image.
- System prompts and prompt templates.
- LLM model snapshot and inference parameters.
- Embedding model and vector-index version.
- Chunking, retrieval, reranking, and context configuration.
- Tool schemas, agent policies, and workflow definitions.
- Golden datasets, evaluation prompts, metrics, and thresholds.

Example release manifest:

```yaml
release: v2.4.0
application_version: v1.8.0
prompt_version: v3.2
model: model-snapshot-b
embedding_model: embedding-v2
retrieval_config: v1.5
evaluation_dataset: v2.1
```

This makes releases reproducible and helps identify which component caused a regression.

### Continuous Integration

When code, prompts, models, or retrieval configuration changes, run:

| Test | What it validates |
| --- | --- |
| Unit tests | Business logic, parsing, and preprocessing |
| Integration tests | Model APIs, vector stores, tools, and services |
| LLM evaluation | Correctness, relevance, faithfulness, and completeness |
| Regression tests | Previously working scenarios remain acceptable |
| Security tests | Prompt injection, data leakage, and tool authorization |
| Performance tests | Latency, throughput, token usage, and concurrency |
| Cost tests | Cost per request and cost per successful task |

### Multi-Dimensional Quality Gates

Do not deploy only because the code compiles. Compare the candidate with a production baseline on the same golden dataset:

| Metric | Baseline | Candidate | Gate |
| --- | ---: | ---: | --- |
| Faithfulness | 92% | 95% | Pass |
| Answer relevance | 91% | 94% | Pass |
| Task success | 96% | 97% | Pass |
| P95 latency | 2.4 s | 2.7 s | Pass |
| Cost per request | $0.010 | $0.014 | Fail if budget is exceeded |
| Security tests | 100% | 100% | Pass |

A candidate can improve quality and still be blocked if it violates cost, latency, safety, or reliability limits. Because outputs are probabilistic, use representative datasets, repeated evaluations where necessary, and tolerance bands rather than exact text matching.

### Continuous Delivery and Progressive Deployment

| Strategy | How it works |
| --- | --- |
| Shadow deployment | Candidate receives copied requests but does not serve user responses |
| Canary deployment | Candidate serves a small traffic percentage |
| A/B testing | Compare versions across controlled user groups |
| Blue-green deployment | Maintain two environments and switch traffic |
| Feature flags | Enable models, prompts, or capabilities for selected users |

Monitor quality, latency, errors, cost, safety, and task completion before increasing canary traffic. Shadow deployments for agents must use mocked or read-only tools to avoid duplicate transactions and side effects. Roll back to the previous version when production metrics regress.

### Independent Prompt and Model Releases

Not every change should rebuild the entire application:

| Change | Release approach |
| --- | --- |
| Application code | Build and deploy a versioned container |
| Prompt | Publish an approved prompt version |
| Model | Update a versioned model configuration |
| Retrieval parameters | Release validated configuration |
| Embedding model | Re-embed documents, build a new index, and switch traffic |

Every independent release still needs its relevant quality, safety, latency, and cost gates. Embedding-model changes are especially disruptive because the existing vectors are not generally compatible with the new embedding space.

### Production Monitoring and Feedback

CI/CD does not end after deployment. Monitor operational metrics, response quality, safety, cost, and data freshness. Sample production responses asynchronously, apply rule-based and LLM-based checks, collect human feedback, and convert confirmed failures into regression cases for future releases.

### Technology Stack

| Component | Options |
| --- | --- |
| Source control | Git and GitHub |
| CI/CD | GitHub Actions, Jenkins, Azure DevOps |
| LLM evaluation | DeepEval, RAGAS, Promptfoo |
| Prompt management | Langfuse or LangSmith |
| Artifacts | Container registry or MLflow |
| Deployment | Docker, Kubernetes, Argo CD |
| Observability | OpenTelemetry, Langfuse, Prometheus, Grafana |
| Feature flags | LaunchDarkly or Unleash |

### Interview Perspective

> I extend traditional CI/CD for LLM applications by versioning code, prompts, models, embeddings, retrieval configuration, tools, and evaluation datasets. CI runs unit and integration tests, security checks, golden-dataset evaluations, and latency and cost tests. I compare candidates against a baseline using multi-dimensional quality gates rather than one accuracy score. Passing releases move through staging, shadow or canary deployment, and monitored traffic promotion. I keep rollback artifacts, separate prompt and model releases where practical, and continuously convert production failures into regression tests. The key principle is that LLM CI/CD must prevent regressions in intelligence, safety, reliability, and cost—not only software functionality.

## How do you handle rate limits and quotas?

### Short Answer

I handle LLM rate limits through proactive admission control, reactive failure handling, and capacity management. I enforce distributed RPM, TPM, concurrency, spending, and per-tenant quotas before dispatching requests; queue or shed load when capacity is unavailable; retry temporary throttling with bounded exponential backoff and jitter; and route to approved fallback models when appropriate. The goal is to control demand before it overwhelms provider capacity, not simply retry every HTTP 429.

### Types of Limits

| Limit | Meaning |
| --- | --- |
| RPM | Requests per minute |
| TPM | Tokens per minute |
| RPD / TPD | Requests or tokens per day |
| Concurrency | Simultaneous in-flight requests |
| Spending quota | Maximum permitted cost |

The effective bottleneck may be tokens rather than requests. If a provider permits 1,000 RPM and 200,000 TPM, while each request uses 2,000 tokens, the token limit allows only approximately 100 requests per minute:

```text
200,000 tokens/minute ÷ 2,000 tokens/request = 100 requests/minute
```

Provider accounting may include estimated input tokens, reserved output tokens, or other provider-specific rules, so capacity estimates should be conservative and reconciled with actual usage.

### Production Architecture

```mermaid
flowchart LR
    A[Users and applications] --> B[API gateway]
    B --> C[Distributed rate limiter]
    C --> D{Quota available?}
    D -->|No| E[Queue, reject, or shed load]
    D -->|Yes| F[Priority queue]
    F --> G[LLM router]
    G --> H[Primary provider]
    G --> I[Approved fallback]
    H --> J[Response]
    I --> J
    K[Metrics and quota manager] --> C
    K --> G
```

For multiple application pods, store shared limiter state in Redis or another strongly consistent shared system with atomic operations. A per-process limiter can cause every pod to believe it has the full provider quota.

### Proactive Rate Limiting

Common algorithms include:

| Algorithm | Behavior |
| --- | --- |
| Fixed window | Counts requests within fixed time intervals |
| Sliding window | Counts requests over a rolling interval |
| Token bucket | Replenishes permits continuously and allows controlled bursts |
| Leaky bucket | Processes work at a controlled output rate |

Token buckets are useful for bursty LLM traffic. Maintain separate controls for RPM, estimated TPM, and concurrency. Estimate tokens before dispatch, reserve capacity, and reconcile the reservation with actual provider accounting afterward.

### Handling HTTP 429

Even proactive controls can miss provider-side limits. For temporary throttling, use:

- The provider’s `Retry-After` value when available.
- Exponential backoff.
- Random jitter.
- A maximum retry count.
- An overall request deadline.
- A circuit breaker when the provider remains unhealthy.

```python
import asyncio
import random

async def call_with_retry(call_llm, max_retries=4):
    for attempt in range(max_retries + 1):
        try:
            return await call_llm()
        except RateLimitError as error:
            if attempt == max_retries:
                raise

            retry_after = get_retry_after_seconds(error)
            delay = retry_after if retry_after is not None else min(30, 2**attempt)
            await asyncio.sleep(delay + random.uniform(0, 1))
```

Jitter prevents a thundering herd: if many workers receive a 429 simultaneously, they should not all retry at exactly the same time. Do not repeatedly retry an exhausted billing or daily quota; wait for reset, request more capacity, or route elsewhere.

### Queuing and Backpressure

Queues absorb temporary spikes but cannot solve sustained capacity shortages. Use bounded queues, expiration deadlines, per-tenant queue limits, priority scheduling, and load shedding. Interactive chat should have short wait limits, while offline document processing can tolerate longer queues.

When the queue is full, fail quickly with a useful response or schedule asynchronous work instead of allowing unbounded memory growth and latency.

### Token Optimization

Reducing token usage directly improves TPM-constrained throughput:

- Compress prompts and conversation history.
- Retrieve fewer, more relevant chunks.
- Set appropriate output-token limits.
- Cache repeated embeddings or responses where safe.
- Use smaller models for simple tasks.
- Stop unnecessary agent iterations.
- Use batch APIs for non-real-time work.

### Routing and Fallbacks

If the primary model is rate-limited or unavailable, an LLM router can use an approved fallback with independent capacity. The fallback must satisfy the application’s quality, security, compliance, structured-output, and latency requirements. A critical business decision should not silently switch to a weaker model without validation or disclosure.

Use static routing first; add dynamic routing based on task complexity, quota state, risk, and budget only when its operational benefit justifies the complexity.

### Multi-Tenant Quotas

Enforce hierarchical limits at organization, tenant, workspace, user, model, and workflow levels. Allocate weighted tenant quotas with a shared reserve so one tenant cannot consume all provider capacity:

```text
Shared provider capacity: 1,000,000 TPM
Tenant A:                  400,000 TPM
Tenant B:                  300,000 TPM
Tenant C:                  200,000 TPM
Shared reserve:            100,000 TPM
```

This supports fairness, cost control, noisy-neighbor isolation, and predictable service objectives.

### Monitoring and Capacity Planning

| Metric | Why it matters |
| --- | --- |
| HTTP 429 rate | Detects provider throttling |
| RPM/TPM utilization | Shows proximity to limits |
| Queue depth and wait time | Shows capacity and user-experience pressure |
| Retry rate | Detects retry amplification |
| Fallback rate | Indicates primary saturation or outages |
| Token usage per tenant | Supports fairness and billing |
| Quota rejection rate | Identifies unmet demand |
| Circuit-breaker state | Shows provider health and routing changes |

Alert before sustained utilization reaches capacity so the team has time to optimize prompts, adjust routing, or request a quota increase.

### Interview Perspective

> I handle rate limits at three levels: proactive admission control, reactive failure handling, and capacity management. I use distributed RPM, TPM, concurrency, spending, and tenant limiters backed by shared state such as Redis, estimate token usage before dispatch, and queue or shed load when capacity is exhausted. Temporary 429s receive bounded exponential backoff with jitter and respect for `Retry-After`; exhausted quotas do not receive pointless retries. I use approved fallback models, monitor queue depth, utilization, retry and fallback rates, and enforce hierarchical tenant quotas. Rate limiting is about controlling demand before it exceeds capacity, not merely retrying failures.

## How do you handle model updates and deprecations from providers?

### Short Answer

I treat provider model updates and deprecations as controlled production releases, not simple configuration changes. I pin production versions where supported, centralize model configuration in a registry, monitor provider lifecycle notices, evaluate replacements against the existing golden dataset, and deploy them through shadow testing and canaries. I maintain rollback and independently validated fallback options, while treating embedding-model migrations as a separate re-indexing project.

### Types of Provider Changes

| Change | Possible impact |
| --- | --- |
| New model release | Quality, capability, latency, or cost changes |
| Snapshot update | Behavioral regressions without code changes |
| Deprecation | Migration required before retirement |
| API change | Request or response compatibility issues |
| Pricing or rate-limit change | Higher cost or lower throughput |
| Embedding-model change | Existing vectors may be incompatible |
| Safety-policy change | Different refusals and task-completion behavior |

### Model Lifecycle Architecture

```mermaid
flowchart TD
    A[Provider announcement] --> B[Model registry]
    B --> C[Impact inventory]
    C --> D[Candidate evaluation]
    D --> E{Quality gates passed?}
    E -->|No| F[Optimize or select another model]
    E -->|Yes| G[Shadow test]
    G --> H[Canary deployment]
    H --> I[Progressive rollout]
    I --> J[Monitor and maintain fallback]
```

The application should call a model gateway or provider abstraction rather than hardcoding provider-specific model IDs throughout multiple services.

### Pin Versions and Maintain a Registry

```text
# Floating alias
model = "model-latest"

# Pinned production snapshot
model = "model-snapshot-2026-10-15"
```

Floating aliases receive provider changes automatically and are useful for experimentation. Pinned snapshots provide more predictable behavior but still require migration planning because they may eventually be retired.

A central registry should track model ID, provider, capabilities, context and output limits, pricing, rate limits, compatible prompts, lifecycle status, retirement date, evaluation results, fallback models, and application dependencies:

```yaml
models:
  document_extraction:
    provider: provider_a
    primary: model-snapshot-v1
    candidate: model-snapshot-v2
    fallback: approved-alternative
    status: active
    prompt_version: v3.2
    timeout_seconds: 30
    max_output_tokens: 4096
```

### Migration Pipeline

1. Monitor official provider release notes and deprecation notices.
2. Identify every application, workflow, prompt, tool, and model dependency affected.
3. Define replacement capability, compliance, latency, and cost requirements.
4. Test API compatibility, structured outputs, prompts, tools, safety, and long context.
5. Run the candidate against the current golden dataset and production baseline.
6. Perform shadow testing and a small canary rollout.
7. Promote gradually while monitoring quality and operations.
8. Keep a validated fallback and complete migration before the retirement deadline.

### Regression Evaluation

A newer model is not automatically better. Compare:

| Dimension | What to check |
| --- | --- |
| Quality | Correctness, faithfulness, task completion, completeness |
| Agent behavior | Tool selection, argument validity, trajectory, and recovery |
| Compatibility | Prompt behavior, JSON schemas, context limits, API semantics |
| Safety | Refusal behavior, injection resistance, and data handling |
| Operations | P95 latency, throughput, error rate, and rate limits |
| Economics | Token usage, cost per request, and cost per successful task |

For agents, evaluate the full execution trajectory and side effects, not only the final text.

### Progressive Deployment and Rollback

Use shadow testing, then 5%, 25%, 50%, and 100% canary stages as appropriate. At each stage compare task success, safety, latency, cost, tool calls, refusal rates, and errors against the stable version. Roll back configuration when metrics regress.

Once the old model is retired, rollback to it may no longer be possible. Complete migration early and maintain an independently validated fallback. Avoid switching model versions midway through a long-running agent execution unless that compatibility has been explicitly tested.

### Provider Abstraction

A common interface can translate application requests to multiple providers:

```python
class LLMProvider:
    async def generate(self, messages, config):
        raise NotImplementedError

class ProviderA(LLMProvider):
    async def generate(self, messages, config):
        return await provider_a_client.generate(messages, config)
```

Tools such as an LLM gateway or a custom adapter layer can reduce API coupling. However, abstraction solves interface compatibility, not behavioral compatibility. Different models may require different prompts, reasoning settings, tool schemas, and output adapters.

### Embedding-Model Deprecation

Generation-model migration and embedding-model migration differ. Embeddings from different models generally belong to different vector spaces, so querying old document vectors with a new query encoder can degrade retrieval even when dimensions match.

1. Build a new vector index.
2. Re-embed existing documents with the replacement model.
3. Dual-write new and updated documents during migration.
4. Compare retrieval and end-to-end RAG metrics.
5. Switch query encoding and index selection together.
6. Retain the old pipeline temporarily for rollback if available.
7. Decommission the old index after validation.

### Best Practices

- Maintain an inventory of model dependencies and retirement dates.
- Pin production snapshots where supported.
- Avoid preview models for critical workloads unless lifecycle risk is acceptable.
- Version prompts, models, tools, and evaluation data together.
- Add model-regression tests to CI/CD.
- Monitor quality, latency, refusal rate, cost, and tool behavior after changes.
- Maintain at least one validated fallback for critical workloads.
- Migrate well before provider shutdown deadlines.

### Interview Perspective

> I handle model updates and deprecations through controlled lifecycle management. I pin production versions, centralize configuration in a model registry, and use a provider abstraction to limit application-wide dependencies. When a provider announces a change, I inventory affected workloads, evaluate the replacement against golden datasets, and test prompts, structured outputs, tools, safety, latency, and cost. After quality gates pass, I use shadow testing and canary rollout with rollback and a validated fallback. Embedding changes require a parallel index, re-embedding, and coordinated switching of the query encoder and index. Models should be treated as versioned, replaceable dependencies with release gates and disaster recovery.

## How do you design a feedback loop for continuous improvement?

### Short Answer

I collect explicit user feedback, implicit usage signals, human corrections, automated evaluations, and execution traces. I classify failures by root cause, convert validated failures into regression cases, improve the responsible component, and test the candidate against an independent baseline before controlled deployment. Production metrics then show whether the change genuinely improves quality, safety, latency, and cost.

### Feedback Loop

```text
Production traces and feedback → Failure classification → Root-cause analysis
        ↑                                                        ↓
Monitoring and rollback ← Canary deployment ← Evaluation and regression tests
                                      ↓
                         Application improvement
```

### Collect and Classify Feedback

- **Explicit:** ratings, thumbs up/down, written corrections, and expert review.
- **Implicit:** regeneration, repeated questions, abandonment, and task acceptance. These are signals, not proof of failure.
- **Automated:** task-success checks, evaluator scores, schema validation, guardrail failures, and tool outcomes.

Correlate every feedback event with its execution trace: query, response, model and prompt versions, retrieved documents, tool results, evaluation scores, and user correction. Mask sensitive data according to governance policy.

Do not treat every failure as a prompt problem. Root causes may include missing knowledge, poor retrieval, incorrect context use, faulty business logic, tool-selection errors, invalid output structure, latency, cost, or security issues. Prioritize by frequency, severity, and business impact; rare privacy, security, compliance, or financial-decision failures may need immediate attention.

### Turn Failures into Improvements

Validated production failures become versioned regression examples. Keep separate development, validation, independent regression, and adversarial datasets to avoid testing on the same examples used for optimization.

| Root cause | Typical improvement |
| --- | --- |
| Retrieval or missing knowledge | Improve ingestion, chunking, embeddings, hybrid search, or reranking |
| Hallucination | Improve grounding, verification, and refusal behavior |
| Tool or business-logic failure | Fix schemas, authorization, tool descriptions, or deterministic rules |
| Latency or cost | Use caching, routing, batching, smaller models, or fewer calls |
| Safety failure | Strengthen validation, guardrails, and access controls |

Fine-tuning is only one option and is often unnecessary. Choose the remedy based on the diagnosed component, then compare the candidate with the production baseline on quality, safety, latency, cost, and tool success. Deploy only after it passes release gates, using shadow traffic, canary rollout, or controlled A/B testing. Monitor the release and roll back if behavior degrades.

### Fast and Slow Loops

- **Fast loop:** recover the current request with retries, retrieval repair, a fallback model, output validation, or human escalation.
- **Slow loop:** aggregate failures, perform root-cause analysis, expand evaluation datasets, improve the system, and release a validated version.

An agent should not automatically rewrite and deploy its own prompts from a single complaint; changes need review, evaluation, versioning, and normal release controls.

### Interview Perspective

> I build a closed-loop process around production traces, explicit and implicit feedback, human corrections, and automated evaluation. I classify failures by root cause, turn validated failures into regression tests, improve the relevant component, and compare the candidate with the production baseline. After quality, safety, latency, and cost gates pass, I use a canary release with monitoring and rollback. The fast loop recovers an individual request, while the slow loop prevents the same class of failure from recurring.
