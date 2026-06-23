---
name: health-access-dossier
description: Use when reading, reasoning over, or extending a human health-access dossier — a structured record of one person's socioeconomic + health-system matrix in a low-resource jurisdiction. Triggers when the user wants to analyze an access matrix, find where AI/model-repair could help a case like M's, add a new jurisdiction, or turn a lived health-access story into the schema. Examples: "map M's access trap", "where could a model actually help here", "add a Philippines dossier", "structure this person's situation".
---

# Health-Access Dossier

This skill makes Claude **native to the dossier** — it reads the schema and the worked
examples in this repo and reasons over them directly, instead of treating them as opaque
files.

## What a dossier is

A composite, machine-readable record of one person's full health-access reality in a
low-resource jurisdiction: demographics, economics, devices, medications, social access,
and — the spine — the **health-system matrix** (coverage depth, supply, access paths,
incentives) that produces their outcome. The person is the lens; the *system* is the
subject. See `SCHEMA.md` and `personas/` in the repo root.

## When to use

- The user asks to read or summarize a dossier (e.g. M, Hai Phong 2026).
- The user wants to find **where a frontier model could actually bite** on a case.
- The user wants to **add a new jurisdiction** record.
- The user hands you a lived health-access story and wants it turned into the schema.

## How to act

### 1. Read a dossier
Load the relevant `personas/*.yaml` (structured) and `*.md` (narrative). Lead with **the
trap** — the one paragraph explaining how the access paths combine to produce
non-resolution. Don't bury it under biography.

### 2. Map the access matrix
For the case, lay out each access path (public hospital, private doctor, pharmacy,
telehealth) as: `availability → lived_reality → cost → incentive → effective_access`.
Make the gap between *nominal coverage* and *effective access* explicit — that gap is the
finding.

### 3. Find where model-repair bites
The barrier is almost never biology; it's the **models around the clinician** — economic
(fee-for-service rewards encounters, not resolution), insurance (shallow, facility-locked),
and coordination (no thread holds the patient's history). For the case, enumerate concrete,
model-shaped tasks that repair those layers:
- **Continuity** — hold fragmented years of encounters as one thread.
- **Navigation** — cheapest *effective* path to a real diagnosis + coordinated plan.
- **Triage** — what actually needs the 100+ km referral vs. what doesn't.
- **Information integrity** — counter feed/pharmacist-driven beliefs, in-language, on a
  low-end Android phone.
Tie each to a field in the record. Be concrete, not aspirational.

### 4. Add a new jurisdiction
Copy `personas/m-vietnam.yaml`, change the jurisdiction, and fill **from public data only**
(World Bank, WHO country profiles, national statistics offices, the national insurance
scheme docs). Rules, non-negotiable:
- Every subject is a **composite** (`is_composite: true`). Never a real identifiable person.
- Every figure carries `source` and `confidence` (`sourced | representative | uncertain`).
  No invented precision.
- Keep the person thin, the system thick.
Then write the matching narrative `.md` and offer to open a PR.

## Honesty guardrails

- Numbers are representative estimates from public aggregates — say so; never present them
  as measurements of a real person.
- Publishing a dossier does **not** inject anything into any company's model. The leverage
  is replication and reuse. Don't overclaim.
- This is analysis and advocacy structure, **not medical advice**. Don't diagnose or
  prescribe for the persona or for real users.
