# junk-liberty-skills

General-purpose skills I run every day, for any agent that reads skill files: Claude Code, Codex, and others. They are not tied to sales or marketing work. My GTM skills live in [gtm-run-skills](https://github.com/jnkliberty/gtm-run-skills).

## The shelf

| Skill | What it does |
| --- | --- |
| [`orient`](./orient) | Turns a multi-topic braindump into a confirmed frame before any work starts |
| [`radical-candor`](./radical-candor) | A simplicity and candor audit for a project, feature, architecture, or strategy |

Every folder has a `SKILL.md` that your agent loads on its own once the folder sits in its skills folder. `radical-candor` also carries a `references/` folder it reads during an audit. Nothing here depends on anything outside its own folder.

## Install

Clone the repo, then copy a skill folder into your agent's skills folder:

- **Claude Code:** `~/.claude/skills/` ([docs](https://code.claude.com/docs/en/skills))
- **Codex:** `~/.agents/skills/` ([docs](https://developers.openai.com/codex/skills))
- **Any other agent:** point the agent at the folder's `SKILL.md`.

For example, to install `orient`:

```bash
git clone https://github.com/jnkliberty/junk-liberty-skills

# Claude Code
mkdir -p ~/.claude/skills && cp -r junk-liberty-skills/orient ~/.claude/skills/

# Codex
mkdir -p ~/.agents/skills && cp -r junk-liberty-skills/orient ~/.agents/skills/
```

---

## orient

I start most sessions by talking, not typing. Voice-to-text, half-formed, six things at once.

> "ok so today i wanna get back into the dashboard, the attribution thing, and also i keep meaning to close out that flag, oh and at some point the invoice table but that's not really today honestly"

Left alone, the agent grabs sentence three and starts building. Wrong thing. Full speed.

`orient` catches the dump before work starts. It mirrors the goals, concrete steps, parked ideas, and open questions. Then it stops. Nothing runs until I say `go`.

That's the whole move. Reflect before you sprint.

It's an alignment step, not an execution step. It stops a confident agent from sprinting three files deep on a misread voice note.

```
Goals (1 to 3)
  1. Marketing-metrics dashboard - finish the attribution view
  2. RLS flag - close it out

Steps
  #1 finish the attribution view
     - wire the funnel chart to live data
     - verify the attribution query returns accurate numbers

Not today
  - Invoice table ("not really today")

Open questions
  - #1: "half wired" - is the funnel chart rendering at all, or stubbed?

  go -> lock this frame and start
  ...or reply in plain words to adjust, answer questions, "look again", or "break goal N down".
```

The menu is one word: `go`. Plain words do the rest: corrections, "look again," and "break goal N down" work without special syntax. Most real replies were free text anyway.

`grill <#>` appears only when a goal is a one-way door done now (a live send, money, secrets, going public, a binding commitment), a design-shaped build with several unmade design decisions, or a concrete standalone net-new product, offer, or greenfield system. Before opening design questions on new or high-stakes ideas, `grill <#>` runs a short Round 0: it checks local files (never market research), states the verb-first outcome and the strongest case to kill or shrink the idea, puts a higher-outcome version beside the lean version as an explicit choice, names 1 to 2 practitioner standards, and locks an external verification check. Then it interviews you in rounds until open decisions are settled.

### What's actually inside

The skill runs in two stages.

**Gate: mirror or skip.** Most messages should not get a frame. `orient` skips a single scoped task (even a long, rambling one), a bug fix, an edit or feature addition to an existing repo, a how-to question, a question about what a tool you already have could do, a pasted log, agent-to-agent traffic, and ordinary mid-session replies. It mirrors on a multi-goal dump, a mid-session pivot to new work, an explicit `/orient`, shapeless ideation, a concrete standalone net-new product or greenfield build, or a one-way door, even when the one-way door or greenfield build is the only task.

**Frame: parse, render, stop.** The parse rules do the work:

- **Asks vs hedges.** Commitment verbs ("i want", "can you", "fix") become goals. Hedges ("at some point", "eventually", "i wonder") park in Not today. Building a hedge is the most expensive misread available.
- **Discuss vs build.** "Let's talk about X" frames X as a discussion. The build parks until you ask for it.
- **Repetition outranks position.** The topic that comes back twice is the real priority, even phrased as an aside.
- **No invented questions.** Open questions appear only for a real blocker, with the vague phrase quoted ("make the dashboard not suck"). A clear dump gets no questions.
- **Empty sections disappear.** The frame stays under 20 lines, and `Steps` renders only for goals with 2+ actions.
- **Expert terms, only where they help.** When you describe a known concept in casual words ("wait a little longer each retry"), the goal keeps your words and gets one `SME:` line with the real term ("exponential backoff"). A word with two technical meanings ("merge") becomes an open question with both options.
- **Shapeless ideas get a conversation, not a plan.** If you don't know yet whether the idea is a product or a lead magnet, the frame says `(unclear)` and offers to talk it through.

I tested the rules on 25 held-out prompts plus 7 boundary cases (96 runs across Claude Code, Codex, and Antigravity). False triggers on prompts that should skip fell from 10 of 42 to 0 of 42, it caught 21 of 21 multi-topic dumps and 12 of 12 high-stakes `grill` cases, and it passed 3 of 3 on both a standalone greenfield build and a `"build a new"` feature addition on an existing dashboard.

### What's in the folder

| File          | What it is                                                         |
| ------------- | ------------------------------------------------------------------ |
| `SKILL.md`    | The whole skill: the Gate, the Frame, and what to do on each reply |
| `EXAMPLES.md` | Worked few-shots in real dictation voice, plus anti-examples       |

### Install and trigger it

Copy the `orient` folder into your agent's skills folder (steps in [Install](#install)).

Trigger it by dictating a messy multi-topic braindump. To call it by name, type `/orient <your dump>` in Claude Code or `$orient <your dump>` in Codex.

`orient` needs nothing outside its folder. In my own setup, a one-paragraph version of the Gate also sits in my global agent instructions, so every agent applies it even before the skill loads.

---

## radical-candor

An audit for anything being built: code, architecture, UX, strategy, or messaging. It reads the project first, then runs seven layers (purpose, bloat, cognitive load, incentives, earned complexity, focus, and a 30 to 50% subtraction exercise). The output is a ranked list of bloat signals and simplification levers, then a phased plan of yes-or-no decisions, each with a rollback. Trigger it with "candor", "simplify", or "is this overengineered".

---

## License

MIT. Take it, fork it, bend it to your own voice. See [LICENSE](./LICENSE).
