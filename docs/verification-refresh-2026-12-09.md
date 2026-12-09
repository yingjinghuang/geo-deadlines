# Partial source refresh — 9 December 2026

## Scope

This is a **partial refresh**, not a full-catalog verification. The repository's automated freshness issue reported all 213 records outside the three-day review target on 8 December 2026. This pass focused on near-term deadlines and recruitment records whose hard application cutoffs had just passed.

The latest complete source-by-source catalog verification remains the [27 November 2026 full-catalog refresh](verification-refresh-2026-11-27.md).

## Reverified records

The following records were checked again against current official or primary sources and now carry `last_verified: 2026-12-09`:

### Conferences

- GIS Ostrava 2027 — abstract / workshop proposal deadline remains **11 December 2026**.
- AAG 2027 — abstract/session editing milestone remains **17 December 2026**.
- GISTAM 2027 — Stage 2 regular/position paper deadline remains **21 December 2026, 23:59 AoE**.

### Recruitment

- University of Turku forest-biodiversity remote-sensing postdoc — application deadline remains **9 December 2026, 16:00 Europe/Helsinki**.
- University of Toronto Geographic Data Science teaching-stream faculty — application and reference letters remain due **10 December 2026, 23:59 America/Toronto**.
- KTH Urban and Regional Studies GIS postdoc — application deadline remains **10 December 2026**; the current KTH vacancy states applications must be received by midnight CET/CEST.
- UT Austin GeoAI PhD — Geography PhD application deadline remains **15 December 2026**.
- University of Maryland coastal geomorphology / remote sensing PhD — departmental Fall 2027 application deadline remains **15 December 2026**.

## Closed recruitment records removed

Eight recruitment YAML records with hard final cutoffs that had passed were removed from the live catalog after rechecking current source availability and/or the original official closing information:

1. Rice MUSE multimodal / graph AI Earth-systems postdoc — 1 December 2026.
2. GFZ forest-carbon Earth-observation PhD — 2 December 2026.
3. NTU Bangka mining GIS / remote-sensing research fellow — 4 December 2026.
4. TU Delft data-driven urban-transformations postdoc — 4 December 2026.
5. WUR satellite-based shipping-emissions postdoc — 7 December 2026.
6. WUR hyperspectral satellite sensor-harmonisation postdoc — 7 December 2026.
7. Exeter EPSRC Arctic-permafrost satellite-radar PhD — midday 8 December 2026.
8. Exeter Amazon forest microclimate / geospatial modelling PhD — midday 8 December 2026.

The WUR vacancy pages still expose the advertised closing dates but the cutoffs have passed; TU Delft's current jobs index still records the 4 December closing date; Exeter's official studentship material still states the 8 December midday deadline. Historical versions remain available through Git history.

## Catalog result

After removing the eight concluded recruitment records, the live catalog contains **205 records**:

- 43 conferences
- 6 workshops
- 72 special issues
- 84 recruitment opportunities

No conference, workshop, or special-issue record was deleted merely because a submission date had passed; those collections retain historical calls where the source remains useful.

## Limits

This pass does **not** advance the verification date of unchecked records and must not be interpreted as a complete refresh. Records not listed above retain their previous `last_verified` values. The remaining freshness queue should continue to be handled source by source, with unresolved records retaining older timestamps rather than receiving bulk date bumps.
