# Google ADK — Mini Syllabus

**AST-style hierarchical knowledge tree | Implementation-focused | Beginner → Applied**

- **Category:** AI Agents
- **Sections:** 7
- **Lessons:** 35
- **Sublessons:** 210
- **Structure:** Framework / Library → Section → Lesson → Numbered sublesson
- **Scope:** Compact, practical Python-first tool curriculum; not a replacement for the underlying theoretical subject.
- **Official documentation:** https://google.github.io/adk-docs/

## Lesson generation rules

- Generate one lesson group per `Lesson <section.lesson ID> —` node and teach all six numbered sublessons in order.
- Do not skip, merge, split or renumber lessons or sublessons.
- Level 1 Beginner friendly only. Build the idea, teach jargon on the go, avoid textbook filler and childish analogies.
- Prioritize runnable examples, expected outputs, common errors, and practical implementation; explain the minimum prerequisite concepts in context.
- Verify commands, imports, API signatures, features, version and backend compatibility against the official documentation before giving implementation details.
- Use technically accurate, static SVG illustrations of actual mechanisms; avoid overlap, decorative diagrams, and unnecessary card splitting.
- Use the Python SDK, a local or mock model where supported, and synthetic session data. Show agent event flow and state deltas; clearly identify provider restrictions and tool permission boundaries.

## Section allocation

| Section | Lessons |
|---|---:|
| 01. Setup and agent runtime | 5 |
| 02. Tools and control | 5 |
| 03. Sessions, state and memory | 5 |
| 04. Agent orchestration | 5 |
| 05. Callbacks and safety | 5 |
| 06. Testing and operations | 5 |
| 07. Deployment projects | 5 |
| **Total** | **35** |

## Complete syllabus tree

```text
Google ADK
│
├── 01. Setup and agent runtime
│   │
│   ├── Lesson 1.1 — ADK installation
│   │   ├── 1.1.1 — Python environment
│   │   ├── 1.1.2 — package installation
│   │   ├── 1.1.3 — model credentials
│   │   ├── 1.1.4 — project layout
│   │   ├── 1.1.5 — import check
│   │   └── 1.1.6 — version verification
│   │
│   ├── Lesson 1.2 — Agent configuration
│   │   ├── 1.2.1 — Agent name
│   │   ├── 1.2.2 — model selection
│   │   ├── 1.2.3 — instructions
│   │   ├── 1.2.4 — description
│   │   ├── 1.2.5 — tool list
│   │   └── 1.2.6 — config inspection
│   │
│   ├── Lesson 1.3 — First agent run
│   │   ├── 1.3.1 — Runner
│   │   ├── 1.3.2 — session service
│   │   ├── 1.3.3 — user and session IDs
│   │   ├── 1.3.4 — send message
│   │   ├── 1.3.5 — iterate events
│   │   └── 1.3.6 — final response
│   │
│   ├── Lesson 1.4 — Development tooling
│   │   ├── 1.4.1 — ADK command-line tools
│   │   ├── 1.4.2 — local development UI
│   │   ├── 1.4.3 — test prompts
│   │   ├── 1.4.4 — event inspection
│   │   ├── 1.4.5 — reload changes
│   │   └── 1.4.6 — debug run
│   │
│   └── Lesson 1.5 — Model integrations
│       ├── 1.5.1 — Gemini configuration
│       ├── 1.5.2 — supported alternatives
│       ├── 1.5.3 — API credentials
│       ├── 1.5.4 — model settings
│       ├── 1.5.5 — provider limits
│       └── 1.5.6 — sample output
│
├── 02. Tools and control
│   │
│   ├── Lesson 2.1 — Function tools
│   │   ├── 2.1.1 — Function signature
│   │   ├── 2.1.2 — docstring
│   │   ├── 2.1.3 — typed inputs
│   │   ├── 2.1.4 — return dictionary
│   │   ├── 2.1.5 — register tool
│   │   └── 2.1.6 — inspect invocation
│   │
│   ├── Lesson 2.2 — Tool context
│   │   ├── 2.2.1 — ToolContext access
│   │   ├── 2.2.2 — session state update
│   │   ├── 2.2.3 — invocation metadata
│   │   ├── 2.2.4 — artifact access where supported
│   │   ├── 2.2.5 — permission boundaries
│   │   └── 2.2.6 — mock context test
│   │
│   ├── Lesson 2.3 — Built-in tools
│   │   ├── 2.3.1 — Supported tool inventory
│   │   ├── 2.3.2 — model compatibility
│   │   ├── 2.3.3 — configuration
│   │   ├── 2.3.4 — input constraints
│   │   ├── 2.3.5 — result inspection
│   │   └── 2.3.6 — authorized test
│   │
│   ├── Lesson 2.4 — Agent-as-tool
│   │   ├── 2.4.1 — AgentTool
│   │   ├── 2.4.2 — child agent instructions
│   │   ├── 2.4.3 — typed request
│   │   ├── 2.4.4 — returned response
│   │   ├── 2.4.5 — bounded invocation
│   │   └── 2.4.6 — trace delegation
│   │
│   └── Lesson 2.5 — MCP tools
│       ├── 2.5.1 — MCP toolset
│       ├── 2.5.2 — transport configuration
│       ├── 2.5.3 — tool filtering
│       ├── 2.5.4 — credentials
│       ├── 2.5.5 — connection lifecycle
│       └── 2.5.6 — read-only mock test
│   ────────────────────────────────────────
│
├── 03. Sessions, state and memory
│   │
│   ├── Lesson 3.1 — Session services
│   │   ├── 3.1.1 — Session creation
│   │   ├── 3.1.2 — app identity
│   │   ├── 3.1.3 — user ID
│   │   ├── 3.1.4 — session ID
│   │   ├── 3.1.5 — event history
│   │   └── 3.1.6 — isolation test
│   │
│   ├── Lesson 3.2 — State management
│   │   ├── 3.2.1 — State dictionary
│   │   ├── 3.2.2 — output_key
│   │   ├── 3.2.3 — scoped state prefixes
│   │   ├── 3.2.4 — event deltas
│   │   ├── 3.2.5 — read write boundaries
│   │   └── 3.2.6 — verify persistence
│   │
│   ├── Lesson 3.3 — Memory services
│   │   ├── 3.3.1 — Session versus memory
│   │   ├── 3.3.2 — memory ingestion
│   │   ├── 3.3.3 — search interface
│   │   ├── 3.3.4 — retrieval context
│   │   ├── 3.3.5 — user separation
│   │   └── 3.3.6 — recall test
│   │
│   ├── Lesson 3.4 — Artifacts
│   │   ├── 3.4.1 — Artifact service
│   │   ├── 3.4.2 — named artifact
│   │   ├── 3.4.3 — versioned save
│   │   ├── 3.4.4 — load artifact
│   │   ├── 3.4.5 — media type
│   │   └── 3.4.6 — lifecycle test
│   │
│   └── Lesson 3.5 — Context management
│       ├── 3.5.1 — Instruction variables
│       ├── 3.5.2 — request context
│       ├── 3.5.3 — conversation history
│       ├── 3.5.4 — compaction support
│       ├── 3.5.5 — token budget
│       └── 3.5.6 — inspect payload
│
├── 04. Agent orchestration
│   │
│   ├── Lesson 4.1 — Sub-agent delegation
│   │   ├── 4.1.1 — Parent child hierarchy
│   │   ├── 4.1.2 — descriptions
│   │   ├── 4.1.3 — transfer selection
│   │   ├── 4.1.4 — shared session
│   │   ├── 4.1.5 — return behavior
│   │   └── 4.1.6 — routing test
│   │
│   ├── Lesson 4.2 — SequentialAgent
│   │   ├── 4.2.1 — Ordered sub-agents
│   │   ├── 4.2.2 — previous output state
│   │   ├── 4.2.3 — stage instructions
│   │   ├── 4.2.4 — output keys
│   │   ├── 4.2.5 — error handling
│   │   └── 4.2.6 — trace sequence
│   │
│   ├── Lesson 4.3 — ParallelAgent
│   │   ├── 4.3.1 — Concurrent branches
│   │   ├── 4.3.2 — independent outputs
│   │   ├── 4.3.3 — shared state conflicts
│   │   ├── 4.3.4 — result aggregation
│   │   ├── 4.3.5 — latency
│   │   └── 4.3.6 — trace concurrency
│   │
│   ├── Lesson 4.4 — LoopAgent
│   │   ├── 4.4.1 — Repeated child run
│   │   ├── 4.4.2 — max_iterations
│   │   ├── 4.4.3 — completion signal
│   │   ├── 4.4.4 — state updates
│   │   ├── 4.4.5 — stop rule
│   │   └── 4.4.6 — termination test
│   │
│   └── Lesson 4.5 — Custom agents
│       ├── 4.5.1 — BaseAgent interface
│       ├── 4.5.2 — execution lifecycle
│       ├── 4.5.3 — event emission
│       ├── 4.5.4 — sub-agent calls
│       ├── 4.5.5 — custom conditions
│       └── 4.5.6 — unit test
│   ────────────────────────────────────────
│
├── 05. Callbacks and safety
│   │
│   ├── Lesson 5.1 — Agent callbacks
│   │   ├── 5.1.1 — Before agent hook
│   │   ├── 5.1.2 — after agent hook
│   │   ├── 5.1.3 — CallbackContext
│   │   ├── 5.1.4 — state inspection
│   │   ├── 5.1.5 — short-circuit behavior
│   │   └── 5.1.6 — callback test
│   │
│   ├── Lesson 5.2 — Model callbacks
│   │   ├── 5.2.1 — Before model hook
│   │   ├── 5.2.2 — request inspection
│   │   ├── 5.2.3 — after model hook
│   │   ├── 5.2.4 — response filtering
│   │   ├── 5.2.5 — safe logging
│   │   └── 5.2.6 — mock model
│   │
│   ├── Lesson 5.3 — Tool callbacks
│   │   ├── 5.3.1 — Before tool hook
│   │   ├── 5.3.2 — argument validation
│   │   ├── 5.3.3 — tool result check
│   │   ├── 5.3.4 — after tool hook
│   │   ├── 5.3.5 — deny unsafe action
│   │   └── 5.3.6 — audit trace
│   │
│   ├── Lesson 5.4 — Output contracts
│   │   ├── 5.4.1 — Input schema
│   │   ├── 5.4.2 — output schema support
│   │   ├── 5.4.3 — structured state
│   │   ├── 5.4.4 — capability constraints
│   │   ├── 5.4.5 — validation errors
│   │   └── 5.4.6 — test examples
│   │
│   └── Lesson 5.5 — Human approval and safeguards
│       ├── 5.5.1 — Supported confirmation flow
│       ├── 5.5.2 — user response
│       ├── 5.5.3 — role checks
│       ├── 5.5.4 — injection boundary
│       ├── 5.5.5 — denial behavior
│       └── 5.5.6 — security test
│
├── 06. Testing and operations
│   │
│   ├── Lesson 6.1 — Agent evaluation
│   │   ├── 6.1.1 — Evaluation dataset
│   │   ├── 6.1.2 — expected trajectory
│   │   ├── 6.1.3 — expected response
│   │   ├── 6.1.4 — evaluation metrics
│   │   ├── 6.1.5 — run evaluation
│   │   └── 6.1.6 — failure review
│   │
│   ├── Lesson 6.2 — Unit and integration tests
│   │   ├── 6.2.1 — Fake model
│   │   ├── 6.2.2 — mock tools
│   │   ├── 6.2.3 — session fixtures
│   │   ├── 6.2.4 — state assertions
│   │   ├── 6.2.5 — event assertions
│   │   └── 6.2.6 — regression suite
│   │
│   ├── Lesson 6.3 — Streaming events
│   │   ├── 6.3.1 — Event content
│   │   ├── 6.3.2 — author
│   │   ├── 6.3.3 — function call and response
│   │   ├── 6.3.4 — partial output
│   │   ├── 6.3.5 — final event
│   │   └── 6.3.6 — error handling
│   │
│   ├── Lesson 6.4 — Observability
│   │   ├── 6.4.1 — Invocation IDs
│   │   ├── 6.4.2 — traces
│   │   ├── 6.4.3 — callbacks
│   │   ├── 6.4.4 — latency
│   │   ├── 6.4.5 — privacy-aware logs
│   │   └── 6.4.6 — inspect failed run
│   │
│   └── Lesson 6.5 — Runtime resilience
│       ├── 6.5.1 — Model rate limits
│       ├── 6.5.2 — tool timeout
│       ├── 6.5.3 — bounded retries
│       ├── 6.5.4 — safe fallback
│       ├── 6.5.5 — request cancellation
│       └── 6.5.6 — outage simulation
│   ────────────────────────────────────────
│
└── 07. Deployment projects
    │
    ├── Lesson 7.1 — Service configuration
    │   ├── 7.1.1 — Environment variables
    │   ├── 7.1.2 — model identity
    │   ├── 7.1.3 — service credentials
    │   ├── 7.1.4 — session backend
    │   ├── 7.1.5 — runtime config
    │   └── 7.1.6 — smoke test
    │
    ├── Lesson 7.2 — Cloud deployment
    │   ├── 7.2.1 — Supported hosted runtimes
    │   ├── 7.2.2 — packaging
    │   ├── 7.2.3 — dependency manifest
    │   ├── 7.2.4 — authentication
    │   ├── 7.2.5 — persistent state
    │   └── 7.2.6 — health checks
    │
    ├── Lesson 7.3 — Local knowledge assistant
    │   ├── 7.3.1 — Retriever function
    │   ├── 7.3.2 — evidence response
    │   ├── 7.3.3 — session state
    │   ├── 7.3.4 — follow-up handling
    │   ├── 7.3.5 — evaluation
    │   └── 7.3.6 — citation check
    │
    ├── Lesson 7.4 — Multi-agent support project
    │   ├── 7.4.1 — Triage agent
    │   ├── 7.4.2 — specialist agents
    │   ├── 7.4.3 — shared state
    │   ├── 7.4.4 — escalation policy
    │   ├── 7.4.5 — callback logging
    │   └── 7.4.6 — evaluation set
    │
    └── Lesson 7.5 — Document workflow project
        ├── 7.5.1 — Sequential processing
        ├── 7.5.2 — parallel classification
        ├── 7.5.3 — artifact output
        ├── 7.5.4 — review checkpoint
        ├── 7.5.5 — failure handling
        └── 7.5.6 — deployment test
```
