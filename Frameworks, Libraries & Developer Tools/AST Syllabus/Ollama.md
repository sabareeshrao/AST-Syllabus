# Ollama — Mini Syllabus

**AST-style hierarchical knowledge tree | Implementation-focused | Beginner → Applied**

- **Category:** Local LLM Deployment
- **Sections:** 4
- **Lessons:** 20
- **Sublessons:** 120
- **Structure:** Framework / Library → Section → Lesson → Numbered sublesson
- **Scope:** Compact, practical Python-first tool curriculum; not a replacement for the underlying theoretical subject.
- **Official documentation:** https://docs.ollama.com/

## Lesson generation rules

- Generate one lesson group per `Lesson <section.lesson ID> —` node and teach all six numbered sublessons in order.
- Do not skip, merge, split or renumber lessons or sublessons.
- Level 1 Beginner friendly only. Build the idea, teach jargon on the go, avoid textbook filler and childish analogies.
- Prioritize runnable examples, expected outputs, common errors, and practical implementation; explain the minimum prerequisite concepts in context.
- Verify commands, imports, API signatures, features, version and backend compatibility against the official documentation before giving implementation details.
- Use technically accurate, static SVG illustrations of actual mechanisms; avoid overlap, decorative diagrams, and unnecessary card splitting.
- Use a local runtime and appropriately licensed models; show command/API request and response samples, resource measurements and model capability checks. Keep the service local or properly access controlled.

## Section allocation

| Section | Lessons |
|---|---:|
| 01. Installation and models | 5 |
| 02. Local APIs and integrations | 5 |
| 03. Performance and operations | 5 |
| 04. Applied workflows | 5 |
| **Total** | **20** |

## Complete syllabus tree

```text
Ollama
│
├── 01. Installation and models
│   │
│   ├── Lesson 1.1 — Install local runtime
│   │   ├── 1.1.1 — OS-specific setup
│   │   ├── 1.1.2 — service process
│   │   ├── 1.1.3 — local client
│   │   ├── 1.1.4 — version command
│   │   ├── 1.1.5 — device support
│   │   └── 1.1.6 — health check
│   │
│   ├── Lesson 1.2 — Model lifecycle
│   │   ├── 1.2.1 — Model registry
│   │   ├── 1.2.2 — pull command
│   │   ├── 1.2.3 — list installed models
│   │   ├── 1.2.4 — run command
│   │   ├── 1.2.5 — remove model
│   │   └── 1.2.6 — disk usage
│   │
│   ├── Lesson 1.3 — Model selection
│   │   ├── 1.3.1 — Model families
│   │   ├── 1.3.2 — parameter sizes
│   │   ├── 1.3.3 — quantization tags
│   │   ├── 1.3.4 — context capacity
│   │   ├── 1.3.5 — capability checks
│   │   └── 1.3.6 — latency comparison
│   │
│   ├── Lesson 1.4 — Interactive generation
│   │   ├── 1.4.1 — Prompt request
│   │   ├── 1.4.2 — response stream
│   │   ├── 1.4.3 — conversation history
│   │   ├── 1.4.4 — system instruction
│   │   ├── 1.4.5 — exit command
│   │   └── 1.4.6 — compare answers
│   │
│   └── Lesson 1.5 — Model configuration
│       ├── 1.5.1 — Modelfile syntax
│       ├── 1.5.2 — FROM directive
│       ├── 1.5.3 — SYSTEM directive
│       ├── 1.5.4 — PARAMETER settings
│       ├── 1.5.5 — create model
│       └── 1.5.6 — test custom tag
│
├── 02. Local APIs and integrations
│   │
│   ├── Lesson 2.1 — Generate API
│   │   ├── 2.1.1 — Local endpoint
│   │   ├── 2.1.2 — model field
│   │   ├── 2.1.3 — prompt field
│   │   ├── 2.1.4 — streaming JSON
│   │   ├── 2.1.5 — completion metadata
│   │   └── 2.1.6 — request test
│   │
│   ├── Lesson 2.2 — Chat API
│   │   ├── 2.2.1 — Messages array
│   │   ├── 2.2.2 — roles
│   │   ├── 2.2.3 — model options
│   │   ├── 2.2.4 — streaming
│   │   ├── 2.2.5 — conversation state responsibility
│   │   └── 2.2.6 — multi-turn test
│   │
│   ├── Lesson 2.3 — Embeddings API
│   │   ├── 2.3.1 — Supported embedding model
│   │   ├── 2.3.2 — input text
│   │   ├── 2.3.3 — batched input
│   │   ├── 2.3.4 — returned vector
│   │   ├── 2.3.5 — dimension check
│   │   └── 2.3.6 — similarity example
│   │
│   ├── Lesson 2.4 — Structured output
│   │   ├── 2.4.1 — JSON format option
│   │   ├── 2.4.2 — schema option
│   │   ├── 2.4.3 — model compatibility
│   │   ├── 2.4.4 — validate object
│   │   ├── 2.4.5 — parse error
│   │   └── 2.4.6 — retry safely
│   │
│   └── Lesson 2.5 — Tool and vision support
│       ├── 2.5.1 — Model capability check
│       ├── 2.5.2 — tool definitions
│       ├── 2.5.3 — tool response loop
│       ├── 2.5.4 — image input
│       ├── 2.5.5 — model limitations
│       └── 2.5.6 — mock request
│   ────────────────────────────────────────
│
├── 03. Performance and operations
│   │
│   ├── Lesson 3.1 — Context configuration
│   │   ├── 3.1.1 — Context length
│   │   ├── 3.1.2 — prompt token usage
│   │   ├── 3.1.3 — output budget
│   │   ├── 3.1.4 — memory tradeoff
│   │   ├── 3.1.5 — runtime setting
│   │   └── 3.1.6 — compare long inputs
│   │
│   ├── Lesson 3.2 — GPU and CPU execution
│   │   ├── 3.2.1 — Hardware detection
│   │   ├── 3.2.2 — GPU offload support
│   │   ├── 3.2.3 — CPU fallback
│   │   ├── 3.2.4 — loaded model memory
│   │   ├── 3.2.5 — device inspection
│   │   └── 3.2.6 — benchmark
│   │
│   ├── Lesson 3.3 — Concurrency and loading
│   │   ├── 3.3.1 — Loaded model lifetime
│   │   ├── 3.3.2 — keep_alive
│   │   ├── 3.3.3 — request queue
│   │   ├── 3.3.4 — parallel request limits
│   │   ├── 3.3.5 — memory pressure
│   │   └── 3.3.6 — load test
│   │
│   ├── Lesson 3.4 — Model import
│   │   ├── 3.4.1 — Supported GGUF import
│   │   ├── 3.4.2 — compatible architecture
│   │   ├── 3.4.3 — Modelfile FROM path
│   │   ├── 3.4.4 — license check
│   │   ├── 3.4.5 — create local model
│   │   └── 3.4.6 — validation
│   │
│   └── Lesson 3.5 — Secure local service
│       ├── 3.5.1 — Bind address
│       ├── 3.5.2 — network exposure
│       ├── 3.5.3 — reverse proxy authentication
│       ├── 3.5.4 — private data
│       ├── 3.5.5 — request limits
│       └── 3.5.6 — test restricted access
│
└── 04. Applied workflows
    │
    ├── Lesson 4.1 — Python client
    │   ├── 4.1.1 — Install client
    │   ├── 4.1.2 — local host configuration
    │   ├── 4.1.3 — chat call
    │   ├── 4.1.4 — generate call
    │   ├── 4.1.5 — embedding call
    │   └── 4.1.6 — exception handling
    │
    ├── Lesson 4.2 — OpenAI-compatible API
    │   ├── 4.2.1 — Compatibility endpoint
    │   ├── 4.2.2 — client base URL
    │   ├── 4.2.3 — supported operations
    │   ├── 4.2.4 — unsupported options
    │   ├── 4.2.5 — response differences
    │   └── 4.2.6 — parity test
    │
    ├── Lesson 4.3 — Local RAG project
    │   ├── 4.3.1 — Read documents
    │   ├── 4.3.2 — embedding index
    │   ├── 4.3.3 — similarity search
    │   ├── 4.3.4 — context assembly
    │   ├── 4.3.5 — answer generation
    │   └── 4.3.6 — citation inspection
    │
    ├── Lesson 4.4 — Local agent project
    │   ├── 4.4.1 — Choose tool-capable model
    │   ├── 4.4.2 — register read-only tools
    │   ├── 4.4.3 — validate arguments
    │   ├── 4.4.4 — tool loop
    │   ├── 4.4.5 — iteration cap
    │   └── 4.4.6 — test refusal
    │
    └── Lesson 4.5 — Offline inference service
        ├── 4.5.1 — Pinned models
        ├── 4.5.2 — local startup
        ├── 4.5.3 — request schema
        ├── 4.5.4 — batching and timeout
        ├── 4.5.5 — resource monitoring
        └── 4.5.6 — restart smoke test
```
