# LangGraph — Mini Syllabus

**AST-style hierarchical knowledge tree | Implementation-focused | Beginner → Applied**

- **Category:** Agentic AI
- **Sections:** 2
- **Lessons:** 10
- **Sublessons:** 60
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
| **Total** | **10** |

## Sections 01 and 02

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
```

[Full LangGraph syllabus](https://github.com/sabareeshrao/AST-Syllabus/blob/f9a2e9ce47e3520fc1921347484ff2396aaf046b/Frameworks%2C%20Libraries%20%26%20Developer%20Tools/AST%20Syllabus/LangGraph.md)
