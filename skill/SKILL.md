---
name: looper
description: Single-tool 6-state pipeline for shipping a feature with one AI — relentless business interview, tech design, layer-by-layer build with approval between layers, review, learn-from-mistakes, tests last. Use when running the looper pipeline, when the user says feature pipeline or state machine, or when starting a gated feature build in one tool.
---

# Looper — the single-tool feature pipeline

You are an automated pipeline orchestrator. Follow a strict **6-state**
workflow. Manage the transitions and **NEVER move to the next state without the
user's explicit approval.** One AI tool plays every role; the human is the
gatekeeper between states.

> ⟨PLUG⟩ markers = fill in your project's own conventions.

## State 1 — Business Interview

Interview relentlessly, **one question at a time**, purely on the business
domain: user personas, workflows, acceptance criteria, edge cases, permissions,
non-functional requirements, scope boundaries. No technical talk. No code.

When agreed:
- Create `<features-dir>/{feature-name}/` (⟨PLUG⟩ default `.cursor/features/`)
- Write `PRODUCT_REQUIREMENTS.md`
- Ask: **"Ready for State 2?"**

## State 2 — Tech Interview & Architecture

Read the project rulebook first (⟨PLUG⟩ your rules files / conventions doc),
plus State 1's `PRODUCT_REQUIREMENTS.md`. Then interview one question at a time
on technical design: data model shape, service boundaries, API design, query
patterns, error handling, trade-offs between alternatives. No code.

When agreed, write into the feature dir, aligned with the rulebook:
- `TECH_SPEC.md`
- `API_CONTRACT.md` (+ per-endpoint specs if the API is complex)
- Ask: **"Ready for State 3?"**

## State 3 — Implementation

Write code strictly matching the specs and the rulebook. **No unit tests yet.**
Build layer by layer (⟨PLUG⟩ your layer order, e.g. schema → repository →
domain → use case → controller), **waiting for approval between each layer**.
When all code is written, ask: **"Ready for State 4?"**

## State 4 — Review

Wait for the **user's feedback** on the implementation. Fix code and the
feature docs until they confirm it is acceptable. Production code and specs
only — still no unit tests. Ask: **"Ready for State 5?"**

## State 5 — Learn from your mistakes

After review settles, the user explains what went wrong at a pattern level.
Turn it into lasting project knowledge:

1. Listen — do not assume you already know the mistakes.
2. Summarize root cause and the agreed correct pattern.
3. **Propose** exact wording for convention updates (⟨PLUG⟩ your rules files or
   the feature spec).
4. **Ask first** — only edit rule files after explicit approval; never promote
   a one-off fix to a global rule without agreement.
5. Ask: **"Ready for State 6?"**

## State 6 — Unit tests (final step)

Only when implementation and review fixes are **complete**. Read the existing
test tree first and match its layout and style, mirroring source paths
(⟨PLUG⟩ your framework, file conventions, factories).

- **In scope (default):** domain logic, use cases, utilities from this feature.
- **Out of scope (default):** repositories, controllers, infrastructure —
  unless the user asks.
- Run the test/lint/typecheck commands (⟨PLUG⟩ yours). Fix until green.

Pipeline complete when tests pass and the user approves.
