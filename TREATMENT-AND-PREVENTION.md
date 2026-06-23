# Two arms: Treatment hardware & Prevention

A dossier's `health` block shows the *access trap*. This file adds the two arms that
actually move disease outcomes in a jurisdiction:

- **Treatment** = the **machines** physically present (and who makes them). You cannot
  treat what you don't have the hardware for — and in a place like Hai Phong, the
  hardware is the bottleneck as much as the doctor.
- **Prevention** = the **environment** people live in. Clean air, clean water, quiet,
  green space. The cheapest health intervention is the disease that never starts.

---

## Arm 1 — Treatment hardware (per jurisdiction)

The idea: inventory the disease-treating machines in a jurisdiction, by class, with the
**manufacturer landscape** noted. Hardware presence is binary and verifiable in a way
"quality of care" is not — it's the most legible signal of what a place can actually do.

### Global manufacturer landscape (stable, citable)

| Machine class | What it treats | Major manufacturers |
|---|---|---|
| **Photon LINAC** (3D-CRT, IMRT, VMAT, SRS) | most external-beam radiotherapy | Varian (Siemens Healthineers), Elekta, Accuray (CyberKnife / TomoTherapy) |
| **Proton therapy** | precision tumors near critical organs, pediatric | IBA (Ion Beam Applications), Varian/Siemens, Hitachi, Mevion, Sumitomo, ProTom |
| **Carbon / heavy-ion** | radioresistant tumors | Toshiba/Hitachi & QST (Japan), Siemens (built Heidelberg HIT), IBA (in development) |
| **MRI** | diagnosis, soft tissue | Siemens Healthineers, GE HealthCare, Philips, Canon Medical, United Imaging |
| **CT** | diagnosis, planning | Siemens, GE, Philips, Canon, United Imaging |
| **PET-CT** | oncology staging | Siemens, GE, Philips, United Imaging |
| **Gamma Knife** | brain SRS | Elekta (Leksell Gamma Knife) |

### Vietnam — status (representative; verify before citing)

- **Photon radiotherapy (3D-CRT, IMRT)** — available at major centers: K Hospital (Hanoi),
  HCMC Oncology Hospital, Hue Central, Cho Ray, Bach Mai. `confidence: representative`
- **Proton / heavy-ion — NONE operational in-country as of 2025.** Patients travel to
  Singapore or Thailand; cost runs into tens of thousands USD.
  `confidence: sourced` — Tuoi Tre / SGGP / VietnamPlus, 2025.
- **Planned:** three proton centers — **K Hospital (Hanoi), Hue Central, Cho Ray (HCMC)** —
  investment from 2025, completion targeted **2026–2030.** `confidence: sourced`
- **Scale of need:** ~169,547 new cancer cases/year in Vietnam; ~60% need radiotherapy;
  ~5% (~8,938) meet Group-1 proton indications (ASTRO). `confidence: sourced`

**Why this matters for M:** none of the three planned proton centers is in **Hai Phong**.
The advanced treatment hardware isn't local, isn't even in-country yet, and when it
arrives it sits in Hanoi / Hue / HCMC. The *machine* repeats the same structure as the
*insurance*: it exists somewhere, gated by distance and out-of-pocket cost. Hardware
scarcity is part of the trap, not separate from it.

**Sources:**
[Tuoi Tre](https://news.tuoitre.vn/vietnam-moves-to-establish-proton-radiation-therapy-centers-to-improve-cancer-treatment-103260109145934205.htm) ·
[SGGP](https://en.sggp.org.vn/vietnams-forthcoming-proton-radiotherapy-center-to-improve-cancer-treatment-post115635.html) ·
[VietnamPlus](https://en.vietnamplus.vn/proton-therapy-an-alternative-method-for-cancer-patients-post334397.vnp)

---

## Arm 2 — Prevention (the environment)

Treatment is downstream. The cheapest health win is the disease that never starts, and
that is overwhelmingly **environmental**. For each jurisdiction, record the determinants
people are immersed in:

| Determinant | What to record | Why it's health |
|---|---|---|
| **Clean air** | PM2.5 vs WHO guideline (5 µg/m³ annual); industrial + traffic load | air pollution drives respiratory, cardiovascular, and cancer burden |
| **Clean water** | piped-water safety, contamination, sanitation | waterborne disease; chronic exposure |
| **Quiet** | ambient noise (traffic, port, industry) | chronic noise → stress, sleep loss, cardiovascular risk |
| **Green / nature access** | parks, tree cover, time in nature | recovery, mental health, activity |

### Hai Phong — prevention context (representative; verify)

Hai Phong is a major **industrial port city** — heavy traffic, port and factory activity.
Expect **PM2.5 well above the WHO guideline**, meaningful **noise load**, and **limited
per-capita green space** relative to need. These are first-order drivers of the very
chronic conditions the treatment arm then struggles to manage. `confidence: representative`

> Prevention is where AI-for-health has the **highest leverage and the least funding**:
> air/water/noise monitoring and behavior nudges are cheap, population-scale, and unsexy —
> exactly the work no market pays for. The same incentive gap as the rest of this repo.
