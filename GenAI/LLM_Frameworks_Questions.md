# LLM Frameworks Questions

- [What is DSPy and when would you use it?](#what-is-dspy-and-when-would-you-use-it)

## What is DSPy and when would you use it?

### Short Answer

DSPy is a declarative framework for programming and optimizing LLM applications. Instead of manually maintaining prompt strings, developers define task signatures, compose modules, provide examples, and specify evaluation metrics. DSPy optimizers then search for better instructions and demonstrations—and, with supported approaches, can assist with model-weight optimization. I would use it when an LLM application has representative data, a measurable objective, and enough complexity for systematic optimization to be worthwhile.

### Traditional Prompting Versus DSPy

| Traditional prompt engineering | DSPy |
| --- | --- |
| Write a prompt manually | Define a task signature |
| Inspect failures and edit text | Provide examples and a metric |
| Repeat manual experiments | Run an optimizer over the LLM program |
| Optimize individual prompts | Optimize a composed application against an objective |

DSPy shifts the focus from “what wording should I try?” to “what program, examples, and metric produce the desired behavior?”

### Core Components

| Component | Purpose |
| --- | --- |
| Signatures | Declare inputs, outputs, and task behavior |
| Modules | Define how the LLM performs a task |
| Examples | Provide representative training or demonstration data |
| Metrics | Measure output quality |
| Optimizers | Search for better instructions and demonstrations |

### Signatures and Modules

A signature defines what the task should do without manually writing the complete prompt:

```python
import dspy

class SentimentClassification(dspy.Signature):
    """Classify the sentiment of a customer review."""

    review: str = dspy.InputField()
    sentiment: str = dspy.OutputField(
        desc="positive, negative, or neutral"
    )

classifier = dspy.Predict(SentimentClassification)
result = classifier(review="The product quality is excellent!")
print(result.sentiment)
```

The signature defines the task, while the module defines the execution strategy. Common modules include `dspy.Predict`, `dspy.ChainOfThought`, `dspy.ReAct`, and custom `dspy.Module` pipelines.

### How Optimization Works

1. Configure the language model.
2. Create representative examples.
3. Define an evaluation metric.
4. Compile the initial DSPy program with an optimizer.
5. Evaluate candidate instructions and demonstrations.
6. Validate the selected program on an independent test set.

```python
lm = dspy.LM("provider/model")
dspy.configure(lm=lm)

trainset = [
    dspy.Example(
        review="Great, another broken product.",
        sentiment="negative",
    ).with_inputs("review"),
]

def accuracy(example, prediction, trace=None):
    return example.sentiment == prediction.sentiment

optimizer = dspy.MIPROv2(metric=accuracy, auto="light")
optimized = optimizer.compile(classifier, trainset=trainset)
```

The example demonstrates the API pattern. A real optimization run requires a representative dataset, an independent test split, a configured provider, and validation that the metric reflects the business objective.

### Optimizer Choices

| Optimizer | Approach | Typical use |
| --- | --- | --- |
| LabeledFewShot | Selects labeled demonstrations | Simple few-shot tasks |
| BootstrapFewShot | Generates and selects successful demonstrations | Improving few-shot behavior |
| BootstrapFewShotWithRandomSearch | Explores demonstration combinations | Alternative example selection |
| MIPROv2 | Jointly optimizes instructions and demonstrations | Complex multi-stage programs |
| GEPA | Uses textual feedback to evolve instructions | Failures with explainable feedback |
| BootstrapFinetune | Produces data for model fine-tuning | When weight-level adaptation is justified |

Numerical metrics and textual feedback provide different signals. For example, “accuracy = 0” says a prediction failed, while “the model interpreted a sarcastic complaint as positive” can guide a better instruction or example.

### DSPy in a RAG Pipeline

DSPy can optimize several RAG components jointly rather than treating every prompt independently:

```mermaid
flowchart LR
    A[User question] --> B[Query rewriting module]
    B --> C[Retriever]
    C --> D[Answer generation module]
    D --> E[Verification module]
    E --> F[Final answer]
    G[End-to-end metric] --> B
    G --> D
    G --> E
```

The optimization objective can combine answer correctness, faithfulness, relevance, citation accuracy, or a business-specific success metric. A component-level improvement is not necessarily an end-to-end improvement, so evaluate the complete pipeline.

### DSPy Compared with Other Approaches

| Aspect | LangChain or LangGraph | DSPy | Fine-tuning |
| --- | --- | --- | --- |
| Primary purpose | Application workflow and agent orchestration | LLM program optimization | Model-weight adaptation |
| Prompt handling | Usually developer-defined | Programmatically optimized | Behavior learned in weights |
| Changes model weights | Not inherently | Optional for supported optimizers | Yes |
| Main input | Application components and workflow | Examples and evaluation metric | Training dataset and objective |
| Best fit | Build and orchestrate systems | Systematically improve LLM programs | Adapt a model to a stable domain behavior |

These tools are complementary. For example, LangGraph can orchestrate an agent workflow, DSPy can optimize a retrieval or answer module, and Langfuse can observe and evaluate production executions.

### When Would I Use DSPy?

Use DSPy when the application has:

- A measurable evaluation metric.
- Representative examples and an independent test set.
- Repeated prompt or pipeline optimization needs.
- A complex multi-stage LLM workflow.
- A benefit from model migration or cheaper-model optimization.

Typical use cases include document extraction, difficult classification, RAG query rewriting, answer generation, verification, and enterprise automation.

### When Would I Avoid It?

Avoid DSPy when a simple prompt already meets the quality target, the task has no reliable metric or representative examples, the application is one-off content generation, or optimization cost exceeds the expected benefit. DSPy is only as useful as the objective it optimizes; a flawed metric can produce a better score without improving the real business outcome.

### Production Deployment

Run optimization offline, not during every user request. Store the optimized instructions, demonstrations, module configuration, model configuration, metric version, and evaluation results as a versioned artifact. Validate on an independent test set, deploy through normal CI/CD gates, and monitor production latency, token consumption, cost, and quality. Optimized few-shot demonstrations can improve accuracy while increasing prompt size and inference cost.

### Interview Perspective

> DSPy is a declarative framework for programming and optimizing LLM applications. I define signatures, compose modules, provide representative examples, and specify evaluation metrics instead of manually maintaining prompt strings. DSPy optimizers systematically search for better instructions and demonstrations. I would use it for complex RAG pipelines, classification, extraction, and multi-stage applications where measurable optimization justifies the effort. I would run optimization offline, validate on an independent dataset, version the resulting program, and deploy it through normal CI/CD.

The key principle is that DSPy treats prompts and demonstrations as optimizable parameters of an LLM program rather than manually maintained strings.
