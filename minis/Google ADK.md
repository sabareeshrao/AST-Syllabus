# Google ADK — Mini Syllabus

**AST-style hierarchical knowledge tree | Implementation-focused | Beginner → Applied**

- **Category:** AI Agents
- **Sections:** 2
- **Lessons:** 10
- **Sublessons:** 60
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
| **Total** | **10** |

## Sections 01 and 02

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
```

[Full Google ADK syllabus](https://github.com/sabareeshrao/AST-Syllabus/blob/f9a2e9ce47e3520fc1921347484ff2396aaf046b/Frameworks%2C%20Libraries%20%26%20Developer%20Tools/AST%20Syllabus/Google%20ADK.md)
