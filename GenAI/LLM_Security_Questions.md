# LLM Security Questions

- [Describe strategies for LLM application security](#describe-strategies-for-llm-application-security)

## Describe strategies for LLM application security

### Short Answer

I use defense in depth across inputs, sensitive data, retrieval, model interactions, tool execution, outputs, and infrastructure. The LLM is an untrusted decision-maker, not a security boundary. Authentication, authorization, tenant isolation, policy enforcement, sandboxing, output validation, secrets management, audit logging, and adversarial evaluation must be enforced by trusted application components around the model.

### Security Architecture

```mermaid
flowchart TD
    A[User or client] --> B[API gateway]
    B --> C[Authentication, authorization, and rate limits]
    C --> D[Input validation and PII protection]
    D --> E[LLM or agent orchestrator]
    E --> F[Permission-aware retrieval]
    E --> G[Tool policy enforcement]
    G --> H[Allow, review, or deny]
    F --> I[Authorized context only]
    H --> J[Approved tool execution]
    I --> K[LLM generation]
    J --> K
    K --> L[Output validation and DLP]
    L --> M[Response]
    N[Audit, monitoring, encryption, and secrets] --> B
    N --> E
    N --> L
```

### Major Threats

| Threat | Description |
| --- | --- |
| Prompt injection | Untrusted text manipulates the model into ignoring intended instructions |
| Jailbreaking | Attempts to bypass safety controls |
| Sensitive-data leakage | PII, PHI, credentials, or confidential data is exposed |
| Excessive agency | An agent receives unnecessary permissions or autonomy |
| Insecure output handling | Unvalidated model output is executed or rendered unsafely |
| Data poisoning | Malicious content enters training or retrieval data |
| Cross-tenant leakage | One user accesses another tenant’s documents or memory |
| Unbounded consumption | Abuse exhausts tokens, compute, or spending quotas |
| Supply-chain attack | A model, dependency, tool, or MCP server is compromised |

### Prompt Injection Protection

Direct injection comes from the user; indirect injection is embedded in a PDF, webpage, email, or retrieved document. No prompt or input filter guarantees complete prevention, so the architecture must limit the impact of a compromised model.

- Separate trusted system instructions from untrusted content.
- Treat retrieved documents and tool output as data, not instructions.
- Use injection classifiers and adversarial tests as detection signals.
- Enforce authorization outside the LLM.
- Allowlist tools and restrict network and filesystem access.
- Require approval for high-impact actions.

### Data Privacy and Sensitive Information

Add a data-protection layer before sending content to a model:

```text
Original: Patient John Doe, member ID 123456789
Sanitized: Patient [PERSON_1], member ID [MEMBER_ID_1]
```

Use PII/PHI detection and masking, encryption in transit and at rest, a secrets manager, retention and deletion policies, provider data-processing review, private networking where required, and DLP controls. Redact credentials, personal data, and confidential content from logs and traces.

### Secure RAG and Tenant Isolation

Authorization must occur before documents reach the model. Never retrieve all tenants’ documents and ask the LLM to decide which ones the user may see.

- Derive tenant identity from authenticated credentials, not a client-supplied field.
- Use tenant namespaces or mandatory metadata filters.
- Enforce document-level ACLs during retrieval and reranking.
- Isolate conversation memory, caches, object storage, and logs.
- Validate ingestion provenance and document permissions.
- Test cross-tenant leakage continuously.

### Secure Tool Execution

Put a policy engine between the agent and every tool:

```mermaid
flowchart LR
    A[Agent proposes tool call] --> B[Policy engine]
    B --> C[RBAC and scope check]
    C --> D[Argument and risk validation]
    D --> E{Decision}
    E -->|Allow| F[Execute with scoped credentials]
    E -->|Review| G[Human approval]
    E -->|Deny| H[Block and audit]
    G --> F
```

Use least privilege, tool allowlists, short-lived scoped credentials, sandboxed code and browser execution, approved network destinations, iteration and spending limits, and human approval for destructive or irreversible actions. Validate both the tool call schema and whether the authorized user is permitted to perform the action.

### Output Validation

Treat all model output as untrusted data:

| Output | Required control |
| --- | --- |
| SQL | Parameterization, query validation, read-only credentials where possible |
| Python or shell code | Isolated sandbox, resource limits, timeout, restricted network |
| HTML | Sanitization and output encoding to prevent XSS |
| JSON | Schema and business-rule validation |
| API request | Argument validation, authorization, and idempotency |
| Natural language | Sensitive-data, safety, citation, and policy checks |

Schema validation proves that the structure is valid; authorization proves that the action is permitted. Both are required.

### Security Evaluation and Red Teaming

Maintain adversarial tests in CI/CD and run periodic red-team exercises. Test system-instruction overrides, malicious documents, credential requests, cross-tenant retrieval, unauthorized tools, excessive loops, prompt injection, and sensitive data in outputs.

Useful metrics include attack success rate, sensitive-data leakage rate, unauthorized-tool execution rate, guardrail detection rate, false-positive rate, and cross-tenant violation rate. Security tests should fail closed and block releases when critical violations occur.

### Tools and Controls

Representative tools include Microsoft Presidio for PII detection, NVIDIA NeMo Guardrails or LLM Guard for input/output controls, Promptfoo or Garak for adversarial evaluation, Open Policy Agent for authorization, Vault or Key Vault for secrets, and OpenTelemetry plus Langfuse or LangSmith for tracing. Tools supplement architecture; they do not replace least privilege or authorization.

### Production Checklist

- Authenticate users and services and enforce authorization server-side.
- Apply rate limits, quotas, and abuse controls.
- Treat prompts, documents, tool results, and model outputs as untrusted.
- Keep secrets and credentials outside prompts and logs.
- Apply tenant and document permissions before retrieval.
- Use scoped credentials and sandboxed execution.
- Validate every output before downstream use.
- Require human approval for high-risk actions.
- Encrypt data, redact traces, and maintain audit logs.
- Run security regression tests and monitor production violations.

### Interview Perspective

> I implement LLM security through defense in depth. At the input layer I authenticate users, enforce authorization and rate limits, detect prompt injection, and protect sensitive data. In RAG, I apply tenant and document permissions before context reaches the model. For agents, I use least privilege, allowlisted tools, scoped credentials, sandboxing, policy enforcement, and human approval for high-risk actions. I treat model output as untrusted and validate schemas, business rules, code, SQL, and API requests before execution. Finally, I run adversarial evaluations, monitor security events, redact logs, and never rely on the LLM itself to enforce security boundaries.
