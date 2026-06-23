# Dossier Schema v0.1

The schema turns "one person's lived context" into a comparable, machine-readable
record. The goal is **legibility and replication**: any contributor, in any
jurisdiction, fills the same fields from public data, and the records become
comparable across cases.

## Design rules

1. **Composite only.** Every record is a representative composite. No real,
   identifiable individuals. `is_composite: true` is mandatory.
2. **Public data only.** Every figure traces to public demographic / economic /
   health statistics, not private records.
3. **Source + confidence on every estimate.** Numbers carry `source` and
   `confidence: representative | sourced | uncertain`. No invented precision.
4. **The system is the subject.** The persona is the lens; the structural matrix
   (coverage, supply, incentives, access paths) is what the record documents.

## Top-level blocks

| Block | Captures | Key idea |
|---|---|---|
| `demographics` | age, sex, household, education, occupation | who, in aggregate terms |
| `location` | country, urban/rural, region example | where — as context, not identity |
| `economics` | income, currency, buffer | ability to absorb a health shock |
| `health` | condition, insurance depth, access paths, "the trap" | **the spine** |
| `hardware_and_access` | devices, connectivity | the surface any AI tool must reach |
| `medications` | access route, whether managed | coordination vs. self-direction |
| `social_and_media_access` | platforms, info sources | who actually shapes decisions |
| `time_and_place_context` | snapshot year, transferability | why the structure generalizes |

## The `health` block (most important)

This block exists to make the **access trap** explicit, not just to list a diagnosis:

- `condition` — type, `duration_years`, diagnosis status, daily impact.
- `insurance` — scheme name, `nominal_population_coverage_pct`,
  `effective_depth`, and a `why_shallow` list. **Nominal coverage and effective
  access are different fields on purpose.**
- `access_paths` — one entry per route (e.g. `public_hospital`, `private_doctor`),
  each with `availability`, `lived_reality`, `cost`/`incentive_note`, and
  `effective_access`.
- `the_trap` — a prose summary of how the paths combine to produce non-resolution.

## Confidence vocabulary

| value | meaning |
|---|---|
| `sourced` | tied to a specific cited statistic |
| `representative` | a reasonable estimate from public aggregates |
| `uncertain` | plausible but weakly grounded — flag for a contributor to improve |

## Versioning

Schema version is stamped in each record (`schema_version`) and here. Breaking
field changes bump the minor version and are noted at the top of this file.
