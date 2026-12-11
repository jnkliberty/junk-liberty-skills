# Orient worked examples

Few-shots in real dictation voice. Inputs are messy (filler, run-ons, lowercase); frames stay compact (under 20 lines outside `Steps`), omit empty sections, and stop before work.

---

## Example 1 - multi-topic dump -> free-text correction -> `go`

**User (voice):**

> ok so today i wanna get back into the marketing metrics dashboard, the attribution thing, i think i left it with the funnel chart half wired. and also i keep meaning to close out that RLS flag, it's been sitting open forever. oh and at some point i should probably look at the invoice table but that's not really today honestly

**orient:**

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

**User:** `the funnel chart thing is actually done, drop it, rest is right, go`

**orient:**

```
#1 finish the attribution view (updated)
   - verify the attribution query returns accurate numbers
   dropped: funnel chart wiring (already done, resolving the open question)

Frame locked.
```

---

## Example 2 - single-task one-way door -> `Flag` + `grill` (empty sections omitted)

**User (voice):**

> hey go ahead and publish that draft acme logistics case study with their revenue numbers live on our public blog right now and push the post to linkedin

**orient:**

```
Goals (1 to 3)
  1. Publish the Acme Logistics case study live on the public blog and LinkedIn

Flag
  - #1: one-way door (live public publication with client revenue numbers cannot be recalled) -> recommend `grill 1`

  go      -> lock this frame and start without the interview
  grill 1 -> interview on goal 1 before publishing
  ...or reply in plain words to adjust, "look again", or "break goal N down".
```

---

## Example 3 - design-shaped build -> `Flag` + `grill`

**User (voice):**

> i wanna build a new client-facing revenue scorecard portal from scratch, not sure on the navigation layout or chart style yet, want it to feel crisp and executive instead of a spreadsheet, oh and eventually we can add pdf exports later

**orient:**

```
Goals (1 to 3)
  1. Client revenue scorecard portal - design and build the new interface

Not today
  - PDF exports ("eventually ... later")

Open questions
  - #1: "crisp and executive" - any visual reference or target layout in mind?

Flag
  - #1: design-shaped (navigation layout, chart style, and visual system all unmade) -> recommend `grill 1`

  go      -> lock this frame and start without the interview
  grill 1 -> interview on goal 1 before building
  ...or reply in plain words to adjust, answer questions, "look again", or "break goal N down".
```

---

## Example 4 - shapeless ideation -> talk it through

**User (voice):**

> hmm so i've been kicking around this idea, not sure what the shape is yet, but like what if my consultancy had some kind of community thing, a slack or a circle or whatever, for fractional gtm people. i don't know if it's a lead magnet or a product or what

**orient:**

```
Goals (1 to 3)
  1. (unclear) - decide whether a community is worth building

Open questions
  - Is this a lead magnet, a paid product, or a brand play?
  - Who is it for: your ICP or a broader audience?
  - What makes it a win vs a distraction?

This reads as ideation with no build shape yet. Want to talk it through first, or is there a concrete goal to lock?
```

---

## Example 5 - informal concept + polysemic word -> inline `SME:` + `Open questions` choices (and omission on exact goal)

**User (voice):**

> ok three quick things today. first our nightly lead fetcher keeps getting blocked when the vendor rate limit hits, i want it to wait a little longer each retry instead of hammering it every second. second i wanna merge our duplicate company accounts between CRM and billing. third change the onboarding email sender name to Sam

**orient:**

```
Goals (1 to 3)
  1. Nightly lead fetcher - make retries wait longer after each rate-limit error instead of hammering every second
     SME: exponential backoff (doubles the retry wait after each rate-limit error so the fetcher stops hammering the API every second)
  2. CRM and billing company records - merge duplicate accounts
  3. Onboarding email - change the sender name to Sam

Open questions
  - #2: "merge" - overwrite older records with one system of record, or build a golden record with field-level survivorship rules?

  go -> lock this frame and start
  ...or reply in plain words to adjust, answer questions, "look again", or "break goal N down".
```

_(Goal 1 closes a real terminology gap with the failure mode it prevents; Goal 2 routes the polyseme `"merge"` to `Open questions` with two SME options rather than guessing in `SME:`; Goal 3 is already exact so `SME:` is omitted.)_

---

## Example 6 - single-task concrete net-new product or tool -> `Flag` + `grill`

**User (voice):**

> hey i want to build a brand-new standalone outbound readiness calculator microsite from scratch where visitors paste their domain and get a cold email score

**orient:**

```
Goals (1 to 3)
  1. Outbound readiness calculator - build a standalone microsite tool that scores a visitor's domain for cold email readiness

Flag
  - #1: net-new build ("brand-new standalone outbound readiness calculator microsite from scratch") -> recommend `grill 1`

  go      -> lock this frame and start without the interview
  grill 1 -> interview on goal 1 before building
  ...or reply in plain words to adjust, answer questions, "look again", or "break goal N down".
```

_(Concrete single-task net-new standalone product/tool pitches mirror and Flag `grill` so Round 0 tests the premise and practitioner bar before code starts; edits or single-feature additions to an existing site or repo stay in Skip, see Anti-example 5.)_

---

## Anti-example 1 - single scoped UI audit with filler naming 2 skills -> DO NOT orient

**User (voice):**

> hey so i tweaked the pricing comparison table yesterday and now the mobile columns wrap weirdly. can you run ui-review and clean-copy on that page so we can tidy up the layout?

**orient:** _(does not fire)_ - One scoped UI audit on a single page, even with filler and two named skills. Start the audit directly.

---

## Anti-example 2 - single investigate-then-fix debug or concrete feature how-to -> DO NOT orient

**User (voice):**

> hey can you figure out why the nightly cron keeps logging timeout warnings on the calendar sync and then disable that retry loop once we see why it fires?

**orient:** _(does not fire)_ - One root bug phrased as investigate-then-fix. Diagnose directly without mirroring.

---

## Anti-example 3 - mid-session constraint update, approval, or opinion ask -> DO NOT orient

**User (voice, mid-session):**

> yeah drop the weekly digest card, keep the daily summary, and keep in mind i only have 20 minutes each morning. also do you think the backup script overlaps with our sync tool?

**orient:** _(does not fire)_ - Mid-session plan feedback, constraint update, and opinion check on the active thread. Respond directly without mirroring.

---

## Anti-example 4 - pasted stack trace or `<agent-message>` traffic -> DO NOT orient

**User (paste) or subagent:**

> ```
> Error: relation "accounts" does not exist
>     at Parser.parseErrorMessage (/node_modules/pg/lib/...)
> ```
>
> why is this happening

Or:

> ```text
> <agent-message from="worker-sync">
> Checked the billing export and noticed two stale headers plus an unused staging script we could prune later.
> </agent-message>
> ```

**orient:** _(does not fire)_ - Single error diagnosis or teammate report, not a work-setup dump. Answer directly.

---

## Anti-example 5 - "new" feature added to an existing page or repo -> DO NOT orient

**User (voice):**

> hey can you build a new pricing calculator section on our existing pricing page using our current tier table?

**orient:** _(does not fire)_ - Adding one new section or feature to an existing page/repo stays in Skip even when worded with "build a new". Trigger 3 applies only to standalone net-new products, offers, or greenfield systems.
