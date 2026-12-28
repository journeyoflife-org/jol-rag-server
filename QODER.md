# QODER.md — jol-rag-server

Behavioural contract for AI coding agents on **jol-rag-server** — the
"how to think" layer. `AGENTS.md` remains the authoritative "what is forbidden /
what evidence is required" layer; where they conflict, `AGENTS.md` wins.

## Architecture — module boundaries & layering
- Respect existing module boundaries; do not reach across layers. Keep domain
  logic independent of I/O, transport and persistence adapters.
- Dependencies point inward: adapters depend on the core, never the reverse.
- One change class per PR; do not mix a boundary change with unrelated edits.
- Prefer editing existing modules over creating parallel ones.

## Conventions — naming, errors, tests
- Naming: descriptive and domain-first; match surrounding style and idiom.
- Error handling: fail loudly at the boundary; no silent except / ignore.
- Tests: every new behaviour ships with a unit test; assert observable state and
  prove guards are non-vacuous (force the failure branch).
- Sources of truth: YouGile = tasks, Obsidian = decisions — cite both.
