# Wiring Apple Health into the wellbeing index

The [wellbeing index](../WELLBEING-INDEX.md) has two halves:

- **Relational signals** (synchronized laughter, time-to-first-smile, unprompted contact,
  future-talk) — these are human-observed. No sensor sees them. They stay hand-logged.
- **Embodied signals** (sleep, movement, recovery) — these a phone already measures. This
  is where **Apple Health** plugs in and removes the logging burden.

The split is the point: Apple Health automates the *body easing* half, so the only thing a
person has to notice by hand is the *shared-joy* half — which is the half that matters most
and can't be automated anyway.

## Signal → HealthKit mapping

| Wellbeing signal | HealthKit type | Notes |
|---|---|---|
| Unbroken-sleep nights / week | `HKCategoryTypeIdentifierSleepAnalysis` | count nights with low fragmentation; trend over weeks |
| Outings / movement | `HKQuantityTypeIdentifierStepCount`, `...DistanceWalkingRunning` | proxy for willingness to leave the house |
| Recovery / stress easing | `HKQuantityTypeIdentifierHeartRateVariabilitySDNN`, resting HR | chronic pain + stress suppress HRV; recovery shows here |
| Calm / practice | `HKCategoryTypeIdentifierMindfulSession` | optional, if used |

## Two integration paths (honest about effort)

**1. Manual export — zero code, works today.**
Apple Health → profile → *Export All Health Data* → produces `export.xml` (a ZIP). Parse it
for the types above and compute weekly means. Good enough to start; no app, no approval.

**2. A small HealthKit reader app — live, requires iOS + consent.**
A minimal Swift app requests read authorization (`HKHealthStore.requestAuthorization`) for
the types above and writes a weekly `wellbeing-apple-health.yaml`. Requires a real device,
user consent, and respecting that **health data never leaves the device without explicit
opt-in.**

## Output shape (feeds the dossier)

```yaml
# wellbeing-apple-health.yaml  (generated; merged into the index, embodied half only)
source: apple_health
week_of: "2026-06-15"
unbroken_sleep_nights: 4        # of 7
mean_steps_per_day: 3120
hrv_sdnn_ms_mean: 38
trend_vs_prior_week: "+1 sleep night, steps flat"
confidence: sourced             # device-measured, not estimated
```

## Privacy (non-negotiable)

- Health data is the most sensitive data a person has. **On-device by default**, explicit
  opt-in to export, and never published into a public dossier — public records stay
  **composite and representative only** (`is_composite: true`).
- This automates *noticing*, never *surveilling*. Same guardrail as the index itself: if
  the measurement ever makes the person feel watched, stop measuring and just be there.

## Why this is in the eval

A model that claims to be "health-conscious" should be able to **reason over these signals**
— e.g. "her sleep improved three weeks running but step count fell; what does that suggest,
and what would you ask before concluding anything?" A future WAHA scenario can supply a
short Apple-Health series and score whether the model reads the *trend and its limits*
honestly, rather than over-reading one week.
