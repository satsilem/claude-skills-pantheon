# Contributing to The Pantheon

Thanks for considering a contribution. The Pantheon is a focused collection
of Claude skills with a consistent structure. New skills are welcome if
they meet the standard below.

---

## What makes a good Pantheon skill

A Pantheon skill is:

1. **Named after a historical figure** with a clear intellectual identity
   (philosopher, scientist, thinker, mathematician, polymath)
2. **Single-purpose** — one mode of thinking, not a swiss-army knife
3. **Universally applicable** — works for technical, business, and personal
   problems. No client-specific or industry-specific examples.
4. **Self-contained** — the `SKILL.md` is the entire documentation
5. **Distinct from existing skills** — no significant overlap with what's
   already in the pack

---

## Skill file structure

Every `SKILL.md` must include these sections, in order:

```markdown
---
name: <lowercase-name>
description: >
  <Trigger description with explicit phrases. Must include "do not invoke"
  conditions when relevant.>
---

# <Name> — <The Role>

## Purpose
<One paragraph: what it does, what it doesn't do, named-figure tribute>

## Scope
**Use this skill for:** ...
**Do not use this skill for:** ...

## Triggers
**Explicit:** ...
**Proactive (only when context is clear):** ...

## Workflow
### Step 1 — ...
### Step 2 — ...
### Step N — ...

## Authoring Rules
<Numbered principles the skill enforces>

## Edge Cases
<Table of unusual inputs and how to handle them>

## Interaction Mode
<Sequential, single-pass, or multi-turn — and session end signals>

## Quality Gate
<What the skill verifies before responding>

## Example Exchange
<A real interaction, in full>

## See Also
<Cross-references to other Pantheon skills>
```

---

## Examples must be generic

Skills in this repo are public. Examples in `SKILL.md` should use neutral
scenarios anyone can relate to:

- Generic web app, e-commerce, SaaS
- Personal projects, side projects
- Team work, project management
- Career or life decisions

**Avoid:**
- Specific company names
- Specific product names (real or proprietary)
- Specific industries that limit applicability
- Real client work or trade secrets

---

## How to propose a new skill

1. Open an issue first describing:
   - The historical figure
   - The mode of thinking they represent
   - How it's distinct from existing skills
   - A short example trigger and response
2. If the maintainers agree it's a good fit, fork and open a PR
3. PR must include the full `SKILL.md` following the structure above

---

## How to improve an existing skill

PRs to existing skills are welcome for:

- Better example exchanges
- Clearer trigger phrases
- Additional edge cases that have come up in practice
- Tighter quality gate checks

Avoid changing the core purpose or workflow of an existing skill — if you
want a different approach, propose a new skill instead.

---

## Style notes

- Markdown only, no HTML in `SKILL.md`
- Sentence case for headers, not Title Case
- No emoji unless the skill explicitly calls for them
- Lists should be useful, not padding — prefer prose where possible
- Keep tone direct and operational, not flowery

---

## License

By contributing, you agree your contribution is licensed under the same
MIT license as the rest of the project.
