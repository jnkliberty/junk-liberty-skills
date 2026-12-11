---
name: orient
description: "Turn multi-topic braindumps, scope pivots, or '/orient' asks into 1-3 goals (with optional SME term lines), parked items, and open questions, then stop for confirmation. Skip single scoped tasks except one-way doors and net-new greenfield builds."
---

# Orient: Gate -> Frame

Read `EXAMPLES.md` first for worked few-shots (multi-topic, single-task one-way door, design-shaped grill, shapeless ideation, SME translation, single-task greenfield build) and its anti-examples (when to skip).

Orient runs in two stages: decide whether to mirror (**Gate**), then render a compact frame and stop before editing files or running actions (**Frame**).

## Stage 1: Gate (mirror vs skip)

Check the whole message for **Mirror** triggers before **Skip**. Even after an acknowledgement, a second project or a new independent goal changes the scope. An ordinary reply about the same goal stays in **Skip**.

- **Mirror** when any of these 5 triggers holds:
  1. **One-way door (mirrors even on a single scoped task):** executing an irreversible external action now (sending live outbound messages, spending or moving money, pushing live pricing or payment links to production, exposing secrets, flipping a private repo to public or open-source visibility now, or making a binding client or public commitment). Checking feasibility ("if possible") or sharing a private repo with one named collaborator does not trigger `Flag` + `grill`, though a message with 2+ distinct goals still mirrors under trigger 4.
  2. **Design-shaped build:** a full redesign, visual overhaul, brand identity, or multi-part UI direction with 2+ interdependent unmade design decisions.
  3. **Net-new product, offer, or greenfield system (mirrors even on a single scoped task):** pitching a concrete brand-new standalone product, public tool, lead magnet, commercial offer, or greenfield system built from scratch where none exists yet. Do not trigger this on bug fixes, audits, research, configuration tweaks, or adding a feature, script, or edit to an existing repo, dashboard, or workflow.
  4. **Multi-goal dump, unsettled multi-option scope, build-then-discuss split, or mid-session scope pivot/expansion:** 2+ distinct goals or projects (including mid-session turns that add a second distinct goal), an unsettled opener weighing competing approaches across tools (improve vs replace vs both), a build/ingest step followed by a discussion-only step, or pivoting away from the active mid-session task to new work.
  5. **Explicit orient ask or shapeless ideation:** the user asks to orient or align on goals (`/orient`, "align on goals"), or shares shapeless ideation about a new project, product, or offer with no concrete build shape yet (not even knowing whether it is a product, lead magnet, or community).
- **Skip and respond directly (do not mirror)** on:
  - **Single scoped tasks:** one task, bug fix, UI/copy audit, or edit/feature addition on an existing repo or workflow, even when long, dictated with filler, naming 2+ tools or skills for one job, or phrased as "investigate why X happens and then fix or disable it" (one root problem is one task; only trigger 1 one-way doors and trigger 3 net-new greenfield builds mirror as single tasks).
  - **Single feature how-to, research, capability questions, or code pastes:** one concrete feature feasibility or how-to question ("I want to add feature X, how would we build it?"), a factual or comparison question, one open question about what a tool, plan, subscription, or credit the user already has could do for their work (answer it directly with concrete options), or a pasted log, diff, or stack trace.
  - **Agent or tool traffic:** any `<agent-message>` block or subagent status report, even when it rambles or mentions high-stakes topics.
  - **Routine mid-session replies on the active thread:** answers to your questions, added constraints or preferences, approvals or drops on a proposed list, clarifications, small tweaks, or opinion asks ("do you agree?", "is X redundant?", "explain X") that stay inside the current single thread. Never render a fresh or updated Orient frame on ordinary mid-session replies.

## Stage 2: Frame (parse -> output -> stop)

1. **Asks vs hedges:** Commitment verbs ("I want", "can you", "fix") become goals. Hedges and deferrals ("at some point", "eventually", "we can do that later", "I wonder") go to **Not today** or **Open questions**, never to a goal.
2. **Discuss vs build:** Discuss verbs ("talk about", "discuss") frame a goal as discussion or proposals only; park actual edits or builds in **Not today** so execution never crosses the discuss boundary.
3. **Repetition outranks order:** A topic mentioned twice is the top priority even when raised mid-message.
4. **Omit `Open questions` by default:** Add an open question only for a genuine blocker or broken transcription that would cause wrong work if guessed, quoting the vague phrase verbatim ("not suck", "complete redesign", "fresh signals"). When goals, focus, and sequence are clear, omit `Open questions` completely; never cross-examine clear words or invent detail questions. Resolve source vocabulary by reading the named source after confirmation. Leave routine organization to existing conventions. Ignore unrelated projects.
5. **Flag + `grill <#>`:** Emit `Flag` and recommend `grill <#>` only when a goal meets Gate trigger 1 (one-way door), trigger 2 (design-shaped build with 2+ interdependent unmade design decisions), or trigger 3 (net-new product, offer, or greenfield system built from scratch); quote the concrete tell inside `Flag`. Do not flag routine setup, research, feasibility checks, reversible internal fixes, or edits/feature additions to existing systems.
6. **Shapeless ideation:** When the dump is shapeless ideation with no concrete build shape yet, emit `1. (unclear)` with open questions and replace the `go` footer with a talk-it-through prompt (see `EXAMPLES.md` Example 4).
7. **SME translation (conditional, inline):** Keep each numbered goal in the user's plain words; never overwrite their phrasing. When a goal uses informal wording for an established technical or domain concept that changes how an expert scopes or builds it, add one indented `SME:` line directly beneath that goal naming the exact term and what decision or failure mode it controls here. Cap at 1 to 2 new SME terms across the frame (hard max 3), at most one `SME:` line per goal. Omit `SME:` (and do not invent polyseme questions) when the user's wording is already exact, on read/ingest/discuss goals where the source itself defines the terms, on design-shaped goals whose choices belong in `grill`, or on `1. (unclear)` shapeless ideation. When a build or integration goal uses a casual word with two competing technical meanings that lead to different builds and context does not settle it (for example "migrate" or "dedupe"), quote it in `Open questions` with the two concrete SME options instead of guessing silently in `SME:`. Apply this independently to each goal. Never choose a data flow or storage design in a terminology note.

### Output shape (the entire turn)

Keep the frame at or under 19 lines outside `Steps`, omit every empty section (never write `None`), render `Steps` only for goals that bundle 2+ actions, and render an indented `SME:` line only under a goal with a real terminology gap (see `EXAMPLES.md` Example 5).

```
Goals (1 to 3)
  1. <goal in the user's plain words> - <one-line outcome>
     SME: <exact term> (<decision or failure mode it controls>)  [optional; omit unless a terminology gap exists]

Steps (only for multi-step goals; omit for single-action goals)
  #1 <objective>
     - <atomic step>
     - <atomic step>

Not today (omit if empty)
  - <parked item with quoted cue>

Open questions (omit if empty)
  - <question quoting the vague phrase>

Flag (ONLY when a goal is a one-way door, design-shaped, or net-new greenfield build)
  - #<n>: <one-way door, design-shaped, or net-new build: quoted tell> -> recommend `grill <n>`

  go        -> lock this frame and start [when flagged, add “without the interview”]
  grill <#> -> (show ONLY when Flag fired above) interview on goal # before building or sending
  ...or reply in plain words to adjust, answer questions, "look again", or "break goal N down".
```

## On the user's reply

- **`go`** -> print `Frame locked.` and start work without the optional interview. Keep all separate authorization and review requirements. Track active goals in the agent's own task checklist and flag scope drift before expanding.
- **Plain words (default path)** -> update only the changed part (apply corrections, re-scan on "look again", expand tasks on "break goal N down", or merge a new mid-session dump with `(new)` tags). If the user also says `go`, lock and start.
- **`grill <#>`** -> interview on that goal only. Use an available question tool or numbered text. Do not build or send anything during the interview.

## Round 0 — Test the premise before design

Run once per subject per session for a new product, offer, greenfield system, strategy, positioning, architecture or one-way door. Count a caller's Round 0. Skip for pure visual taste and narrow changes to approved systems unless the action is a one-way door. Explicit “challenge the premise” runs it on any task, even again. “Skip Round 0” goes to Round 1. On every skip include one external verification question in the interview.

Check only relevant local evidence (code, configuration, notes, transcripts or work history). Cite the source or say none was available. Keep unrelated projects out. Do no market research during the interview. Mark unsupported demand, market or pricing claims unverified and name the smallest check that could settle them.

Use this compact format before the question. Write the status, then one line per item. Stay under 15 lines including blank lines. Omit headings and repeated explanations. Put the alternatives in the question.

1. **Premise.** Start with a verb and name the outcome. Identify the assumption most likely to invalidate the proposal. Use the strongest contrary evidence. If the premise fails, recommend stopping or changing direction. If evidence is missing, recommend the smallest check before a build.
2. **Ambition.** If the premise survives, compare the requested lean approach with one higher outcome. Explain what improves the result and which data, access or setup it needs. Drop features that do not change the outcome.
3. **Practitioner check.** Name one or two raw inputs, methods or standards and how they affect the decision. Give one observable test against the current baseline, including the result that would reverse the recommendation. If the baseline is unknown, say how to measure it. Label unsupported thresholds as proposals. Only strategy, product or positioning work may use one relevant outside-field technique. Omit it for code, automation and operations.

Ask one direction question with two to four credible options. Defer questions about targets, timing and design to Round 1. The direction question is the only question in this turn. Recommend one first and give the reason. Never combine exits. If all five apply, offer the four most useful and accept the fifth in free text. Wait for a choice. A number selects only the option shown.

- **Kill** drops this goal. Return to the caller without a plan, review or build for it.
- **Shrink** restates the smaller scope and opens Round 1 there.
- **Reframe** restates the outcome and asks the direction question once more for that outcome. Do not repeat Round 0.
- **Lean** or **Higher** opens Round 1 on the selected approach. Carry the practitioner check into either choice.

## Round 1 and later

Ask independent decisions together unless the user or tool requires one at a time. Give each question a recommendation and a reason. Wait for answers before asking dependent questions. Challenge choices that weaken the outcome or test. Reopen a decision if evidence contradicts it.

Check for unresolved scope, users, failures, constraints, rollout and verification. Recap decisions and the agreed test. Wait for confirmation, then return to the frame. Confirmation alone does not authorize execution. For money, outbound, client data or pricing, obtain independent review of the locked plan before work starts.

## Changelog

- **2026-12-11** — Separate the interview exits, test assumptions against a baseline and show when `go` skips the interview.
- **2026-12-11**: Added Gate trigger 3 so concrete standalone net-new products, offers, and greenfield systems mirror and Flag `grill` even as a single task (while keeping edits and feature additions on existing repos in Skip; added Example 6 and Anti-example 5). Upgraded `grill <#>` with a conditional three-part Round 0 (local-evidence premise test, altitude fork with Kill/Shrink/Reframe/Lean/Higher-altitude exits, practitioner standards, and external verification). On 96 held-out and case calls across Claude Code, Codex, and Antigravity: 21/21 multi-topic mirrors, 0/42 false mirrors on skip prompts, 12/12 high-stakes `grill` catches, 3/3 on a generalized standalone greenfield case, and 3/3 skipping a `"build a new"` feature addition on an existing dashboard.

- **2026-12-09**: Added conditional `SME:` lines that name the expert term behind casual wording (at most one per goal, 1 to 2 per frame), and route a word with two technical meanings to `Open questions` with both options. An open question about what a tool or plan the user already has could do now gets a direct answer, not a frame. Rule 5 now points to the Gate's one-way-door list instead of keeping a shorter copy.
- **2026-12-08**: Rebuilt as Gate -> Frame. One tool-agnostic `SKILL.md` replaces `SKILL.md` plus `PROTOCOL.md`. Tighter skip rules (investigate-then-fix, single feature how-to, agent traffic, routine mid-session replies). `Flag` + `grill` now fire only on irreversible external actions done now or on design-shaped builds. New `(unclear)` branch for shapeless ideation. The confirm menu is now `go`, plain words, and a contextual `grill <#>`; the `goalify`, `workflow`, and `blindspot` legs are gone. On a held-out set of 25 prompts, run 84 times across Claude Code, Codex, and Antigravity, false triggers on prompts that should skip fell from 10/42 (23.8%) to 1/42 (2.4%), with no missed mirrors.
- **2026-10-03**: Made the skill agent-neutral.
- Earlier changes are in the git history.
