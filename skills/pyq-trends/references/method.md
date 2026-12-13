# PYQ method

## Syllabus taxonomy (Syllabus_Topic → example Micro_Topics)

- **GS1**: Art & Culture (architecture, sculpture, literature, performing arts) · Ancient & Medieval sources · Modern History (1757–1857, freedom struggle phases, personalities, colonial economy & administration) · Post-Independence (consolidation, reorganisation of states, planning) · World History (revolutions, world wars, colonialism, ideologies) · Indian Society (diversity, caste, women, population, poverty, urbanisation, globalisation, communalism/regionalism/secularism, social empowerment) · Physical Geography (geomorphology, climatology, oceanography, hazards) · Resources & Economic Geography (minerals, energy, industry location, agriculture) · Location-based geography
- **GS2**: Constitution (FRs, DPSP, amendments, basic structure) · Federalism (centre-state, Governor, inter-state disputes) · Separation of powers & judiciary · Parliament & state legislatures · Executive · Constitutional & statutory bodies (EC, CAG, NCSC/NCST…) · Elections & political processes · Local government · Governance (transparency, accountability, e-governance, civil services, citizen charters) · Social Justice (vulnerable sections, welfare schemes, health, education, hunger/nutrition) · IR (neighbourhood, major powers, groupings, diaspora, international institutions)
- **GS3**: Economy (growth, planning, fiscal & monetary, inclusion, budgeting, industry, infrastructure, external sector, investment) · Agriculture (cropping, irrigation, inputs, marketing, MSP/subsidies, food processing, land reforms, allied) · S&T (space, nuclear, IT/AI, biotech, IPR) · Environment (conservation, pollution, climate, EIA, international frameworks) · Disaster Management · Internal Security (extremism, border management, cyber, terror financing, organised crime, security agencies)
- **GS4**: Ethics & human interface · Attitude · Aptitude & foundational values · Emotional intelligence · Thinkers · Public service values & probity · Corporate governance · Case studies (tag by case type from essay-ethics.md)

## Static_Dynamic

- **Static** — answerable fully from standard sources without current events (Ashokan inscriptions, Foehn winds)
- **Dynamic** — requires a specific recent event, law, amendment, judgment or scheme (2026 transgender-law amendment, Mission Drishti)
- **Hybrid** — static core with a current hook (FBR basics + Kalpakkam criticality)

## Hidden_Type values

`paradox` · `not-merely-but` · `quoted-claim` · `time-marker` · `embedded-assumption` · `two-part` · `named-spheres` · `comparison` · `normative-should` · `cross-paper` · `mandate-vs-capacity` · `none`

## Topic score for prediction

For each micro-topic m at target year T:

```
score(m) = 0.30 × frequency(m, last 14 yrs, normalised)
         + 0.25 × trigger_strength(m, last 18 months)     # 0–1: major law/judgment/summit/crisis = 1
         + 0.20 × recency_gap(m)                          # years since last asked; peaks at 3–5 yrs
         + 0.15 × static_core_flag(m)                     # 1 if a core static concept not asked in 4+ yrs
         + 0.10 × cross_paper_link(m)                     # appears in another paper's news/syllabus
```

Weights are starting values — tune them on the back-test (maximise High-tier recall at a fixed list size of ~40).

Tier cut-offs: High = top ~40 by score with trigger_strength ≥ 0.5 or frequency in top quartile; Medium = next ~60; Watchlist = trigger_strength ≥ 0.7 and frequency = 0.

## Question family template

```
Micro-topic: <name> | Tier: High | Score: 0.71
Why: asked 2015, 2019, 2023 (4-year cycle); 2026 trigger: <event>
(a) Static: "What is X? Explain its …"
(b) Analytical: "Critically examine the role of X in …"
(c) Trigger: "In the context of <event>, discuss …"
```

## Back-test metrics

- **Recall@High** = actual questions whose micro-topic was High ÷ total questions (per paper)
- **Recall@High+Medium**
- **Precision@High** = High topics that appeared ÷ number of High topics
Report all three for 2024, 2025, 2026.

## Lessons from auditing a real coaching prediction set (Mains 2026)

A 579-question prediction set was compared with the 60 GS1–3 questions of Mains 2026: about 28% topic-level recall and ~3% precision. Its misses clustered in two places, which this method corrects for:
1. **Static-core questions** (inscriptions, local winds, reactor basics, definitions) — hence `static_core_flag` and the static angle in every question family.
2. **Named institutions and schemes** (specific commissions, programmes, frameworks) — hence the institution/scheme watchlist from the last 12–18 months of official releases.
Flooding with rewordings raises effort, not recall: keep the High list to ~40 topics and report precision every year.
