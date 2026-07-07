# Looper

**A 6-state pipeline for shipping features with one AI tool.** The human is the
gatekeeper: the AI interviews, designs, builds layer-by-layer, absorbs review,
learns, and tests — but never crosses a state line without your explicit
approval.

Most AI coding sessions blur design, implementation, and review into one long
improvisation. Looper separates them into gated states, so decisions get made
before code exists, and mistakes become conventions instead of repeat offenses.

```
 1 Business      2 Tech          3 Implement       4 Review
   interview  ▶    interview  ▶    layer-by-layer ▶  fix until
   (no tech)       (no code)       (no tests)        accepted
                                                        │
              6 Unit tests   ◀  5 Learn from mistakes ◀─┘
                (final step)      → your rules
```

## The six states

| State | What happens | Exit gate |
|---|---|---|
| 1 · Business interview | One question at a time — personas, workflows, edge cases, scope. No tech talk. | You approve → `PRODUCT_REQUIREMENTS.md` |
| 2 · Tech interview | Reads your rulebook, then designs — data shapes, boundaries, APIs, trade-offs. No code. | You approve → `TECH_SPEC.md` + `API_CONTRACT.md` |
| 3 · Implementation | Code strictly to spec, layer by layer, **approval between each layer**. No tests yet. | All layers approved |
| 4 · Review | Your feedback, applied until you accept. | You accept |
| 5 · Learn | Your pattern-level critique becomes proposed convention updates — applied only with your OK. | Rules updated (or not) |
| 6 · Unit tests | Last, once the code has stopped moving — matching your existing test conventions. | Green + your approval |

Two deliberate opinions: **interviews before any code** (the cheapest place to
change your mind), and **tests last** (written once against code that review has
already stopped reshaping — write them earlier if your team prefers TDD; the
gates don't care).

## Install

```sh
cp -r skill  <your-repo>/.claude/skills/looper     # Claude Code
# or          <your-repo>/.cursor/skills/looper     # Cursor
```

Open the copied `skill/SKILL.md` and fill every `⟨PLUG⟩` slot: your features
dir, your rulebook, your layer order, your test conventions. Then tell your
tool *"use the looper skill"* and start State 1.

## When you outgrow it

Looper runs everything in one tool — one context window, one token budget. When
features get big enough that the context dies before the feature does, or the
strong-model bill hurts, see **[hybrid-looper](https://github.com/kt-tnbns/hybrid-looper)**:
the same philosophy split across two tools — a strong model that designs and
names everything, a cheap model that types it — with contract docs, a
persistence gate, and on-disk state carrying the work between them. Looper's
State 5 became its learning loop; the approval gates became tracker phase gates.

## License

MIT — see [LICENSE](LICENSE).
