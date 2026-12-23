# LangGraph — Mini Syllabus

**AST-style hierarchical knowledge tree | Implementation-focused | Beginner → Applied**

- **Category:** Agentic AI
- **Sections:** 7
- **Lessons:** 35
- **Sublessons:** 210
- **Structure:** Framework / Library → Section → Lesson → Numbered sublesson
- **Scope:** Compact, practical Python-first tool curriculum; not a replacement for the underlying theoretical subject.
- **Official documentation:** https://docs.langchain.com/oss/python/langgraph/overview

## Lesson generation rules

- Generate one lesson group per `Lesson <section.lesson ID> —` node and teach all six numbered sublessons in order.
- Do not skip, merge, split or renumber lessons or sublessons.
- Level 1 Beginner friendly only. Build the idea, teach jargon on the go, avoid textbook filler and childish analogies.
- Prioritize runnable examples, expected outputs, common errors, and practical implementation; explain the minimum prerequisite concepts in context.
- Verify commands, imports, API signatures, features, version and backend compatibility against the official documentation before giving implementation details.
- Use technically accurate, static SVG illustrations of actual mechanisms; avoid overlap, decorative diagrams, and unnecessary card splitting.
- Use Python graphs with a fake model or authorized read-only tools, show node/edge/state transitions and exact update values, and bound loops. Explain checkpoint replay and approval implications before side effects.

## Section allocation

| Section | Lessons |
|---|---:|
| 01. Graph fundamentals | 5 |
| 02. Agent execution | 5 |
| 03. State and graph composition | 5 |
| 04. Persistence and memory | 5 |
| 05. Streaming and reliability | 5 |
| 06. Advanced patterns | 5 |
| 07. Deployment projects | 5 |
| **Total** | **35** |

## Complete syllabus tree

```text
LangGraph
│
├── 01. Graph fundamentals
│   │
│   ├── Lesson 1.1 — Environment and first graph
│   │   ├── 1.1.1 — Install packages
│   │   ├── 1.1.2 — model provider config
│   │   ├── 1.1.3 — import StateGraph
│   │   ├── 1.1.4 — define state
│   │   ├── 1.1.5 — compile graph
│   │   └── 1.1.6 — invoke sample
│   │
│   ├── Lesson 1.2 — State schemas
│   │   ├── 1.2.1 — TypedDict schema
│   │   ├── 1.2.2 — channels
│   │   ├── 1.2.3 — input and output schema
│   │   ├── 1.2.4 — partial updates
│   │   ├── 1.2.5 — validation boundaries
│   │   └── 1.2.6 — inspect state
│   │
│   ├── Lesson 1.3 — Nodes
│   │   ├── 1.3.1 — Node signature
│   │   ├── 1.3.2 — state input
│   │   ├── 1.3.3 — returned updates
│   │   ├── 1.3.4 — pure functions
│   │   ├── 1.3.5 — side effects
│   │   └── 1.3.6 — unit test
│   │
│   ├── Lesson 1.4 — Edges
│   │   ├── 1.4.1 — START and END
│   │   ├── 1.4.2 — add_edge
│   │   ├── 1.4.3 — sequential routing
│   │   ├── 1.4.4 — graph compilation
│   │   ├── 1.4.5 — invocation
│   │   └── 1.4.6 — trace node order
│   │
│   └── Lesson 1.5 — Conditional routing
│       ├── 1.5.1 — Router function
│       ├── 1.5.2 — conditional edges
│       ├── 1.5.3 — route mapping
│       ├── 1.5.4 — fallback branch
│       ├── 1.5.5 — termination
│       └── 1.5.6 — test routes
│
├── 02. Agent execution
│   │
│   ├── Lesson 2.1 — Messages state
│   │   ├── 2.1.1 — MessagesState
│   │   ├── 2.1.2 — message types
│   │   ├── 2.1.3 — add_messages reducer
│   │   ├── 2.1.4 — message IDs
│   │   ├── 2.1.5 — tool responses
│   │   └── 2.1.6 — inspect history
│   │
│   ├── Lesson 2.2 — Model node
│   │   ├── 2.2.1 — Chat model initialization
│   │   ├── 2.2.2 — messages input
│   │   ├── 2.2.3 — system instruction
│   │   ├── 2.2.4 — invoke method
│   │   ├── 2.2.5 — result updates
│   │   └── 2.2.6 — fake-model test
│   │
│   ├── Lesson 2.3 — Tools
│   │   ├── 2.3.1 — Tool function schema
│   │   ├── 2.3.2 — argument validation
│   │   ├── 2.3.3 — bind_tools
│   │   ├── 2.3.4 — tool calls
│   │   ├── 2.3.5 — ToolMessage
│   │   └── 2.3.6 — safe mock tool
│   │
│   ├── Lesson 2.4 — Tool execution loop
│   │   ├── 2.4.1 — ToolNode
│   │   ├── 2.4.2 — tools_condition
│   │   ├── 2.4.3 — model-to-tool edge
│   │   ├── 2.4.4 — return to model
│   │   ├── 2.4.5 — no-tool exit
│   │   └── 2.4.6 — recursion limit
│   │
│   └── Lesson 2.5 — Structured output
│       ├── 2.5.1 — Typed output schema
│       ├── 2.5.2 — model capability
│       ├── 2.5.3 — parsing failures
│       ├── 2.5.4 — state storage
│       ├── 2.5.5 — validation node
│       └── 2.5.6 — test malformed response
│   ────────────────────────────────────────
│
├── 03. State and graph composition
│   │
│   ├── Lesson 3.1 — Reducers
│   │   ├── 3.1.1 — State update merging
│   │   ├── 3.1.2 — default overwrite
│   │   ├── 3.1.3 — annotated reducer
│   │   ├── 3.1.4 — concurrent updates
│   │   ├── 3.1.5 — deterministic merge
│   │   └── 3.1.6 — test branches
│   │
│   ├── Lesson 3.2 — Parallel branches
│   │   ├── 3.2.1 — Fan-out edges
│   │   ├── 3.2.2 — independent nodes
│   │   ├── 3.2.3 — fan-in
│   │   ├── 3.2.4 — reducer compatibility
│   │   ├── 3.2.5 — shared state conflicts
│   │   └── 3.2.6 — trace results
│   │
│   ├── Lesson 3.3 — Dynamic fan-out
│   │   ├── 3.3.1 — Send objects
│   │   ├── 3.3.2 — work item state
│   │   ├── 3.3.3 — map tasks
│   │   ├── 3.3.4 — collect results
│   │   ├── 3.3.5 — concurrency limits
│   │   └── 3.3.6 — aggregation test
│   │
│   ├── Lesson 3.4 — Command routing
│   │   ├── 3.4.1 — Command updates
│   │   ├── 3.4.2 — goto target
│   │   ├── 3.4.3 — type annotations
│   │   ├── 3.4.4 — conditional edge comparison
│   │   ├── 3.4.5 — avoid competing routes
│   │   └── 3.4.6 — test navigation
│   │
│   └── Lesson 3.5 — Subgraphs
│       ├── 3.5.1 — Shared state keys
│       ├── 3.5.2 — private subgraph state
│       ├── 3.5.3 — wrapper node
│       ├── 3.5.4 — compile child
│       ├── 3.5.5 — persistence implications
│       └── 3.5.6 — trace nested run
│
├── 04. Persistence and memory
│   │
│   ├── Lesson 4.1 — Checkpointers
│   │   ├── 4.1.1 — In-memory saver
│   │   ├── 4.1.2 — persistent saver option
│   │   ├── 4.1.3 — thread_id
│   │   ├── 4.1.4 — snapshots
│   │   ├── 4.1.5 — checkpoint configuration
│   │   └── 4.1.6 — inspect history
│   │
│   ├── Lesson 4.2 — Resume execution
│   │   ├── 4.2.1 — Checkpoint selection
│   │   ├── 4.2.2 — state retrieval
│   │   ├── 4.2.3 — invoke existing thread
│   │   ├── 4.2.4 — failure recovery
│   │   ├── 4.2.5 — durable boundaries
│   │   └── 4.2.6 — replay test
│   │
│   ├── Lesson 4.3 — Interrupts
│   │   ├── 4.3.1 — interrupt call
│   │   ├── 4.3.2 — serialized payload
│   │   ├── 4.3.3 — checkpoint prerequisite
│   │   ├── 4.3.4 — Command resume
│   │   ├── 4.3.5 — node restart
│   │   └── 4.3.6 — approval test
│   │
│   ├── Lesson 4.4 — Long-term stores
│   │   ├── 4.4.1 — Namespace
│   │   ├── 4.4.2 — key and value
│   │   ├── 4.4.3 — store injection
│   │   ├── 4.4.4 — cross-thread lookup
│   │   ├── 4.4.5 — user isolation
│   │   └── 4.4.6 — retention test
│   │
│   └── Lesson 4.5 — Conversation trimming
│       ├── 4.5.1 — Token budget
│       ├── 4.5.2 — remove messages safely
│       ├── 4.5.3 — summary state
│       ├── 4.5.4 — preserve tool pairs
│       ├── 4.5.5 — memory retrieval
│       └── 4.5.6 — measure context
│   ────────────────────────────────────────
│
├── 05. Streaming and reliability
│   │
│   ├── Lesson 5.1 — Streaming events
│   │   ├── 5.1.1 — stream method
│   │   ├── 5.1.2 — updates mode
│   │   ├── 5.1.3 — values mode
│   │   ├── 5.1.4 — messages mode
│   │   ├── 5.1.5 — event iteration
│   │   └── 5.1.6 — display partial progress
│   │
│   ├── Lesson 5.2 — Async graphs
│   │   ├── 5.2.1 — Async node
│   │   ├── 5.2.2 — ainvoke
│   │   ├── 5.2.3 — astream
│   │   ├── 5.2.4 — concurrent tool I/O
│   │   ├── 5.2.5 — timeout handling
│   │   └── 5.2.6 — cancellation test
│   │
│   ├── Lesson 5.3 — Retries and failure handling
│   │   ├── 5.3.1 — RetryPolicy support
│   │   ├── 5.3.2 — transient failures
│   │   ├── 5.3.3 — non-retryable errors
│   │   ├── 5.3.4 — fallback node
│   │   ├── 5.3.5 — idempotent tool
│   │   └── 5.3.6 — simulate failure
│   │
│   ├── Lesson 5.4 — Human review
│   │   ├── 5.4.1 — Review payload
│   │   ├── 5.4.2 — approve reject routing
│   │   ├── 5.4.3 — edited arguments
│   │   ├── 5.4.4 — resume command
│   │   ├── 5.4.5 — permission check
│   │   └── 5.4.6 — audit trace
│   │
│   └── Lesson 5.5 — Graph testing
│       ├── 5.5.1 — Node unit tests
│       ├── 5.5.2 — fake model
│       ├── 5.5.3 — fixture state
│       ├── 5.5.4 — route assertions
│       ├── 5.5.5 — integration invocation
│       └── 5.5.6 — snapshot test
│
├── 06. Advanced patterns
│   │
│   ├── Lesson 6.1 — Supervisor routing
│   │   ├── 6.1.1 — Coordinator state
│   │   ├── 6.1.2 — worker nodes
│   │   ├── 6.1.3 — routing decisions
│   │   ├── 6.1.4 — worker results
│   │   ├── 6.1.5 — termination criterion
│   │   └── 6.1.6 — run trace
│   │
│   ├── Lesson 6.2 — Planner executor
│   │   ├── 6.2.1 — Plan schema
│   │   ├── 6.2.2 — executor node
│   │   ├── 6.2.3 — progress updates
│   │   ├── 6.2.4 — replan condition
│   │   ├── 6.2.5 — bounded iterations
│   │   └── 6.2.6 — verify results
│   │
│   ├── Lesson 6.3 — Retrieval graph
│   │   ├── 6.3.1 — Query node
│   │   ├── 6.3.2 — retriever tool
│   │   ├── 6.3.3 — document state
│   │   ├── 6.3.4 — evidence grader
│   │   ├── 6.3.5 — answer generation
│   │   └── 6.3.6 — cite sources
│   │
│   ├── Lesson 6.4 — Evaluation loop
│   │   ├── 6.4.1 — Draft output
│   │   ├── 6.4.2 — critique schema
│   │   ├── 6.4.3 — revision node
│   │   ├── 6.4.4 — stop threshold
│   │   ├── 6.4.5 — max iterations
│   │   └── 6.4.6 — compare outputs
│   │
│   └── Lesson 6.5 — Observability
│       ├── 6.5.1 — Graph visualization
│       ├── 6.5.2 — run identifiers
│       ├── 6.5.3 — trace events
│       ├── 6.5.4 — redact secrets
│       ├── 6.5.5 — latency per node
│       └── 6.5.6 — inspect failure
│   ────────────────────────────────────────
│
└── 07. Deployment projects
    │
    ├── Lesson 7.1 — Graph configuration
    │   ├── 7.1.1 — Runtime configuration
    │   ├── 7.1.2 — model settings
    │   ├── 7.1.3 — environment variables
    │   ├── 7.1.4 — thread identifiers
    │   ├── 7.1.5 — dependency pinning
    │   └── 7.1.6 — config test
    │
    ├── Lesson 7.2 — Persistent deployment
    │   ├── 7.2.1 — Storage backend choice
    │   ├── 7.2.2 — session boundary
    │   ├── 7.2.3 — checkpoint migrations
    │   ├── 7.2.4 — concurrent runs
    │   ├── 7.2.5 — access controls
    │   └── 7.2.6 — restart test
    │
    ├── Lesson 7.3 — Safety and permissions
    │   ├── 7.3.1 — Tool allowlist
    │   ├── 7.3.2 — prompt injection boundary
    │   ├── 7.3.3 — sensitive state
    │   ├── 7.3.4 — human approval
    │   ├── 7.3.5 — logging policy
    │   └── 7.3.6 — adversarial test
    │
    ├── Lesson 7.4 — Support agent project
    │   ├── 7.4.1 — Question router
    │   ├── 7.4.2 — knowledge retrieval
    │   ├── 7.4.3 — tools
    │   ├── 7.4.4 — escalation interrupt
    │   ├── 7.4.5 — evaluation fixtures
    │   └── 7.4.6 — trace report
    │
    └── Lesson 7.5 — Research workflow project
        ├── 7.5.1 — Task decomposition
        ├── 7.5.2 — parallel retrieval
        ├── 7.5.3 — evidence aggregation
        ├── 7.5.4 — review node
        ├── 7.5.5 — final synthesis
        └── 7.5.6 — reproducibility test
```
