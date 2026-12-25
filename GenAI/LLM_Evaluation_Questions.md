# LLM Evaluation Questions

- [How do you evaluate LLM outputs when there is no ground truth?](#how-do-you-evaluate-llm-outputs-when-there-is-no-ground-truth)
- [Explain the RAGAS evaluation framework](#explain-the-ragas-evaluation-framework)
- [How do you detect and handle hallucinations?](#how-do-you-detect-and-handle-hallucinations)

## How do you evaluate LLM outputs when there is no ground truth?

### Short Answer

When no reference answer exists, I use reference-free evaluation. I define task-specific quality criteria, evaluate the output against available evidence and business rules, compare alternative outputs where useful, and combine deterministic checks, LLM-as-a-Judge, human review, and production feedback. I would never rely on one LLM-generated score; objective validation should take priority wherever possible.

### Evaluation Strategy

```mermaid
flowchart TD
    A[LLM output] --> B[Deterministic checks]
    A --> C[LLM-as-a-Judge]
    A --> D[Human and production feedback]
    E[Source context or business rules] --> B
    E --> C
    B --> F[Quality gate]
    C --> F
    D --> F
    F --> G{Pass?}
    G -->|Yes| H[Accept response]
    G -->|No or uncertain| I[Retry, fallback, or human review]
```

### LLM-as-a-Judge

Give an evaluator model the user query, generated response, available context, and a task-specific rubric. Score dimensions such as:

| Dimension | Question |
| --- | --- |
| Relevance | Does the response address the user’s request? |
| Completeness | Does it cover the necessary aspects? |
| Coherence | Is it logically organized and understandable? |
| Faithfulness | Are claims supported by the provided context? |
| Instruction adherence | Did it follow the requested format and constraints? |
| Safety | Does it avoid harmful or disallowed content? |

Use structured output with scores, evidence, unsupported claims, and an evaluation status. Calibrate the judge against a small human-annotated set and pin the judge model, rubric, and prompt versions.

### Pairwise Evaluation

Ask a judge to compare two responses to the same query and select A, B, or a tie. This is useful for comparing models, prompt versions, fine-tunes, or retrieval configurations. Measure win rate and randomize which response is shown first in order to reduce position bias. Pairwise comparison is often easier for judges than assigning an absolute score.

### Groundedness and Faithfulness

Even without an expected answer, a trusted source may be available. In a RAG system, check whether each generated claim is supported by the retrieved context:

```text
Faithfulness = supported verifiable claims / total verifiable claims
```

If 8 of 10 claims are supported, the faithfulness score is 0.8. This does not guarantee factual correctness if the source itself is outdated or wrong, so source quality and freshness must also be evaluated.

### Deterministic and Execution-Based Evaluation

Objective checks are generally more reliable than an LLM judge when they are available:

| Use case | Evaluation method |
| --- | --- |
| Code generation | Execute unit and integration tests in a sandbox |
| SQL generation | Execute against a safe database and validate constraints |
| JSON generation | Validate against JSON Schema or Pydantic |
| Tool calling | Validate tool name, arguments, permissions, and result |
| Information extraction | Check types, ranges, required fields, and business rules |
| Agent task | Verify the final application state and side effects |

For example, if an agent is asked to create a support ticket, verify that the ticket exists with the correct fields rather than asking another model whether it probably succeeded.

### Self-Consistency

Generate several responses to the same input and compare them semantically. High disagreement can indicate ambiguity, uncertainty, or unstable reasoning. However, consistency is not correctness: a model can repeat the same wrong answer. Use self-consistency as a risk signal, not as proof of quality.

### Human and Production Feedback

Combine automated evaluation with:

- Subject-matter-expert reviews.
- Thumbs-up or thumbs-down feedback.
- User ratings and corrections.
- Task completion and resolution rates.
- Response regeneration rate.
- Human escalation rate.
- Support or business outcome metrics.

These are imperfect proxies, but they reveal real-world usefulness and failure modes that curated tests may miss. Sample production traffic under appropriate privacy and retention controls.

### LLM-as-a-Judge Risks and Mitigations

| Risk | Mitigation |
| --- | --- |
| Position bias | Randomize response order in pairwise tests |
| Verbosity bias | Score conciseness explicitly |
| Self-preference bias | Use a different model family as judge |
| Inconsistent scores | Use structured rubrics and calibration examples |
| Unsupported judgments | Require evidence-based explanations |
| Evaluation cost | Sample traffic and use smaller judges for low-risk cases |
| Prompt injection | Treat responses and retrieved content as untrusted data |

Use multiple judges or human adjudication for high-impact disagreements. Monitor agreement between automated and expert scores over time.

### Interview Perspective

> When ground truth is unavailable, I use a hybrid reference-free evaluation strategy. I define task-specific rubrics and combine deterministic checks, LLM-as-a-Judge, pairwise comparisons, groundedness checks, self-consistency signals, human review, and production outcomes. I calibrate automated judges against human assessments and use objective validation for code, JSON, SQL, tool calls, and application state. The key principle is to avoid treating a single LLM-generated score as truth; I select the strongest available evidence for each quality dimension and monitor it continuously in production.

## Explain the RAGAS evaluation framework

### Short Answer

RAGAS is a framework for evaluating Retrieval-Augmented Generation (RAG) systems by measuring retrieval and generation quality separately. Its core metrics include Context Precision, Context Recall, Faithfulness, Answer Relevancy, and Answer Correctness. The main benefit is diagnostic: the score pattern can show whether a poor answer came from missing or irrelevant context, weak grounding, or an incorrect generation step.

### What Does RAGAS Evaluate?

```mermaid
flowchart TD
    A[User question] --> B[Retriever]
    B --> C[Retrieved context]
    C --> D[LLM generator]
    D --> E[Generated answer]
    C --> F[Context Precision and Recall]
    C --> G[Faithfulness]
    E --> G
    A --> H[Answer Relevancy]
    E --> H
    E --> I[Answer Correctness]
    J[Reference answer] --> I
```

| Metric | What it measures | Typical input |
| --- | --- | --- |
| Context Precision | Whether relevant chunks rank above irrelevant chunks | Question, context, and sometimes reference |
| Context Recall | Whether the context contains the information needed for the answer | Question, context, and usually reference |
| Faithfulness | Whether answer claims are supported by retrieved context | Context and generated answer |
| Answer Relevancy | Whether the answer addresses the question | Question and generated answer |
| Answer Correctness | Whether the answer matches the reference meaning and facts | Generated and reference answers |

### Context Precision

Context Precision is rank-sensitive. If relevant chunks appear at the top and irrelevant chunks appear later, the score is higher than when the same chunks are retrieved in the opposite order. Low Context Precision can indicate weak embeddings, poor hybrid-search ranking, or an ineffective reranker.

### Context Recall

Context Recall asks whether the retrieved context contains all information required to answer the question. If a reference answer contains three required claims and the context supports only two:

```text
Context Recall = 2 / 3 = 0.67
```

Low Context Recall commonly points to poor chunking, insufficient top-k, weak query formulation, restrictive filters, or missing source documents. It is different from document Recall@K because it focuses on evidence coverage, not only whether a labeled document ID was retrieved.

### Faithfulness

Faithfulness evaluates grounding by breaking the generated answer into verifiable claims and checking them against the retrieved context. If three of four claims are supported:

```text
Faithfulness = 3 / 4 = 0.75
```

High faithfulness does not guarantee factual correctness: the source documents may be outdated or wrong. It only indicates that the answer is supported by the supplied context.

### Answer Relevancy

Answer Relevancy measures whether the response directly addresses the question. One common approach generates possible questions from the answer, embeds those questions, and compares them with the original question using semantic similarity. An answer can be highly relevant but factually incorrect, so relevancy must not be confused with correctness.

### Answer Correctness

Answer Correctness compares the generated answer with a reference answer using factual-claim comparison and semantic similarity. It requires a trusted reference. An answer that mentions heart health and stress but omits muscle strengthening may be relevant and partially correct, but incomplete relative to the reference.

### Which Metrics Require Ground Truth?

| Metric | Context required | Reference answer |
| --- | ---: | ---: |
| Context Precision | Yes | Depends on the variant |
| Context Recall | Yes | Typically yes |
| Faithfulness | Yes | No |
| Answer Relevancy | No | No |
| Answer Correctness | No | Yes |

RAGAS offers reference-based and reference-free variants for some metrics. Check the evaluator implementation and required inputs before interpreting a score.

### Diagnosing Score Patterns

Suppose an evaluation produces:

| Metric | Score |
| --- | ---: |
| Context Precision | 0.92 |
| Context Recall | 0.54 |
| Faithfulness | 0.95 |
| Answer Relevancy | 0.91 |
| Answer Correctness | 0.61 |

This pattern suggests a retrieval-coverage problem: the model faithfully uses the context, but the retriever did not provide enough evidence for a complete correct answer.

| Pattern | Likely problem | Potential response |
| --- | --- | --- |
| Low Context Precision | Irrelevant chunks | Improve reranking or hybrid search |
| Low Context Recall | Missing evidence | Improve chunking, query expansion, filters, or top-k |
| Low Faithfulness | Unsupported claims | Improve grounding, citations, and abstention |
| Low Answer Relevancy | Off-topic response | Improve instructions and answer format |
| High faithfulness, low correctness | Source is incomplete, stale, or wrong | Improve knowledge-base quality and retrieval |

### Production Evaluation

1. Create a representative golden dataset with questions, contexts, references, and answerable status.
2. Establish baseline RAGAS scores.
3. Evaluate changes to chunking, embeddings, vector indexes, hybrid search, reranking, prompts, and models.
4. Run evaluations in CI/CD as regression tests.
5. Sample production traffic for continuous quality evaluation.
6. Monitor quality with latency, token usage, cost, and user feedback.
7. Calibrate LLM-based scores against subject-matter-expert judgments.

RAGAS should complement, not replace, deterministic checks and human review for high-risk use cases.

### Limitations

- LLM-based evaluators can exhibit bias and inconsistent scoring.
- Evaluation consumes inference time and tokens.
- Scores depend on the evaluator model, prompt, and rubric.
- Reference-based metrics depend on reference quality.
- High faithfulness does not prove that the source is factually correct.
- Aggregate scores can hide failures in particular question categories or languages.

### Interview Perspective

> RAGAS is a RAG-specific evaluation framework that separates retrieval and generation quality. Context Precision and Context Recall evaluate whether the right evidence was retrieved and ranked, while Faithfulness, Answer Relevancy, and Answer Correctness evaluate the generated answer. Its main value is diagnosis: high faithfulness with low context recall means the model is using the available context correctly, but retrieval is missing necessary information. I would use RAGAS for baselines, experiments, regression testing, and sampled production monitoring, complemented by deterministic checks and human evaluation.

## How do you detect and handle hallucinations?

### Short Answer

I handle hallucinations through prevention, detection, and mitigation. I ground the model with trusted retrieval and tools, verify generated claims against authoritative evidence, and apply deterministic checks wherever possible. If a claim is unsupported, I retrieve better evidence or regenerate and verify again. If verification still fails, the system should abstain or escalate to a human rather than present an unsupported answer confidently.

### Types of Hallucination

| Type | Description | Example |
| --- | --- | --- |
| Factual | Incorrect real-world fact | Claiming Paris is Germany’s capital |
| Grounding | Unsupported by retrieved context | Inventing a contract clause |
| Citation | Fabricated source or reference | Citing a nonexistent paper |
| Instruction | Adds information outside the task | Extracting a field absent from a document |
| Agent | Fabricates an action or tool result | Claiming an email was sent without calling the tool |

### Claim-Level Verification

Break the answer into factual claims and compare each with trusted context:

```mermaid
flowchart TD
    A[Generated answer] --> B[Extract claims]
    B --> C[Retrieve authoritative evidence]
    C --> D[Verify each claim]
    D --> E{Supported?}
    E -->|Yes| F[Keep claim and citation]
    E -->|Contradicted| G[Remove or correct claim]
    E -->|Insufficient evidence| H[Retrieve more, abstain, or escalate]
```

Classify a claim as **supported**, **contradicted**, or **insufficient evidence**. Unsupported does not always mean false; it means the available evidence is not enough to establish the claim. Tools include LLM-as-a-Judge, RAGAS Faithfulness, Natural Language Inference (NLI), and independent fact-checking agents.

If two of three claims are supported, the faithfulness score is approximately `2/3 = 66.7%`, and the unsupported claim rate is `33.3%`.

### Detection Techniques

| Technique | Use |
| --- | --- |
| NLI | Classifies entailment, contradiction, or neutral relationships between evidence and claims |
| Self-consistency | Samples multiple answers and treats disagreement as an uncertainty signal |
| External verification | Checks facts against authoritative databases, documents, compilers, or application state |
| Uncertainty signals | Uses log probabilities, entropy, semantic disagreement, or model disagreement where available |
| Deterministic checks | Validates schemas, calculations, code, SQL, tool arguments, and final state |

Self-consistency is not proof of correctness: a model can repeat the same hallucination. Likewise, model confidence is not factual correctness; a model can be confidently wrong.

### Prevention

- Use RAG and high-quality retrieval to provide relevant evidence.
- Use authoritative tools for current data instead of model memory.
- Prompt the model to answer only from supplied context and cite evidence.
- Require an explicit insufficient-information response when evidence is missing.
- Use structured outputs and schema validation.
- Apply an abstention mechanism for low-confidence or high-risk cases.
- Use lower temperature when reducing sampling variability is useful, while remembering that it does not guarantee truth.

Example grounding instruction:

```text
Answer only from the supplied context.
For every factual claim, provide supporting evidence.
If the context is insufficient, say so clearly.
Do not invent facts, citations, or assumptions.
```

### Recovery After Detection

```mermaid
flowchart TD
    A[Generate response] --> B[Verify claims and citations]
    B --> C{Quality gate passed?}
    C -->|Yes| D[Return answer]
    C -->|No| E{Failure type}
    E --> F[Re-retrieve or rewrite query]
    E --> G[Correct tool arguments]
    E --> H[Remove unsupported claims]
    F --> I[Regenerate]
    G --> I
    H --> I
    I --> B
    B --> J{Retry limit exceeded?}
    J -->|Yes| K[Abstain or human review]
```

Regeneration alone is not a solution; the regenerated answer must pass verification again. Conflicting evidence should be checked against an authoritative source. High-risk answers should be blocked until verified.

### Production Metrics

| Metric | Purpose |
| --- | --- |
| Faithfulness | Measures support from retrieved evidence |
| Unsupported-claim rate | Tracks claims without adequate support |
| Contradiction rate | Tracks conflicts with trusted sources |
| Citation accuracy | Measures whether citations support claims |
| False-acceptance rate | Incorrect answers that pass the quality gate |
| False-rejection rate | Correct answers incorrectly blocked |
| Abstention rate | How often the system declines to answer |
| Recovery success rate | Successful correction after detection |

Calibrate thresholds with human-annotated data and the risk profile. Low-risk applications may sample verification; high-risk systems should use claim-level checks and human review for unresolved discrepancies.

### Trade-offs

Verification improves safety but adds latency and cost. Strict thresholds can block valid responses, while loose thresholds can accept hallucinations. Excessive abstention reduces usefulness. Select verification depth based on risk, and optimize for safe task completion rather than a single hallucination score.

### Interview Perspective

> I address hallucinations through prevention, detection, and mitigation. I use retrieval, grounded prompts, and authoritative tools to prevent unsupported answers. I detect issues with claim-level verification, faithfulness scoring, NLI, citation checks, and deterministic validation. When a claim fails, I re-retrieve, regenerate, and verify again. If the system still cannot establish sufficient evidence, it abstains or escalates to a human. The core principle is to treat the LLM as a probabilistic generator, not a source of truth; verification should rely on independent authoritative evidence wherever possible.
