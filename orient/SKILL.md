---
name: orient
description: "Turn multi-topic braindumps, scope pivots, or '/orient' asks into 1-3 goals, parked items, and open questions, then stop for confirmation. Skip single scoped tasks except one-way doors."
---

# Orient: Gate -> Frame

Read `EXAMPLES.md` first for worked few-shots (multi-topic, single-task one-way door, design-shaped grill, shapeless ideation) and its anti-examples (when to skip).

Orient runs in two stages: decide whether to mirror (**Gate**), then render a compact frame and stop before editing files or running actions (**Frame**).

## Stage 1: Gate (mirror vs skip)

Evaluate **Mirror** triggers first when irreversible risk applies; otherwise default to **Skip** on single tasks and routine mid-session turns.

- **Mirror** when any of these 4 triggers holds:
  1. **One-way door (mirrors even on a single scoped task):** executing an irreversible external action now (sending live outbound messages, spending or moving money, pushing live pricing or payment links to production, exposing secrets, flipping a private repo to public or open-source visibility now, or making a binding client or public commitment). Checking feasibility ("if possible") or sharing a private repo with one named collaborator does not trigger `Flag` + `grill`, though a message with 2+ distinct goals still mirrors under trigger 3.
  2. **Design-shaped build:** a full redesign, visual overhaul, brand identity, or multi-part UI direction with 2+ interdependent unmade design decisions.
  3. **Multi-goal dump, unsettled multi-option scope, build-then-discuss split, or mid-session scope pivot/expansion:** 2+ distinct goals or projects (including mid-session turns that add a second distinct goal), an unsettled opener weighing competing approaches across tools (improve vs replace vs both), a build/ingest step followed by a discussion-only step, or pivoting away from the active mid-session task to new work.
  4. **Explicit orient ask or shapeless ideation:** the user asks to orient or align on goals (`/orient`, "align on goals"), or shares shapeless ideation with no concrete project or build shape yet (not even knowing whether it is a product, lead magnet, or community).
- **Skip and respond directly (do not mirror)** on:
  - **Single scoped tasks:** one task, bug fix, or UI/copy audit, even when long, dictated with filler, naming 2+ tools or skills for one job, or phrased as "investigate why X happens and then fix or disable it" (one root problem is one task).
  - **Single feature how-to, research, or code pastes:** one concrete feature feasibility or how-to question ("I want to add feature X, how would we build it?"), a factual or comparison question, or a pasted log, diff, or stack trace.
  - **Agent or tool traffic:** any `<agent-message>` block or subagent status report, even when it rambles or mentions high-stakes topics.
  - **Routine mid-session replies on the active thread:** answers to your questions, added constraints or preferences, approvals or drops on a proposed list, clarifications, small tweaks, or opinion asks ("do you agree?", "is X redundant?", "explain X") that stay inside the current single thread. Never render a fresh or updated Orient frame on ordinary mid-session replies.

## Stage 2: Frame (parse -> output -> stop)

1. **Asks vs hedges:** Commitment verbs ("I want", "can you", "fix") become goals. Hedges and deferrals ("at some point", "eventually", "we can do that later", "I wonder") go to **Not today** or **Open questions**, never to a goal.
2. **Discuss vs build:** Discuss verbs ("talk about", "discuss") frame a goal as discussion or proposals only; park actual edits or builds in **Not today** so execution never crosses the discuss boundary.
3. **Repetition outranks order:** A topic mentioned twice is the top priority even when raised mid-message.
4. **Omit `Open questions` by default:** Add an open question only for a genuine blocker or broken transcription that would cause wrong work if guessed, quoting the vague phrase verbatim ("not suck", "complete redesign", "fresh signals"). When goals, focus, and sequence are clear, omit `Open questions` completely; never cross-examine clear words or invent detail questions.
5. **Flag + `grill <#>`:** Emit `Flag` and recommend `grill <#>` only when a goal is an irreversible external action executed now (outbound send, money, secrets, public exposure, binding commitment) or a design-shaped build with 2+ interdependent unmade design decisions; quote the concrete tell inside `Flag`. Do not flag routine setup, research, feasibility checks, or reversible internal fixes.
6. **Shapeless ideation:** When the dump is shapeless ideation with no concrete build shape yet, emit `1. (unclear)` with open questions and replace the `go` footer with a talk-it-through prompt (see `EXAMPLES.md` Example 4).

### Output shape (the entire turn)

Keep the frame under 20 lines outside `Steps`, omit every empty section (never write `None`), and render `Steps` only for goals that bundle 2+ actions.

```
Goals (1 to 3)
  1. <goal> - <one-line outcome>

Steps (only for multi-step goals; omit for single-action goals)
  #1 <objective>
     - <atomic step>
     - <atomic step>

Not today (omit if empty)
  - <parked item with quoted cue>

Open questions (omit if empty)
  - <question quoting the vague phrase>

Flag (ONLY when a goal is a one-way door or design-shaped)
  - #<n>: <one-way door or design-shaped: quoted tell> -> recommend `grill <n>`

  go        -> lock this frame and start
  grill <#> -> (show ONLY when Flag fired above) interview on goal # before building or sending
  ...or reply in plain words to adjust, answer questions, "look again", or "break goal N down".
```

## On the user's reply

- **`go`** -> print `Frame locked.` and start work. Track active goals in the agent's own task checklist and flag scope drift before expanding.
- **Plain words (default path)** -> update only the changed part (apply corrections, re-scan on "look again", expand tasks on "break goal N down", or merge a new mid-session dump with `(new)` tags). If the user also says `go`, lock and start.
- **`grill <#>`** -> interview the user on goal # before building or sending: one question at a time, each with your recommended answer, until the open decisions are settled. For a goal that moves money, sends outbound, writes client data, or changes pricing, also send the locked plan to an independent reviewer before work starts.

## Changelog

- **2026-12-08**: Rebuilt as Gate -> Frame. One tool-agnostic `SKILL.md` replaces `SKILL.md` plus `PROTOCOL.md`. Tighter skip rules (investigate-then-fix, single feature how-to, agent traffic, routine mid-session replies). `Flag` + `grill` now fire only on irreversible external actions done now or on design-shaped builds. New `(unclear)` branch for shapeless ideation. The confirm menu is now `go`, plain words, and a contextual `grill <#>`; the `goalify`, `workflow`, and `blindspot` legs are gone. On a held-out set of 25 prompts, run 84 times across Claude Code, Codex, and Antigravity, false triggers on prompts that should skip fell from 10/42 (23.8%) to 1/42 (2.4%), with no missed mirrors.
- **2026-10-03**: Made the skill agent-neutral.
- Earlier changes are in the git history.
