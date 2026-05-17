---
Title: Repository Knowledge Systems for Agents
Topic: ai-engineering
Updated: 2026-04-24
Sources: OpenAI / Ryan Lopopolo 2026
Raw: [Harness engineering: leveraging Codex in an agent-first world](../../raw/ai-engineering/2026-02-11-harness-engineering-leveraging-codex-in-an-agent-first-world.md)
---

# Repository Knowledge Systems for Agents

## Summary

A repository knowledge system treats structured in-repository documentation as the agent-readable system of record. The key pattern in OpenAI's harness-engineering post is to give agents a map to deeper sources of truth, rather than loading a single large instruction manual into context.

## Key Points

- OpenAI reports that a single large `AGENTS.md` failed because it consumed context, made every rule seem equally important, rotted quickly, and was hard to verify mechanically.
- The replacement pattern used a short `AGENTS.md` as a table of contents that pointed to a structured `docs/` directory.
- Design documentation, architecture maps, package layering, quality grades, active plans, completed plans, and technical debt were versioned and co-located in the repository.
- Documentation quality was enforced with linters and CI jobs that checked freshness, structure, and cross-links.
- Plans were treated as first-class artifacts: lightweight ephemeral plans for small work, and checked-in execution plans with progress and decision logs for complex work.
- Human taste and recurring decisions were captured as documentation or promoted into tooling when documentation alone was insufficient.

## Evidence

- The source says context management was one of the biggest challenges in making agents effective at large and complex tasks.
- It frames `AGENTS.md` as a table of contents, not an encyclopedia.
- It describes recurring doc-gardening agents that scan for stale or obsolete documentation and open fix-up pull requests.
- It ties repository legibility to agent performance: the system is optimized so Codex can reason about the business domain from the repository itself.

## Conflicts And Caveats

- The post describes OpenAI's internal repository design rather than a general standard for all agentic software projects.
- More documentation is not automatically better; the source argues for structured, verifiable, cross-linked knowledge rather than an ever-growing instruction file.

## See Also

- [Harness Engineering](harness-engineering.md)
