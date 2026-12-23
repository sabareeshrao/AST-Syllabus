# Microsoft Agent Framework — Mini Syllabus

**AST-style hierarchical knowledge tree | Implementation-focused | Beginner → Applied**

- **Category:** AI Agents
- **Sections:** 2
- **Lessons:** 10
- **Sublessons:** 60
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
| **Total** | **10** |

## Sections 01 and 02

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
```

[Full Microsoft Agent Framework syllabus](https://github.com/sabareeshrao/AST-Syllabus/blob/f9a2e9ce47e3520fc1921347484ff2396aaf046b/Frameworks%2C%20Libraries%20%26%20Developer%20Tools/AST%20Syllabus/Microsoft%20Agent%20Framework.md)
