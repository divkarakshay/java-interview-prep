# Java Interview Prep — Workspace Guide

**Goal:** 4 YOE Java 8 developer → Senior/Mid-Senior Java Spring Boot Microservices Developer.
**Method:** Basics-first, two-phase study. Start with Module 0, skim the beginner note for a topic, then run `Teach <ID>` for the deep layer.

## Start Here

1. [`module-0-foundations/notes/0.0-java-foundations.md`](module-0-foundations/notes/0.0-java-foundations.md) — if any Java fundamental feels shaky, begin here.
2. [`00-MASTER-ROADMAP.md`](00-MASTER-ROADMAP.md) — full sequential curriculum (Module 0 → 6) with `[Cross-Links]` on every micro-topic.
3. [`mindmaps/markmap-java-roadmap.html`](mindmaps/markmap-java-roadmap.html) — interactive, zoomable mind map with in-page PNG/JPG/SVG export.
4. Say `Teach <Topic ID>` (e.g. `Teach 1.7`) for the full deep-dive session.

## Two-Phase Notes (basics first)

| Phase | File pattern | Purpose |
| --- | --- | --- |
| Beginner overview | `module-X-*/notes/<id>-<slug>-basics.md` | Plain-language "what/why" + tiny example. Pre-generated for every topic ID. |
| Deep dive | `module-X-*/notes/<id>-<slug>.md` | `Teach <ID>` output: internals, production code, trade-off tables, traps, diagrams. |

Every deep note is ordered: **Basics First → Deep Layer → Cross-Module Correlations → 4-YOE Traps**.

**Beginner pass complete:** 31 `*-basics.md` overviews (topics 1.1–6.4) plus the 0.0 foundations primer. Skim the basics note first; say `Teach <ID>` when you want the full deep layer.

## Folder Structure

```text
java-interview-prep/
├── 00-MASTER-ROADMAP.md
├── README.md
├── AGENTS.md
├── mindmaps/markmap-java-roadmap.html
├── module-0-foundations/{notes,flashcards}/
├── module-1-core-java-modern-java/{notes,flashcards}/
├── module-2-spring-core-boot-3/{notes,flashcards}/
├── module-3-databases-persistence-caching/{notes,flashcards}/
├── module-4-microservices-distributed-systems/{notes,flashcards}/
├── module-5-software-architecture-system-design/{notes,flashcards}/
└── module-6-ai-enablement-java/{notes,flashcards}/
```

## Teaching Protocol (runs on `Teach <Topic ID>`)

1. **Note** in the matching module folder: Basics First → Deep Layer → two Mermaid diagrams (mechanics + system correlation) → comparison tables → cross-module correlations → 4-YOE traps.
2. **Roadmap:** mark `[x] Studied`, append newly discovered `[Cross-Links]`.
3. **Mind map:** regenerate via the `markmap` MCP tool.
4. **Flashcards:** 5–8 Anki cards in `module-X-*/flashcards/module-X-cards.md`, beginners first.
5. **Readiness check:** one tough scenario question before moving on.

## Topic ID Index

| Module | Topic IDs | Focus |
| --- | --- | --- |
| 0 — Foundations | 0.0 | Java syntax, OOP, generics, collections, exceptions, threads — the basics |
| 1 — Core Java & Modern Java | 1.1–1.7 | Java 8 → 11 → 17 → 21 LTS, JVM, concurrency |
| 2 — Spring Core & Boot 3 | 2.1–2.6 | IoC, auto-config, AOP, web, Security 6, testing/observability |
| 3 — Databases & Caching | 3.1–3.5 | SQL internals, locking, Hibernate, HikariCP, Redis |
| 4 — Microservices | 4.1–4.5 | Decomposition, sync/async comms, outbox/Saga, resilience |
| 5 — Architecture & System Design | 5.1–5.4 | SOLID, patterns, scaling/CAP, 4-YOE case studies |
| 6 — AI Enablement | 6.1–6.4 | Agents, skills, Spring AI, RAG & tool calling |

## MCP Setup (global)

- npm package `@jinzcdev/markmap-mcp-server`, installed globally; registered in `~/.config/opencode/opencode.jsonc` as `mcp.servers.markmap`.
- Output dir: `.../java-interview-prep/mindmaps`; `opencode mcp list` → `✓ markmap connected`.
- Code Mode tools: `tools.markmap.markdown_to_mindmap`, `list_mindmaps`, `get_mindmap`, `cleanup_mindmaps`.
