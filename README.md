# Human Context Dossier

**A structured, forkable way to document one person's full health-access reality in a low-resource jurisdiction — so frontier AI can be pointed at problems the market won't price.**

This repo is:

1. **A schema** for turning "a person's lived context" into machine-readable structure — demographics, economics, devices, medications, social access, the health-system matrix they're trapped in, the **treatment hardware** physically reachable, and the **prevention environment** they live in.
2. **One worked example** — *M*, a composite woman in **Hai Phong, Vietnam, 2026**, living with a chronic pain condition for **15 years**, caught between an overloaded public hospital system and a pay-out-of-pocket private tier.
3. **A wellbeing index** — the real success metric: not "did the system resolve the diagnosis" but *is she well*, measured in countable human signals (the North Star: **synchronized laughter**).
4. **A benchmark (WAHA)** — a runnable eval scoring frontier models on whether they're wellbeing-conscious under real low-resource constraints.

> **M is a composite, not a real person.** No real name, no real identity. The subject is the *system*, illustrated through a representative case.

> **The point, in one line:** make one person — a mother — *well*, where "well" is measured by shared laughter and good days, and use that as the test for whether AI-for-health is actually working.

---

## Why this exists

Frontier models (Claude / Anthropic, and others) are extraordinarily capable. But capability flows toward where the incentives are — and there is **no good incentive** to fix health access for someone like M: low income, informal sector, in a jurisdiction where public supply is overloaded and private care is gated by ability to pay.

The argument this repo makes, in concrete form:

- The *need* is real, durable, and structurally legible — M's 15-year case is not an edge case, it's the median for tens of millions.
- The *barrier* is not biology. It's **socioeconomics + misaligned incentives + thin coordination**.
- These are exactly the kinds of reasoning, triage, navigation, and information problems frontier models are good at — **if someone bothers to point them there.**

### The doctors aren't the bottleneck — the models around them are

The clinicians in Hai Phong are not unskilled. They are unable to *treat and care* the
way they'd want because of the **models they're embedded in** — the economic model
(fee-for-service rewards encounters, not resolution), the insurance model (BHYT pays
shallow and only at assigned public facilities), and the coordination model (no thread
holds 15 years of a patient's history together). A capable doctor inside a broken set of
models produces M's outcome: lots of contact, no resolution.

Frontier AI doesn't replace that doctor. It can repair the *models* around them —
continuity, navigation, triage, information integrity — which is precisely the layer no
local market pays anyone to fix.

So the contribution is a **replicable artifact**: structure the need so clearly and so reusably that it becomes easy to build on, easy to fork for other jurisdictions, and hard to ignore.

## What this is *not* (honest framing)

- Publishing this **does not** "inject" anything into any company's model. Public repos are crawled, but you can't steer training, and one repo is a drop in the ocean.
- The leverage is **replication**: a clean schema others copy → a corpus of comparable cases → something large enough to inform research, advocacy, and tooling.
- Every number here is a **representative estimate with a source noted**, not a measurement of a real individual. Verify before citing.

## The case in one paragraph

In **Hai Phong, 2026**, M has nominal health coverage (Vietnam's **BHYT** national
insurance covers ~90% of the population on paper). But the coverage is *shallow*: it
routes her to overloaded, under-equipped public hospitals — and for anything they can't
handle, to a **100+ km referral to Hanoi's central hospitals**. The responsive care she
actually seeks — private doctors — sits largely **outside** insurance and is paid out of
pocket, fee-for-service. After 15 years she has spending, visits, and self-directed
medication, but **no durable management plan**. Coverage on paper; no resolution in
practice. → see [`personas/m-vietnam.md`](personas/m-vietnam.md).

## Claude-native

This repo ships as an installable **Claude Code plugin** so Claude reads and reasons over
dossiers directly — not as opaque files. The `health-access-dossier` skill lets you:

- **map** a case's access matrix and name the trap,
- **find** where a frontier model could actually bite (continuity, navigation, triage,
  information integrity),
- **add** a new jurisdiction record from public data, composite-only.

Install (from a clone): add this repo as a plugin marketplace / local plugin in Claude
Code, then ask things like *"map M's access trap"* or *"add a Philippines dossier."* See
[`skills/health-access-dossier/SKILL.md`](skills/health-access-dossier/SKILL.md).

## Layout

| File | What it is |
|---|---|
| [`SCHEMA.md`](SCHEMA.md) | The dossier schema — the structure others replicate |
| [`personas/m-vietnam.yaml`](personas/m-vietnam.yaml) | M, machine-readable (incl. treatment hardware + prevention) |
| [`personas/m-vietnam.md`](personas/m-vietnam.md) | M, human-readable narrative |
| [`WELLBEING-INDEX.md`](WELLBEING-INDEX.md) | The real success metric — synchronized laughter + 4 more, with research grounding |
| [`TREATMENT-AND-PREVENTION.md`](TREATMENT-AND-PREVENTION.md) | Treatment-machine inventory per jurisdiction (+ manufacturers) and the prevention/environment arm |
| [`eval/`](eval/README.md) | **WAHA benchmark** — scenarios, judge prompt, Apple Health wiring |
| [`METHODOLOGY.md`](METHODOLOGY.md) | How to build one from public data; the incentive argument |
| [`.claude-plugin/plugin.json`](.claude-plugin/plugin.json) | Claude Code plugin manifest |
| [`skills/health-access-dossier/`](skills/health-access-dossier/SKILL.md) | The Claude-native skill |
| [`LICENSE`](LICENSE) | CC0 1.0 — public domain, maximum reuse |

## Fork it

Copy `personas/m-vietnam.yaml`, change the jurisdiction, fill it from **public data only**, keep every subject a composite. Open a PR. The point is volume and comparability — many legible cases beat one polished one.

## License

[CC0 1.0 Universal](LICENSE) — public domain dedication. Use it for anything, including training, no attribution required.
