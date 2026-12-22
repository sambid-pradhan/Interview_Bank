# Agentic Systems Questions

- [Explain the ReAct pattern](#explain-the-react-pattern)
- [How do you implement tool use or function calling?](#how-do-you-implement-tool-use-or-function-calling)
- [How would you design a multi-agent system?](#how-would-you-design-a-multi-agent-system)
- [Explain the Model Context Protocol (MCP)](#explain-the-model-context-protocol-mcp)
- [How do you handle long-running agent tasks?](#how-do-you-handle-long-running-agent-tasks)
- [What is flow engineering?](#what-is-flow-engineering)

## Explain the ReAct pattern

### Short Answer

ReAct—short for Reasoning and Acting—is an agentic pattern in which an LLM alternates between deciding what to do, calling an external tool, observing the result, and deciding the next step. Unlike a single-pass LLM response, the agent can use intermediate information to adapt its execution path. The loop ends when the task is complete or a safety and resource limit is reached.

### How Does ReAct Work?

The loop has four stages:

1. **Reasoning:** Determine what information or action is needed next.
2. **Action:** Call an approved tool such as an API, database, search engine, or calculator.
3. **Observation:** Receive and interpret the tool result.
4. **Repeat or finish:** Use the observation to select another action or produce the final answer.

```mermaid
flowchart TD
    A[User query] --> B[LLM decides next step]
    B --> C{Tool needed?}
    C -->|Yes| D[Execute validated tool call]
    D --> E[Return observation]
    E --> B
    C -->|No| F[Generate final answer]
```

### Example

For the question “What is the weather in Bangalore, and should I carry an umbrella?”:

| Step | Agent behavior |
| --- | --- |
| Reasoning | Current weather information is required |
| Action | Call `get_weather("Bangalore")` |
| Observation | Temperature is 24°C and rain probability is 85% |
| Final response | Rain is likely, so carrying an umbrella is advisable |

The values are illustrative. A more complex task might call several tools, such as search, database lookup, and calculation, with each result influencing the next action.

### Simplified Implementation

```python
messages = [{"role": "user", "content": query}]

for _ in range(max_iterations):
    response = llm.invoke(messages, tools=tools)
    messages.append(response)

    # No tool call means the model has produced the final response.
    if not response.tool_calls:
        return response.content

    for tool_call in response.tool_calls:
        validate_tool_call(tool_call)
        result = execute_approved_tool(tool_call)
        messages.append(create_tool_message(tool_call, result))

return "Unable to complete the task within the execution limit."
```

The tool results become observations in the conversation state. The LLM uses them to choose the next action. This is framework-agnostic pseudocode; production code must validate tool names and arguments before execution.

### ReAct Compared with Other Patterns

| Aspect | Chain-of-Thought | ReAct | Plan-and-Execute |
| --- | --- | --- | --- |
| Main approach | Step-by-step reasoning | Reason, act, observe repeatedly | Create a plan, then execute it |
| External tools | Not inherent | Yes | Yes, when configured |
| Planning style | Reasoning-driven | Incremental and adaptive | Upfront, with optional replanning |
| Best fit | Logical problems | Dynamic and uncertain tasks | Complex tasks with known stages |

ReAct is useful when the agent cannot know the complete execution path in advance. Plan-and-Execute can be more efficient when the task has predictable dependencies, while a deterministic workflow is preferable when the steps are fully known.

### Advantages

- Adapts to intermediate tool results.
- Grounds responses in external information.
- Handles dynamic tasks where the next step depends on the previous observation.
- Can recover from some transient tool failures through controlled retries.

### Limitations

- Multiple LLM calls increase latency and cost.
- Poor prompts or tool results can cause repetitive loops.
- Intermediate errors can propagate into later decisions.
- The agent may call an inappropriate tool or produce invalid arguments.
- Long histories can exceed the model context window.

### Production Considerations

- Set maximum iterations, execution time, token, and monetary budgets.
- Validate tool names, arguments, permissions, and output schemas.
- Add timeouts, bounded retries, backoff, and idempotency for side effects.
- Detect repeated actions and stop unproductive loops.
- Require human approval for destructive or high-impact operations.
- Keep tool results concise and summarize older context when necessary.
- Trace every model call, tool call, argument, result, latency, error, and termination reason.
- Treat tool output and retrieved documents as untrusted data to reduce prompt-injection risk.

### Interview Perspective

> ReAct is an agentic pattern that combines reasoning and acting in an iterative feedback loop. The LLM decides what information or action is needed, calls a validated external tool, observes the result, and uses that observation to choose the next action or produce a final answer. It is useful for dynamic tasks where the execution path is not known in advance. In production, I would enforce tool authorization, input validation, iteration and budget limits, timeouts, idempotency, human approval for sensitive operations, and detailed observability.

Likely follow-ups include how ReAct differs from Plan-and-Execute, how to prevent infinite loops, how to validate tool calls, and when a deterministic workflow is better than an agent.

## How would you design a multi-agent system?

### Short Answer

A multi-agent system uses multiple specialized agents to collaborate on a shared objective. Each agent can have its own prompt, tools, permissions, model, memory, and input/output contract. I would select the orchestration pattern based on task dependencies, use structured shared state, keep execution bounded, and introduce multiple agents only when specialization, parallelism, context isolation, independent validation, or permission boundaries provide a measurable benefit over one agent with tools.

### Common Architecture Patterns

| Pattern | Control model | Best suited for |
| --- | --- | --- |
| Supervisor | A central agent routes work | Dynamic delegation and review |
| Sequential | Agents run in a fixed order | Predictable pipelines |
| Parallel | Independent agents run concurrently and an aggregator combines results | Research and comparison |
| Decentralized handoff | Agents transfer control to one another | Support routing and distributed responsibilities |

```mermaid
flowchart TD
    A[User request] --> B[Supervisor]
    B --> C[Financial agent]
    B --> D[Research agent]
    C --> E[Analysis agent]
    D --> E
    E --> F[Reviewer agent]
    F --> G{Valid?}
    G -->|No| E
    G -->|Yes| H[Final response]
```

For enterprise systems, I would generally start with a supervisor architecture and use deterministic workflow steps wherever the process is known. The supervisor should not be able to route to arbitrary agents or bypass mandatory validation.

### Core Components

| Component | Responsibility |
| --- | --- |
| Supervisor | Selects the next agent or termination state |
| Specialized agents | Perform domain-specific work |
| Orchestrator | Manages dependencies, retries, checkpoints, and stopping conditions |
| Shared state | Stores task progress and intermediate results |
| Tool layer | Provides controlled external-system access |
| Memory layer | Stores persistent knowledge when required |
| LLM gateway | Handles model routing, rate limits, fallbacks, and budgets |
| Observability | Traces agent calls, tools, errors, latency, and cost |

### Example: Financial Research Assistant

For “Compare two companies using financial performance, recent news, and business outlook,” I could use:

| Agent | Responsibility | Tools |
| --- | --- | --- |
| Financial agent | Retrieve statements and metrics | Financial APIs |
| Research agent | Retrieve recent news | Search tools |
| Analysis agent | Calculate trends and compare companies | Python or calculator |
| Reviewer agent | Verify claims, calculations, and citations | Validation tools |

The supervisor decomposes the request, the financial and research agents run in parallel, the analysis agent combines their findings, and the reviewer validates the report. If validation fails, the analysis agent revises it within a fixed iteration limit.

### Agent Communication and Shared State

Agents can communicate through shared state, direct handoffs, or asynchronous messages. For an orchestrated workflow, structured shared state is usually easier to inspect than passing the entire conversation to every agent:

```python
from typing import TypedDict

class AgentState(TypedDict, total=False):
    user_query: str
    financial_data: dict
    research_data: list[dict]
    analysis: str
    validation_status: str
    feedback: str
    iteration_count: int
    next_agent: str
```

The analysis agent needs financial and research findings, but does not need every search-tool trace. Selective context reduces token cost and limits exposure of sensitive data. State updates should use isolated fields, reducers, or version checks to prevent concurrent agents from silently overwriting one another.

### Simplified Supervisor Loop

```python
agents = {
    "financial": financial_agent,
    "research": research_agent,
    "analysis": analysis_agent,
    "reviewer": reviewer_agent,
}

state = {"user_query": query, "iteration_count": 0}

for _ in range(max_iterations):
    decision = supervisor.invoke(state)
    next_agent = validate_route(decision["next_agent"], agents)

    if next_agent == "FINISH":
        if state.get("validation_status") != "approved":
            return "The task requires additional validation."
        return state["analysis"]

    result = agents[next_agent].invoke(state)
    state = merge_validated_state(state, result)
    state["iteration_count"] += 1

return "Maximum orchestration iterations reached."
```

Orchestration selects which agent runs next; agent execution decides which tools to call locally. A research agent may use a ReAct loop internally while the supervisor manages the global workflow.

### Production Considerations

- Set maximum iterations, deadlines, token budgets, and monetary budgets to prevent infinite loops.
- Use structured output contracts and intermediate validation to limit error propagation.
- Ground claims in tool results and retain source evidence.
- Run independent tasks in parallel to reduce latency.
- Use task-specific models and selective context sharing to control cost.
- Persist checkpoints so workflows can resume after worker failure.
- Use state versioning or reducers for concurrent updates.
- Add idempotency keys and controlled retries for external side effects.
- Give each agent only the tools and tenant permissions it needs.
- Require human approval for destructive or high-impact actions.
- Trace supervisor decisions, agent handoffs, tool calls, model latency, tokens, and failures.

### Evaluation

Evaluate a multi-agent system at three levels:

| Level | Metrics |
| --- | --- |
| Individual agent | Task accuracy, tool-selection accuracy, argument correctness |
| Orchestration | Routing accuracy, handoff success, unnecessary agent calls, recovery rate |
| End-to-end | Task completion, answer quality, latency, cost per successful task |

An individual agent can perform well while the complete system fails because the supervisor selected the wrong agent, omitted required context, or terminated before validation.

### When Should You Avoid Multi-Agent Systems?

Use a single agent with multiple tools when the task is simple, the context is shared, and additional specialization does not improve measured outcomes. Multi-agent systems add coordination overhead, distributed debugging, latency, and cost. They are justified when the task is complex and decomposable, agents need different permissions or context, independent work can run in parallel, or a separate reviewer materially improves reliability.

### Interview Perspective

> I would first decompose the business objective into specialized responsibilities and select a supervisor, sequential, parallel, or handoff pattern based on dependencies. For an enterprise system, I prefer a supervisor with structured shared state, explicit agent contracts, controlled tools, deterministic workflow steps, checkpoints, and bounded termination. Independent agents can run in parallel, an analysis agent can combine their outputs, and a reviewer can validate the result. I would evaluate individual agents, orchestration, and end-to-end outcomes separately. I would introduce multiple agents only when they provide a measurable benefit over a single-agent design.

Likely follow-ups include how agents share state, how to prevent infinite loops, how to handle concurrent updates, how to evaluate routing, and when multi-agent orchestration is unnecessary.

## How do you implement tool use or function calling?

### Short Answer

Function calling lets an LLM request a predefined application function using structured arguments. The model selects a tool and generates arguments; the application validates the schema and authorization, executes the trusted function, and returns the result to the model. The loop can repeat until the model has enough information to answer or reaches a bounded stopping condition. The LLM does not execute arbitrary code itself.

### Execution Flow

```mermaid
sequenceDiagram
    participant U as User
    participant L as LLM
    participant A as Application
    participant T as Tool
    U->>L: Query and tool schemas
    L-->>A: Tool name and arguments
    A->>A: Validate and authorize
    A->>T: Execute approved function
    T-->>A: Result or structured error
    A->>L: Tool result
    L-->>U: Final answer or next tool call
```

### Tool Schema and Registry

```python
tools = [{
    "type": "function",
    "function": {
        "name": "get_order_status",
        "description": "Retrieve a customer order status",
        "parameters": {
            "type": "object",
            "properties": {"order_id": {"type": "string"}},
            "required": ["order_id"],
        },
    },
}]

tool_registry = {"get_order_status": get_order_status}
```

The model receives the schema, not the Python implementation. Resolve names through an allowlisted registry; never execute an arbitrary model-generated function name or code string.

### Agentic Tool Loop

```python
messages = [{"role": "user", "content": query}]

for _ in range(max_iterations):
    response = llm.invoke(messages, tools=tools)
    messages.append(response)

    if not response.tool_calls:
        return response.content

    for call in response.tool_calls:
        validate_schema(call["args"])
        authorize(user, call["name"], call["args"])
        result = tool_registry[call["name"]](**call["args"])
        messages.append(create_tool_message(call, result))

return "Unable to complete the task within the execution limit."
```

### Production Considerations

Use JSON Schema or Pydantic validation, user and tenant authorization, timeouts, safe retries, idempotency for side effects, structured errors, human approval for sensitive actions, and redacted traces. Execute independent calls in parallel when safe, cap tool-result size, and summarize large outputs before returning them to the model. Track tool selection accuracy, argument errors, latency, failures, and cost.

### Function Calling, ReAct, and MCP

Function calling is the mechanism by which a model requests an application action. ReAct is a repeated reasoning-action-observation pattern. MCP is a standard way to discover and access external tools and resources. An agent can use all three together.

### Interview Perspective

> I define tools with strict schemas, expose those schemas to the LLM, validate the selected tool and arguments, verify permissions, execute through a trusted registry, and return the structured result to the model. The loop continues until the objective is complete or a limit is reached. In production, I enforce authorization, timeouts, idempotency, human approval, structured errors, and observability.

## What is flow engineering?

### Short Answer

Flow engineering is the design and optimization of the complete execution workflow around an LLM, rather than optimizing only one prompt. A flow decomposes a complex task into steps such as routing, tool execution, validation, retries, state updates, feedback, and human approval. The core idea is to combine flexible LLM reasoning with deterministic programmatic control so the system is more reliable, testable, and maintainable.

### Prompt Engineering Versus Flow Engineering

| Aspect | Prompt engineering | Flow engineering |
| --- | --- | --- |
| Focus | One model instruction | End-to-end execution workflow |
| LLM calls | Often one | Often multiple and specialized |
| Error handling | Mostly implicit | Explicit validation and recovery |
| Control | Prompt-driven | Programmatic plus model-driven |
| Optimization | Response quality | Accuracy, routing, latency, cost, and reliability |
| Best fit | Well-defined tasks | Complex multi-step tasks |

Prompt engineering asks, “How should I phrase the request?” Flow engineering asks, “What should the entire system do before, during, and after the model call?”

### Example: AI Coding Assistant

Without flow engineering, an application asks the LLM to write code and trusts the response. With flow engineering, it generates the code, runs deterministic tests in a sandbox, passes failures back for correction, and stops when tests pass or a bounded retry limit is reached.

```mermaid
flowchart TD
    A[Requirements] --> B[Generate code]
    B --> C[Run isolated tests]
    C --> D{Tests pass?}
    D -->|Yes| E[Return verified code]
    D -->|No| F[Collect structured failures]
    F --> G[Refine code]
    G --> C
    C --> H{Iteration limit reached?}
    H -->|Yes| I[Return failure or escalate]
```

```python
code = generate_code(requirements)

for _ in range(max_iterations):
    test_result = run_tests_in_sandbox(code)

    if test_result["passed"]:
        return code

    code = refine_code(
        code=code,
        feedback=test_result["errors"],
    )

return "Unable to generate a verified solution."
```

The model generates and refines; the test runner provides deterministic evidence. Generated code must run in an isolated sandbox with resource limits, timeouts, and restricted network and filesystem access.

### Common Flow-Engineering Patterns

| Pattern | Description | Example |
| --- | --- | --- |
| Prompt chaining | One model output becomes the next input | Extract fields, then summarize |
| Routing | Select a path based on query or state | Route to SQL, RAG, or support |
| Parallelization | Run independent steps concurrently | Analyze several documents |
| Orchestrator-workers | Delegate subtasks dynamically | Research agents with a coordinator |
| Evaluator-optimizer | Evaluate and refine output | Generate code, test, and fix |
| ReAct | Reason, act, observe, and repeat | Tool-calling agent |
| Human-in-the-loop | Pause for human validation | Approve a financial transfer |

### Flow Engineering Versus Autonomous Agents

Flow engineering does not require an autonomous agent. A known business process can be implemented as a mostly deterministic workflow, while an agent can make bounded decisions inside one step.

| Aspect | Engineered workflow | Autonomous agent |
| --- | --- | --- |
| Execution path | Mostly predefined | Dynamically selected |
| Decision maker | Application logic | LLM within constraints |
| Predictability | Higher | Lower |
| Flexibility | Lower | Higher |
| Debugging | Easier | More complex |
| Typical use | Known business process | Uncertain, exploratory task |

The strongest production designs often combine both: deterministic routing, permissions, validation, and termination around agentic planning or tool selection.

### Production Considerations

- Persist intermediate state and execution progress so failures can resume safely.
- Validate outputs against schemas, business rules, source evidence, or test cases.
- Add retries, fallbacks, checkpoints, and compensation for partial failures.
- Use smaller or specialized models for simple steps and parallelize independent work.
- Set iteration, time, token, and monetary limits to prevent runaway loops.
- Trace every workflow step, model call, tool call, decision, error, and latency value.
- Evaluate both intermediate outputs and end-to-end task success.
- Require approval for sensitive side effects and isolate untrusted generated code.

### Interview Perspective

> Flow engineering is the practice of designing and optimizing an end-to-end LLM workflow instead of relying on a single prompt. I decompose complex work into steps such as prompt chaining, routing, tool calling, parallel execution, validation, retries, and iterative refinement. I combine LLM reasoning with deterministic programmatic controls, persist state, enforce budgets and termination conditions, and trace each step. In production, I optimize the complete flow for task accuracy, latency, cost, reliability, and maintainability.

In simple terms: prompt engineering improves what we ask the model; flow engineering improves how the entire system solves the problem.

## How do you handle long-running agent tasks?

### Short Answer

Long-running agent tasks can take minutes, hours, or days because they process many documents, run browser automation, coordinate multiple agents, or wait for human approval. I would decouple the HTTP request from execution: accept the request, create a durable task, return a task ID with `202 Accepted`, and run the workflow asynchronously through a queue and durable orchestrator. The system must persist checkpoints, retry safely, survive worker crashes, report progress, support cancellation, and resume after human approval.

### Why Is a Synchronous API Insufficient?

Keeping an HTTP connection open is unsafe because connections and workers can time out or restart. LLM calls and external APIs can fail, users can close the browser, and in-memory progress can disappear. The execution lifecycle must therefore be independent of the request lifecycle.

### High-Level Architecture

| Component | Responsibility |
| --- | --- |
| API service | Accepts the request and immediately returns a task ID |
| Durable orchestrator | Manages steps, dependencies, timers, retries, and recovery |
| Task queue | Distributes activities to available workers |
| Agent workers | Execute model calls, tools, and business logic |
| State store | Saves status, checkpoints, plans, and intermediate results |
| Object storage | Stores large documents, screenshots, and artifacts |
| Event service | Reports progress and completion to clients |
| Observability | Tracks status, errors, latency, tokens, and cost |

```mermaid
flowchart TD
    A[POST /tasks] --> B[API service]
    B --> C[(Task state store)]
    B --> D[Queue / durable orchestrator]
    B --> E[202 Accepted with task ID]
    D --> F[Agent workers]
    F --> C
    F --> G[(Object storage)]
    F --> H[LLM and external tools]
    I[GET /tasks/id or event subscription] --> C
    C --> I
```

### Asynchronous Task Lifecycle

```mermaid
stateDiagram-v2
    [*] --> Queued
    Queued --> Running
    Running --> WaitingForApproval
    WaitingForApproval --> Running: approval event
    Running --> RetryableFailure
    RetryableFailure --> Running: backoff retry
    Running --> Completed
    Running --> Cancelled
    Running --> Failed
```

Example API behavior:

```http
POST /tasks
```

```json
{
  "task_id": "task_123",
  "status": "QUEUED",
  "status_url": "/tasks/task_123"
}
```

The client can poll the status endpoint or subscribe through Server-Sent Events, WebSockets, or a webhook. Closing the browser does not cancel the task unless cancellation is explicitly requested.

### Checkpointing and Recovery

Persist progress after meaningful steps. If a worker completes documents 1–3 and crashes while processing document 4, recovery should reuse the saved results rather than restart the entire task:

```json
{
  "task_id": "task_123",
  "status": "RUNNING",
  "completed_documents": [1, 2, 3],
  "current_document": 4,
  "iteration": 8,
  "result_reference": "s3://agent-tasks/task_123/results.json"
}
```

For agent loops, also persist the current plan, relevant conversation state, completed tool calls, tool results, pending actions, iteration count, token budget, and approval status. Store large results in object storage and keep references in task state.

### Heartbeats, Retries, and Idempotency

- **Heartbeat:** A periodic worker signal. Missing heartbeats indicate a stuck or failed activity.
- **Checkpoint:** Preserves completed progress so recovery can resume safely.
- **Retry:** Re-executes a transiently failed activity with bounded exponential backoff.
- **Idempotency key:** Prevents a retry from duplicating an external side effect.

These concepts are different. A heartbeat detects failure; a checkpoint preserves progress; idempotency protects external systems. If an agent successfully creates a support ticket but crashes before recording the response, a retry can create a duplicate unless the operation uses an idempotency key or the system verifies the original outcome first.

Durable orchestration provides execution history, timers, retry policies, and durable waiting, but it does not automatically resume every Python instruction. Define activity boundaries, checkpoints, and idempotent operations explicitly.

### Human-in-the-Loop

An agent should not occupy a worker or active LLM connection while waiting for approval:

1. Save the current execution state.
2. Mark the task as `WAITING_FOR_APPROVAL`.
3. Release the worker.
4. Receive an approval or rejection event.
5. Resume from the saved state or terminate the task.

This allows a workflow to pause for hours or days without consuming active compute.

### Context-Window Management

Long tasks accumulate tool results and conversation history. Sending everything on every iteration increases cost and can exceed the context window. Keep execution history in durable storage, but construct each model request from relevant structured state using summarization, compression, sliding windows, retrieval of prior artifacts, and external references for large outputs.

### Scaling Workers

Separate worker pools according to resource requirements:

| Worker type | Scaling signal |
| --- | --- |
| LLM worker | Token throughput, provider rate limits, concurrency |
| Browser worker | CPU, memory, and browser-session availability |
| Document worker | CPU/GPU usage and processing backlog |
| Integration worker | External API limits and I/O concurrency |

Scale from queue backlog, scheduling delay, available execution slots, resource utilization, and completion throughput. Apply per-tenant concurrency limits and backpressure so one large task cannot exhaust shared capacity.

### Production Controls

| Challenge | Control |
| --- | --- |
| HTTP timeout | Asynchronous API and task ID |
| Worker crash | Heartbeats and durable orchestration |
| Lost progress | Persistent checkpoints |
| Duplicate side effects | Idempotency and outcome verification |
| Context overflow | Summarization and selective retrieval |
| Infinite loops | Iteration, execution-time, token, and cost limits |
| Human approval | Durable pause and resume |
| User cancellation | Cooperative cancellation and cleanup |
| High resource usage | Worker pools and independent autoscaling |
| Debugging | Distributed traces and execution history |

Common technology choices include FastAPI for the API, Temporal or cloud durable-workflow services for orchestration, Celery or RabbitMQ for simpler background jobs, PostgreSQL for state, Redis for ephemeral state, S3 or Azure Blob Storage for artifacts, and OpenTelemetry, Langfuse, or LangSmith for tracing.

## Explain the Model Context Protocol (MCP)

### Short Answer

Model Context Protocol (MCP) is an open standard that lets AI applications discover and interact with external tools, resources, and reusable prompts through a common client-server interface. It reduces the need to build a custom connector for every AI application and external system. MCP standardizes communication and discovery; it does not automatically provide authorization, orchestration, or safety.

### Why Is MCP Needed?

Without MCP, each AI application builds a separate integration for every database, filesystem, API, or SaaS product. MCP creates a reusable integration boundary: an MCP server exposes capabilities once, and compatible hosts can connect through MCP clients. It is a protocol, not a centralized gateway.

### MCP Architecture

```mermaid
flowchart LR
    A[MCP host\nAI application] --> B[MCP client]
    B <--> C[MCP server]
    C --> D[External API]
    C --> E[Database]
    C --> F[Files or resources]
    A --> G[LLM and user session]
```

| Component | Responsibility |
| --- | --- |
| Host | Manages the user session, LLM, permissions, and MCP clients |
| Client | Discovers capabilities, sends requests, and returns results |
| Server | Exposes tools, resources, and prompts and implements the integration |

The LLM selects a capability, the MCP client communicates the request, and the MCP server performs the operation against the external system.

### Server Capabilities

| Capability | Typical control | Discovery | Retrieval or execution |
| --- | --- | --- | --- |
| Tools | Model-controlled operations | `tools/list` | `tools/call` |
| Resources | Application-controlled context | `resources/list` | `resources/read` |
| Prompts | User-controlled templates | `prompts/list` | `prompts/get` |

Tools can create issues or query databases. Resources can provide files, schemas, or documentation. Prompts can provide reusable templates for code review or summarization.

### End-to-End Execution Flow

For “Show me the open pull requests in my repository”:

1. The host connects to a GitHub MCP server through its client.
2. The client discovers authorized tools.
3. The host gives the relevant schemas to the LLM.
4. The LLM selects `list_pull_requests` and produces arguments.
5. The client sends a `tools/call` request.
6. The server validates and executes the GitHub API operation.
7. The result returns to the host.
8. The LLM generates the final response.

### Communication and Transports

MCP uses JSON-RPC messages for requests, responses, and notifications. The protocol is independent of the transport:

| Transport | How it works | Typical use |
| --- | --- | --- |
| `stdio` | A local server process communicates through standard input and output | Local development and filesystem servers |
| Streamable HTTP | A remote server communicates over HTTP with optional streaming | Hosted and enterprise integrations |

### Simplified Implementation

```python
# Server-side outline
from mcp.server import MCPServer

mcp = MCPServer("GitHub")

@mcp.tool()
def list_pull_requests(repository: str) -> list[dict]:
    """Return open pull requests for an authorized repository."""
    return github_api.list_open_pull_requests(repository)

mcp.run(transport="stdio")
```

```python
# Client-side outline
async with MCPClient(server_parameters) as client:
    discovered = await client.list_tools()
    model_tools = convert_to_model_schemas(discovered.tools)
    response = llm.invoke(messages, tools=model_tools)

    for call in response.tool_calls:
        validate_and_authorize(call)
        result = await client.call_tool(call["name"], call["args"])
        messages.append(create_tool_message(call, result))
```

MCP changes how tools are discovered and accessed; it does not replace the agent’s reasoning or orchestration logic.

### MCP Compared with Function Calling and REST

| Aspect | Function calling | MCP | REST API |
| --- | --- | --- | --- |
| Purpose | Model requests an application action | Standardized AI capability integration | General application integration |
| Communication | Model and application runtime | MCP client and server | HTTP client and server |
| Discovery | Schemas supplied by the application | Protocol-based discovery | Documentation or OpenAPI |
| Execution | Application executes the function | MCP server executes the capability | API service executes the request |
| LLM required | For model-driven use | No; it can be called directly | No |

These technologies are complementary. An agent can use function calling to select an MCP-discovered tool, while an MCP server may call a REST API behind the scenes.

### Production Considerations

- Authenticate hosts and servers using appropriate credentials or OAuth.
- Enforce user, tenant, resource, and tool-level authorization on the server side.
- Treat tool outputs and resources as untrusted content to reduce prompt-injection risk.
- Require human approval for destructive or high-impact operations.
- Validate tool arguments and result schemas before passing data to the LLM.
- Use timeouts, controlled retries, structured errors, and idempotency for side effects.
- Cache only tool definitions authorized for the current user.
- Trace discovery, calls, latency, failures, result sizes, and cost with sensitive values redacted.
- Apply rate limits, backpressure, and independent scaling to MCP servers.

MCP is not an LLM, an agent framework, a workflow engine, a replacement for REST, or a memory system. It standardizes integration, but application code still owns authorization, reliability, data handling, and orchestration.

### Interview Perspective

> Model Context Protocol is an open standard for connecting AI applications to external tools, resources, and prompts through a reusable client-server interface. The host manages the LLM and user session, an MCP client communicates with servers, and MCP servers expose capabilities such as database queries or API operations. The host discovers authorized schemas, provides relevant tools to the model, executes selected calls through the client, and returns results to the model. MCP commonly uses JSON-RPC with local `stdio` or remote Streamable HTTP transport. In production, I would add authentication, authorization, validation, prompt-injection defenses, timeouts, idempotency, observability, and human approval for sensitive actions.

In simple terms: function calling tells an application what action to perform; MCP standardizes how the application discovers and accesses external capabilities.

### References

- [MCP Architecture Overview](https://modelcontextprotocol.io/docs/learn/architecture)
- [MCP Specification](https://modelcontextprotocol.io/specification)
- [Official MCP Python SDK](https://py.sdk.modelcontextprotocol.io/)

### Interview Perspective

> I handle long-running agent tasks by decoupling the API request lifecycle from agent execution. The API accepts the request, creates a durable task, and immediately returns a task ID. A queue and durable orchestrator execute the workflow in the background, while workers persist checkpoints and heartbeats. I use bounded retries and idempotency for external side effects, durable pause and resume for human approval, context summarization for long histories, and polling or event streams for progress. I separate worker pools by resource type and monitor queue depth, latency, failures, token usage, and cost. The fundamental principle is that execution must survive failure of the infrastructure running it.
