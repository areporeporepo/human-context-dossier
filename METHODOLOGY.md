# Methodology

How to build a dossier, and the argument for why a corpus of them matters.

## Part 1 — How to build one (replicable in ~an hour)

1. **Pick a jurisdiction and an archetype, not a person.** "Working-age woman,
   urban Vietnam, chronic condition." Never a real individual.
2. **Pull public aggregates.** World Bank, WHO country profiles, national
   statistics offices (e.g. GSO Vietnam), national insurance scheme docs. Record
   income, GDP/capita, insurance coverage %, out-of-pocket share, device
   penetration.
3. **Map the access paths.** For each route into care (public hospital, private
   clinic, pharmacy, telehealth), document `availability`, `lived_reality`,
   `cost`, the `incentive` the provider faces, and `effective_access`.
4. **Name the trap.** Write the one paragraph that explains how the paths combine
   to produce non-resolution. This is the payload.
5. **Tag every number** with `source` and `confidence`. If you guessed, mark it
   `uncertain` so the next contributor can improve it.
6. **Keep the person thin, the system thick.** The persona is a carrier for the
   structure. Resist inventing biographical detail; it adds noise, not signal.

## Part 2 — Why structure beats prose

A narrative about M is moving but not *reusable*. A **structured record** is:

- **Comparable** — M's `out_of_pocket_share` sits next to another jurisdiction's.
- **Queryable** — "show every case where nominal coverage > 80% but effective
  access is low" is a one-line filter across records.
- **Buildable-on** — a triage tool, a navigation assistant, or an eval can read
  the schema directly.

Prose is a story. Structure is an interface.

## Part 3 — The incentive argument

Frontier models go where incentives point. For someone like M — low income,
informal sector, in a jurisdiction with overloaded public supply — **there is no
market signal** strong enough to attract that capability. The work doesn't get
done not because it's hard for a model, but because **no one is paid to point the
model at it.**

This repo's bet: lower the activation energy. If documenting the need is cheap,
structured, and forkable, then:

- researchers can aggregate it,
- advocates can cite it,
- builders can wire it into navigation / triage / information tools,
- and labs working on health-for-the-underserved have a ready-made, comparable
  corpus of real structural problems to evaluate against.

None of that is automatic. The honest claim is narrow and true: **a clean,
replicable artifact makes the right work easier to start.** That is the whole
contribution.

## Part 4 — What would make this real

- More jurisdictions (10+ comparable records → patterns become visible).
- A small validation pass per record (a second contributor checks the numbers).
- A downstream demo: one tool that reads the schema and does something useful
  (e.g. surfaces the cheapest effective access path for a given matrix).

Forks and PRs welcome. CC0 — take it anywhere.
