# Microsoft Agent Framework — Mini Syllabus

**AST-style hierarchical knowledge tree | Implementation-focused | Beginner → Applied**

- **Category:** AI Agents
- **Sections:** 7
- **Lessons:** 35
- **Sublessons:** 210
- **Structure:** Framework / Library → Section → Lesson → Numbered sublesson
- **Scope:** Compact, practical Python-first tool curriculum; not a replacement for the underlying theoretical subject.
- **Official documentation:** https://learn.microsoft.com/en-us/agent-framework/

## Lesson generation rules

- Generate one lesson group per `Lesson <section.lesson ID> —` node and teach all six numbered sublessons in order.
- Do not skip, merge, split or renumber lessons or sublessons.
- Level 1 Beginner friendly only. Build the idea, teach jargon on the go, avoid textbook filler and childish analogies.
- Prioritize runnable examples, expected outputs, common errors, and practical implementation; explain the minimum prerequisite concepts in context.
- Verify commands, imports, API signatures, features, version and backend compatibility against the official documentation before giving implementation details.
- Use technically accurate, static SVG illustrations of actual mechanisms; avoid overlap, decorative diagrams, and unnecessary card splitting.
- Use the Python SDK as the main implementation path and identify version-specific or preview features. Show actual message, tool, session or workflow event payloads; mock remote tools and require authorization for consequential actions.

## Section allocation

| Section | Lessons |
|---|---:|
| 01. Getting started | 5 |
| 02. Tools and structured outputs | 5 |
| 03. Sessions and context | 5 |
| 04. Workflow fundamentals | 5 |
| 05. Multi-agent orchestration | 5 |
| 06. Middleware and testing | 5 |
| 07. Production projects | 5 |
| **Total** | **35** |

## Complete syllabus tree

```text
Microsoft Agent Framework
│
├── 01. Getting started
│   │
│   ├── Lesson 1.1 — Environment setup
│   │   ├── 1.1.1 — Python project
│   │   ├── 1.1.2 — supported package release
│   │   ├── 1.1.3 — dependency installation
│   │   ├── 1.1.4 — provider credentials
│   │   ├── 1.1.5 — import test
│   │   └── 1.1.6 — version check
│   │
│   ├── Lesson 1.2 — Framework building blocks
│   │   ├── 1.2.1 — Agent abstraction
│   │   ├── 1.2.2 — model client
│   │   ├── 1.2.3 — instructions
│   │   ├── 1.2.4 — tools
│   │   ├── 1.2.5 — session state
│   │   └── 1.2.6 — workflow distinction
│   │
│   ├── Lesson 1.3 — Model clients
│   │   ├── 1.3.1 — Provider selection
│   │   ├── 1.3.2 — endpoint configuration
│   │   ├── 1.3.3 — model identifier
│   │   ├── 1.3.4 — authentication
│   │   ├── 1.3.5 — request options
│   │   └── 1.3.6 — sample completion
│   │
│   ├── Lesson 1.4 — First agent
│   │   ├── 1.4.1 — Construct agent
│   │   ├── 1.4.2 — assign instructions
│   │   ├── 1.4.3 — attach model client
│   │   ├── 1.4.4 — run request
│   │   ├── 1.4.5 — inspect output
│   │   └── 1.4.6 — handle empty response
│   │
│   └── Lesson 1.5 — Streaming responses
│       ├── 1.5.1 — Streaming run interface
│       ├── 1.5.2 — update events
│       ├── 1.5.3 — text deltas
│       ├── 1.5.4 — final aggregation
│       ├── 1.5.5 — error boundaries
│       └── 1.5.6 — latency test
│
├── 02. Tools and structured outputs
│   │
│   ├── Lesson 2.1 — Function tools
│   │   ├── 2.1.1 — Typed arguments
│   │   ├── 2.1.2 — tool metadata
│   │   ├── 2.1.3 — tool registration
│   │   ├── 2.1.4 — invocation results
│   │   ├── 2.1.5 — mock function
│   │   └── 2.1.6 — inspect tool trace
│   │
│   ├── Lesson 2.2 — Tool validation
│   │   ├── 2.2.1 — Input schema
│   │   ├── 2.2.2 — value constraints
│   │   ├── 2.2.3 — authorization checks
│   │   ├── 2.2.4 — tool exceptions
│   │   ├── 2.2.5 — error response
│   │   └── 2.2.6 — negative test
│   │
│   ├── Lesson 2.3 — Structured output
│   │   ├── 2.3.1 — Output schema
│   │   ├── 2.3.2 — provider support
│   │   ├── 2.3.3 — validation
│   │   ├── 2.3.4 — parse failures
│   │   ├── 2.3.5 — retries
│   │   └── 2.3.6 — fixture output
│   │
│   ├── Lesson 2.4 — Tool approval
│   │   ├── 2.4.1 — Approval requirements
│   │   ├── 2.4.2 — pending requests
│   │   ├── 2.4.3 — approve or reject
│   │   ├── 2.4.4 — session continuity
│   │   ├── 2.4.5 — avoid duplicate execution
│   │   └── 2.4.6 — test denial
│   │
│   └── Lesson 2.5 — MCP integration
│       ├── 2.5.1 — MCP client support
│       ├── 2.5.2 — server configuration
│       ├── 2.5.3 — discover tools
│       ├── 2.5.4 — authorization scope
│       ├── 2.5.5 — read-only example
│       └── 2.5.6 — inspect failure
│   ────────────────────────────────────────
│
├── 03. Sessions and context
│   │
│   ├── Lesson 3.1 — Agent sessions
│   │   ├── 3.1.1 — Create session
│   │   ├── 3.1.2 — associate user identity
│   │   ├── 3.1.3 — maintain turns
│   │   ├── 3.1.4 — session reuse
│   │   ├── 3.1.5 — reset conversation
│   │   └── 3.1.6 — isolation test
│   │
│   ├── Lesson 3.2 — Context providers
│   │   ├── 3.2.1 — Provider lifecycle
│   │   ├── 3.2.2 — retrieve contextual facts
│   │   ├── 3.2.3 — inject context
│   │   ├── 3.2.4 — source attribution
│   │   ├── 3.2.5 — token limits
│   │   └── 3.2.6 — verify context
│   │
│   ├── Lesson 3.3 — Persistent memory
│   │   ├── 3.3.1 — Storage adapter
│   │   ├── 3.3.2 — user namespace
│   │   ├── 3.3.3 — history serialization
│   │   ├── 3.3.4 — retention policy
│   │   ├── 3.3.5 — reload session
│   │   └── 3.3.6 — privacy test
│   │
│   ├── Lesson 3.4 — Context compaction
│   │   ├── 3.4.1 — Conversation size
│   │   ├── 3.4.2 — supported compaction mechanism
│   │   ├── 3.4.3 — preserve key facts
│   │   ├── 3.4.4 — tool response boundaries
│   │   ├── 3.4.5 — measure context
│   │   └── 3.4.6 — compare answers
│   │
│   └── Lesson 3.5 — Runtime model routing
│       ├── 3.5.1 — Model capability
│       ├── 3.5.2 — selection policy
│       ├── 3.5.3 — provider configuration
│       ├── 3.5.4 — state compatibility
│       ├── 3.5.5 — fallback behavior
│       └── 3.5.6 — route test
│
├── 04. Workflow fundamentals
│   │
│   ├── Lesson 4.1 — Graph workflow
│   │   ├── 4.1.1 — Workflow builder
│   │   ├── 4.1.2 — executor
│   │   ├── 4.1.3 — edge
│   │   ├── 4.1.4 — start executor
│   │   ├── 4.1.5 — run workflow
│   │   └── 4.1.6 — inspect events
│   │
│   ├── Lesson 4.2 — Executors
│   │   ├── 4.2.1 — Input message type
│   │   ├── 4.2.2 — executor handler
│   │   ├── 4.2.3 — output messages
│   │   ├── 4.2.4 — executor state
│   │   ├── 4.2.5 — deterministic helper
│   │   └── 4.2.6 — unit test
│   │
│   ├── Lesson 4.3 — Sequential orchestration
│   │   ├── 4.3.1 — Processing stages
│   │   ├── 4.3.2 — connect executors
│   │   ├── 4.3.3 — intermediate payload
│   │   ├── 4.3.4 — state transfer
│   │   ├── 4.3.5 — failure handling
│   │   └── 4.3.6 — end-to-end trace
│   │
│   ├── Lesson 4.4 — Concurrent orchestration
│   │   ├── 4.4.1 — Parallel agents
│   │   ├── 4.4.2 — independent work
│   │   ├── 4.4.3 — aggregation executor
│   │   ├── 4.4.4 — conflict resolution
│   │   ├── 4.4.5 — timeout
│   │   └── 4.4.6 — compare execution
│   │
│   └── Lesson 4.5 — Conditional routing
│       ├── 4.5.1 — Branch condition
│       ├── 4.5.2 — route selection
│       ├── 4.5.3 — typed messages
│       ├── 4.5.4 — fallback
│       ├── 4.5.5 — terminal node
│       └── 4.5.6 — branch fixtures
│   ────────────────────────────────────────
│
├── 05. Multi-agent orchestration
│   │
│   ├── Lesson 5.1 — Handoff workflow
│   │   ├── 5.1.1 — Specialist agent
│   │   ├── 5.1.2 — handoff policy
│   │   ├── 5.1.3 — context transfer
│   │   ├── 5.1.4 — escalation
│   │   ├── 5.1.5 — stop criteria
│   │   └── 5.1.6 — capture trace
│   │
│   ├── Lesson 5.2 — Group coordination
│   │   ├── 5.2.1 — Coordinator role
│   │   ├── 5.2.2 — participant agents
│   │   ├── 5.2.3 — turn selection
│   │   ├── 5.2.4 — iteration cap
│   │   ├── 5.2.5 — result synthesis
│   │   └── 5.2.6 — run evaluation
│   │
│   ├── Lesson 5.3 — Human review workflows
│   │   ├── 5.3.1 — External input request
│   │   ├── 5.3.2 — review payload
│   │   ├── 5.3.3 — resume with response
│   │   ├── 5.3.4 — authorization
│   │   ├── 5.3.5 — denial route
│   │   └── 5.3.6 — audit report
│   │
│   ├── Lesson 5.4 — Workflow checkpoints
│   │   ├── 5.4.1 — Checkpoint storage
│   │   ├── 5.4.2 — workflow state
│   │   ├── 5.4.3 — recovery boundary
│   │   ├── 5.4.4 — restore checkpoint
│   │   ├── 5.4.5 — duplicate tool protection
│   │   └── 5.4.6 — failure test
│   │
│   └── Lesson 5.5 — Reusable workflows
│       ├── 5.5.1 — Workflow composition
│       ├── 5.5.2 — standardized messages
│       ├── 5.5.3 — configurable executors
│       ├── 5.5.4 — integration boundaries
│       ├── 5.5.5 — test doubles
│       └── 5.5.6 — reuse example
│
├── 06. Middleware and testing
│   │
│   ├── Lesson 6.1 — Agent middleware
│   │   ├── 6.1.1 — Middleware chain
│   │   ├── 6.1.2 — run context
│   │   ├── 6.1.3 — before and after execution
│   │   ├── 6.1.4 — next callback
│   │   ├── 6.1.5 — safe mutation
│   │   └── 6.1.6 — trace test
│   │
│   ├── Lesson 6.2 — Chat middleware
│   │   ├── 6.2.1 — Messages inspection
│   │   ├── 6.2.2 — model options
│   │   ├── 6.2.3 — request timing
│   │   ├── 6.2.4 — response inspection
│   │   ├── 6.2.5 — redaction
│   │   └── 6.2.6 — mocked client
│   │
│   ├── Lesson 6.3 — Function middleware
│   │   ├── 6.3.1 — Tool call interception
│   │   ├── 6.3.2 — arguments
│   │   ├── 6.3.3 — permission check
│   │   ├── 6.3.4 — result filter
│   │   ├── 6.3.5 — tool timing
│   │   └── 6.3.6 — block test
│   │
│   ├── Lesson 6.4 — Agent evaluation
│   │   ├── 6.4.1 — Test requests
│   │   ├── 6.4.2 — expected behavior
│   │   ├── 6.4.3 — tool assertions
│   │   ├── 6.4.4 — groundedness check
│   │   ├── 6.4.5 — evaluator limitations
│   │   └── 6.4.6 — regression report
│   │
│   └── Lesson 6.5 — Observability
│       ├── 6.5.1 — Tracing setup
│       ├── 6.5.2 — span correlation
│       ├── 6.5.3 — workflow events
│       ├── 6.5.4 — latency measures
│       ├── 6.5.5 — token accounting
│       └── 6.5.6 — redact sensitive data
│   ────────────────────────────────────────
│
└── 07. Production projects
    │
    ├── Lesson 7.1 — Configuration and secrets
    │   ├── 7.1.1 — Environment config
    │   ├── 7.1.2 — managed identity where supported
    │   ├── 7.1.3 — secret rotation
    │   ├── 7.1.4 — model settings
    │   ├── 7.1.5 — deployment config
    │   └── 7.1.6 — validation test
    │
    ├── Lesson 7.2 — Hosted agent service
    │   ├── 7.2.1 — Request contract
    │   ├── 7.2.2 — session lookup
    │   ├── 7.2.3 — model timeout
    │   ├── 7.2.4 — concurrency handling
    │   ├── 7.2.5 — streaming endpoint
    │   └── 7.2.6 — health test
    │
    ├── Lesson 7.3 — Resilient agent runtime
    │   ├── 7.3.1 — Rate-limit retry
    │   ├── 7.3.2 — bounded attempts
    │   ├── 7.3.3 — circuit breaker
    │   ├── 7.3.4 — idempotency
    │   ├── 7.3.5 — logging
    │   └── 7.3.6 — outage simulation
    │
    ├── Lesson 7.4 — Enterprise assistant project
    │   ├── 7.4.1 — Agent instructions
    │   ├── 7.4.2 — authorized lookup tools
    │   ├── 7.4.3 — session state
    │   ├── 7.4.4 — approval workflow
    │   ├── 7.4.5 — evaluation cases
    │   └── 7.4.6 — deployment plan
    │
    └── Lesson 7.5 — Multi-agent processing project
        ├── 7.5.1 — Classifier executor
        ├── 7.5.2 — specialist agents
        ├── 7.5.3 — parallel evidence
        ├── 7.5.4 — review executor
        ├── 7.5.5 — checkpoint recovery
        └── 7.5.6 — trace report
```
