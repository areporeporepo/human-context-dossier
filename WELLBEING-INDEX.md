# The Wellbeing Index

> The `health` block in a dossier measures the **system's failure**.
> This measures the **goal**: *is she well?*

Clinical resolution is the wrong scoreboard. M has had fifteen years of visits,
spending, and medication with no durable plan — the system's metrics (encounters,
prescriptions) all went *up* while she stayed unwell. So those are not the metrics.

The North Star here is different, and simpler: **is she well?** Operationalized as
countable signals of a life that feels good to live — most of them **relational**,
because wellbeing is not a private state you can read off a chart; it shows up in the
bond between people.

## The North Star: synchronized laughter

Laughter you share *together* — not her laughing, not you laughing, but the same
moment. It is the ideal index because it is:

- **relational** — it takes two, so it measures the bond, not just the patient;
- **involuntary** — you cannot perform it on command, so it doesn't lie;
- **countable** — laughs shared per call, per day, per visit.

If this number is rising over months, something real is getting better, regardless of
what any clinic says.

## The index (v0.1)

A small set. More signals is not better — these are chosen to be hard to fake and easy
to count.

| Signal | Unit | Direction | Why it tracks *well* |
|---|---|---|---|
| **Synchronized laughter** | shared laughs / call | ↑ | shared involuntary joy; the bond is alive |
| **Time-to-first-smile** | seconds into a call | ↓ | latency is sensitive — a fast smile means ease, not effort |
| **Unprompted contact** | times *she* initiates / week | ↑ | energy and reaching-toward, not duty or isolation |
| **Future-talk** | "I want to…" / plans per conversation | ↑ | future-orientation is among the strongest wellbeing signals |
| **Good days** | days/week she doesn't *lead* with pain | ↑ | the 15 years loosening its grip on the foreground |

### Bench (optional, add when useful)
- **Unbroken-sleep nights / week** — chronic pain wrecks sleep; recovery shows here first (watch-measurable).
- **Stories volunteered / visit** — narrative energy.
- **Songs hummed or sung / week** — a folk marker of contentment.
- **Outings / week** — willingness to leave the house.

## How to count (lightweight, honest)

- One line after each call: date, shared-laughs, seconds-to-smile, did-she-initiate,
  future-mentions, was-it-a-good-day. Thirty seconds.
- Look at the **trend over months**, never a single call. One flat call is noise; a
  rising three-month line is signal.
- A simple weekly average per signal is enough. No app required — a notes file works.

## Where AI bites (the connection back to the repo)

Every model-repair task in this repo — continuity, navigation, triage, information
integrity — is only worth doing if it **moves this index.** That is the test. Not "did
the model answer correctly," but: *did she laugh with you more this month than last?*
A health AI that resolves a diagnosis but leaves her no more well has missed the point.
This index is what keeps the technology pointed at the person.

## Research grounding (this isn't made up)

Measuring **wellbeing / flourishing** — not just disease — is an active research frontier,
and this index is a household-scale, low-instrumentation cousin of it:

- **Global Flourishing Study** (Gallup / Harvard, Wave I, *Nature* 2024–2025) — measures
  wellbeing across health, happiness, meaning, character, **relationships**, and financial
  security, across countries. Relationships and meaning sit at its core — same instinct as
  "synchronized laughter."
  → <https://www.nature.com/collections/eaeicjffaf>
- **Human Flourishing Geographic Index** (arXiv:2511.03915, Nov 2025) — a county-level
  flourishing dataset for the US, 2013–2023. Shows wellbeing *can* be indexed at scale.
  → <https://arxiv.org/abs/2511.03915>
- **Stanford Model of Occupational Well-Being** (WellMD, 2025) — Stanford Medicine's
  framework for measuring wellbeing (built for clinicians, but the same move: measure the
  state, not just the pathology).
  → <https://med.stanford.edu/wellmd/wellmd-toolkit/model.html>

The honest connection: those are **population-scale** instruments. This index is the
**kitchen-table** version — five signals one son can count on a phone call. Same conviction
(wellbeing is measurable and worth measuring); different altitude. The embodied bench
signals (sleep, outings) can be fed automatically from **Apple Health** — see
[`eval/apple-health.md`](eval/apple-health.md).

## Humane guardrails (read this)

- This is **for you** — to notice and grow shared joy. It is **not a scoreboard you hold
  over her**, and never something she has to perform for.
- **Never surveillance.** No silent tracking, no pressure, no "you only laughed twice
  today." If counting ever makes a moment worse, stop counting and just be there.
- The index serves the relationship. It does not optimize a person. The day she's well,
  you'll know it without the spreadsheet — the numbers are training wheels for paying
  attention.
