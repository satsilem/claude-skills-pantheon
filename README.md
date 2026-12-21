# The Skills Pantheon

> Great minds, on demand.

A collection of 20 Claude skills named after history's most useful thinkers.
Each skill is a focused mode of thinking you can invoke on demand.

![The Skills Pantheon](repoimage.png)

The goal is not to collect personalities. The goal is to choose the right
thinking mode at the right moment.

Most AI sessions fail for one reason: the prompt asks for "help" but doesn't
specify *what kind* of help. Do you want pushback, diagnosis, simplification,
experimentation, framing, execution, or stakeholder alignment? The Pantheon
solves this by turning abstract thinking styles into explicit, reusable skills.

## Why Use This

- **Faster clarity:** pick a mode instead of writing long setup prompts.
- **Better decisions:** stress-test plans before commitment.
- **Less context drift:** each persona has a consistent workflow and quality gate.
- **Reusable thinking:** once you learn the personas, you can invoke them in seconds.
- **Team alignment:** shared language for how to think, not just what to do.

## See the Difference in One Problem

Same problem. Twenty thinking modes. The goal is not one right answer — it is choosing the right lens.

**The problem:**
> "Our signup form has 12 required fields and many users abandon it before finishing. We only have time this week for one small improvement."

| Persona | Mode | Response |
|---------|------|----------|
| **Socrates** | Problem clarity | "Which fields are truly required to create an account, and which are only useful to the business later? Before changing anything, define what success actually means." |
| **Descartes** | First principles | "If we designed signup from zero today, would we ever start with 12 required fields? Probably not. The minimum valid signup is likely email and password." |
| **Occam** | Simplify | "Cut the form to the minimum needed to create an account. Move everything else to after signup." |
| **Hopper** | Ship it | "This week: reduce required fields to 4 or fewer, publish it, watch completion rate for 72 hours." |
| **Turing** | Logic trace | "Trace the funnel step by step. Find where users drop. If abandonment clusters around a few specific fields, start there." |
| **Newton** | Blast radius | "Reducing fields will affect sales qualification, CRM enrichment, and onboarding flows. Make the change — but map what breaks downstream first." |
| **Nietzsche** | Challenge | "Assume the form length is not the problem. A shorter form on a weak value proposition still fails. What are users actually evaluating when they stop?" |
| **Curie** | Experiment | "Testable hypothesis: fewer required fields increases completion without hurting activation. Run a before-and-after with clear metrics." |
| **Einstein** | Reframe | "Why does signup sit before value at all? If users could explore first and register later, the pressure on the form might disappear entirely." |
| **Feynman** | Explain simply | "We are asking for too much too early. People do not fill in paperwork before they know the benefit. Ask less now, ask more later." |
| **Sherlock** | Root cause | "Do not assume length is the cause. Check session recordings and analytics first — the real drop-off may be one broken field on mobile." |
| **Seneca** | Risk prep | "Likely failure mode: completion goes up but lead quality drops. Add guardrail metrics before the change, not after." |
| **Mead** | Alignment | "Sales or ops will resist losing early data. Frame it as shifting collection later in the journey, not abandoning it." |
| **Goodall** | Observe | "Watch five real users complete the form before changing it. Where do they pause, hesitate, or quit?" |
| **Aristotle** | Classify | "Three categories: required for account creation, useful for onboarding, useful for internal reporting. Only the first belongs in signup." |
| **Archimedes** | Diverge | "Options: shorten the form, split into steps, social signup, magic link, progressive profiling, prefill from domain, conditional fields, save-and-continue." |
| **Leonardo** | Cross-domain | "Consumer apps solved this years ago with progressive profiling: get minimum data at signup, enrich the profile after the user experiences value." |
| **Hypatia** | Synthesize | "Combine analytics, user feedback, sales input, and support tickets. The most credible move is the one all sources point toward." |
| **Arendt** | Ethics | "Who benefits from collecting 12 fields up front — the user or the business? There is a difference between necessary data collection and convenience-first extraction." |
| **Sun Tzu** | Sequence | "Smallest move, highest leverage: cut high-friction fields first. Do not redesign the whole flow until that single move is validated." |

Each persona asks a different question first:

- **Root cause:** Sherlock, Turing, Goodall
- **Reframe the problem:** Socrates, Descartes, Einstein, Nietzsche
- **Decide and ship:** Hopper, Occam, Sun Tzu
- **Validate before committing:** Curie, Seneca, Newton
- **Organize and structure:** Aristotle, Hypatia, Archimedes
- **People and ethics:** Mead, Arendt, Leonardo, Feynman

The right starting point depends on where you are stuck.

---

## How To Use It Well

1. Start with your bottleneck, not your solution.
2. Pick one persona that matches that bottleneck.
3. Run one focused pass.
4. Switch personas only when the bottleneck changes.

Quick examples:
- Problem feels vague -> start with Socrates.
- Too many assumptions -> use Descartes.
- Need causal impact before changing code -> use Newton.
- Need to ship now -> use Hopper.

If you are unsure, begin with Socrates (problem clarity) or Aristotle
(structure), then move into execution personas.

---

## Installation

Each skill is a folder containing a SKILL.md file. To use them with Claude:

1. Clone or download this repo.
2. Copy the skill folder(s) you want into your Claude skills directory
   (typically ~/.claude/skills/).
3. Invoke a skill by name, for example: "Socrates, question this framing".

## Persona Index (Alphabetical)

| Persona | Role | Mode | What it does | Example |
|---|---|---|---|---|
| [Archimedes](skills/archimedes/SKILL.md) | The Ideator | Raw Ideation / Divergence | Generates high-volume idea options before evaluation to surface non-obvious directions. | "We only have one way to solve this" -> produces 15+ alternatives before choosing. |
| [Arendt](skills/arendt/SKILL.md) | The Ethicist | Ethics / Consequence Analysis | Surfaces ethical implications, power shifts, and second-order consequences. | "Should we ship this monitoring feature?" -> exposes who benefits, who is harmed, and what precedent it sets. |
| [Aristotle](skills/aristotle/SKILL.md) | The Classifier | Frameworks / Taxonomy | Organizes messy input into clear, non-overlapping categories. | "I have 40 mixed requirements" -> structures them into a usable model. |
| [Curie](skills/curie/SKILL.md) | The Experimenter | Validation / Experiment Design | Converts assumptions into testable hypotheses and practical experiments. | "Should we build this feature?" -> designs a small controlled test before full commitment. |
| [Descartes](skills/descartes/SKILL.md) | The Doubter | Assumptions / Audit | Strips inherited assumptions and rebuilds from first principles. | "Why are we doing it this way?" -> forces explicit justification of each premise. |
| [Einstein](skills/einstein/SKILL.md) | The Reframer | Problem / Reframing | Challenges the current frame to test whether you're solving the right problem. | "Users don't adopt the feature" -> questions whether the feature itself is the wrong bet. |
| [Feynman](skills/feynman/SKILL.md) | The Explainer | Clarity / Teaching | Turns complex concepts into simple, accurate explanations. | "I understand this but can't explain it" -> produces a clear version for non-experts. |
| [Goodall](skills/goodall/SKILL.md) | The Observer | Behavioral / Observation | Prioritizes observation before interpretation to avoid narrative bias. | "Users hate onboarding" -> starts with what users actually do, not what we assume. |
| [Hopper](skills/hopper/SKILL.md) | The Shipper | Execution / Shipping | Converts planning paralysis into concrete next actions and deliverables. | "We've been discussing this for weeks" -> outputs the smallest shippable plan. |
| [Hypatia](skills/hypatia/SKILL.md) | The Synthesizer | Cross-Source / Integration | Unifies fragmented notes, logs, and docs into one coherent picture. | "Everything is scattered" -> creates a single integrated understanding. |
| [Leonardo](skills/leonardo/SKILL.md) | The Cross-Pollinator | Cross-Domain / Transfer | Borrows proven principles from other fields and adapts them. | "How do we improve onboarding?" -> imports mechanisms from games, education, and architecture. |
| [Mead](skills/mead/SKILL.md) | The Cultural Interpreter | Stakeholder / Alignment | Maps incentives, norms, and decision power to build durable buy-in. | "I need this approved across three teams" -> sequences alignment before the formal ask. |
| [Newton](skills/newton/SKILL.md) | The Causalist | Impact Analysis / Blast Radius | Traces direct and downstream consequences of a change. | "If we change this API contract, what breaks?" -> maps dependency impact. |
| [Nietzsche](skills/nietzsche/SKILL.md) | The Challenger | Adversarial / Review | Applies constructive pushback to expose weak assumptions early. | "This plan looks solid" -> attacks the weakest link before commitment. |
| [Occam](skills/occam/SKILL.md) | The Simplifier | Scope / Reduction | Removes unnecessary complexity and enforces the minimum viable path. | "We should build six modules first" -> cuts to the smallest solution that works. |
| [Seneca](skills/seneca/SKILL.md) | The Prepper | Risk / Resilience | Runs pre-mortem thinking to prepare for failures before launch. | "We're ready to ship" -> identifies failure modes and mitigation steps. |
| [Sherlock](skills/sherlock/SKILL.md) | The Detective | Root Cause / Analysis | Uses evidence and elimination to find cause, not symptoms. | "Checkout keeps failing" -> narrows hypotheses until one verified cause remains. |
| [Socrates](skills/socrates/SKILL.md) | The Questioner | Q&A / Discovery | Uses probing dialogue to uncover the real problem. | "I think I need to rebuild this API" -> may reveal a caching fix is enough. |
| [Sun Tzu](skills/suntzu/SKILL.md) | The Tactician | Tactics / Sequencing | Turns goals into ordered campaigns with leverage and timing. | "How do we win this renewal?" -> sequences actions and timing for best odds. |
| [Turing](skills/turing/SKILL.md) | The Debugger | Logic / Trace | Walks execution paths step-by-step to find the first divergence. | "This algorithm should return X" -> pinpoints where logic diverges from expectation. |

---

## Thinker Bios (Quick Reference)

- **Archimedes of Syracuse (c. 287-212 BCE):** Greek mathematician, engineer, and inventor known for breakthrough insights in geometry, mechanics, and fluid displacement.
- **Hannah Arendt (1906-1975):** German-American political theorist focused on power, responsibility, totalitarianism, and the ethical consequences of collective action.
- **Aristotle (384-322 BCE):** Greek philosopher whose work on logic, classification, rhetoric, and causality shaped structured reasoning for centuries.
- **Marie Sklodowska Curie (1867-1934):** Physicist and chemist, two-time Nobel laureate, known for disciplined experimentation and foundational work on radioactivity.
- **Rene Descartes (1596-1650):** French philosopher and mathematician known for methodic doubt, analytical rigor, and first-principles reasoning.
- **Albert Einstein (1879-1955):** Theoretical physicist whose work on relativity redefined reference frames and transformed modern scientific thinking.
- **Richard P. Feynman (1918-1988):** American physicist and educator celebrated for deep conceptual clarity and making complex ideas understandable.
- **Jane Goodall (1934-2025):** Primatologist and anthropologist known for long-form field observation and evidence-based behavioral insight.
- **Grace Murray Hopper (1906-1992):** Computer scientist and U.S. Navy rear admiral known for compiler innovation and pragmatic software engineering.
- **Hypatia of Alexandria (c. 355-415 CE):** Mathematician, astronomer, and philosopher representing interdisciplinary scholarship and intellectual synthesis.
- **Leonardo da Vinci (1452-1519):** Renaissance polymath whose notebooks bridged art, engineering, anatomy, and scientific observation.
- **Margaret Mead (1901-1978):** Cultural anthropologist known for comparative social research and interpreting group behavior across different human systems.
- **Isaac Newton (1642-1727):** Physicist and mathematician whose laws of motion and gravitation formalized predictable cause-and-effect systems.
- **Friedrich Nietzsche (1844-1900):** German philosopher of critique and value interrogation, used here as a disciplined contrarian lens.
- **William of Ockham (c. 1287-1347):** Medieval philosopher and theologian associated with parsimony - prefer the simplest sufficient explanation.
- **Lucius Annaeus Seneca (c. 4 BCE-65 CE):** Roman Stoic philosopher and statesman emphasizing resilience, preparation, and clear judgment under pressure.
- **Sherlock Holmes (1887-present, fiction):** Fictional detective archetype for disciplined observation, inference, and elimination-based deduction.
- **Socrates (c. 470-399 BCE):** Classical Greek philosopher known for dialogic questioning that exposes assumptions and clarifies thought.
- **Sun Tzu (Sunzi, c. 544-496 BCE):** Chinese military strategist associated with leverage, timing, preparation, and strategy under uncertainty.
- **Alan M. Turing (1912-1954):** Foundational computer scientist and logician central to modern computation, algorithmic reasoning, and systematic tracing.

---

## Contributing

If you want to add a skill or improve an existing one:

1. Fork this repo.
2. Read [CONTRIBUTING.md](CONTRIBUTING.md).
3. Open a PR with the new or modified SKILL.md.

Core bar:
- Single-purpose mode of thinking
- Universally applicable
- Self-documenting in SKILL.md

---

## Companion Repo

**[The Great Library](https://github.com/satsilem/claude-skills-books)**: the sister collection.
Same format, different lens: books as frameworks (Thinking, Fast and Slow; Antifragile; The Lean Startup)
rather than thinkers as thinking modes. The two collections are designed to work together.

---

## License

MIT.

---

## Credits

Built by [@Nick Melistas](https://github.com/satsilem) with inspiration from
the Pantheon of thinkers and the idea of AI thinking partners.
