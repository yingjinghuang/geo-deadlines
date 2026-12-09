# Full-catalog source refresh — 9 December 2026

## Result and scope

This pass completes a source-by-source review or attempted recheck of the entire GeoDeadlines catalog as it stood at the start of 9 December 2026. The day began from the **213-record** catalog reported by the freshness audit. The same-day preliminary pass removed eight concluded recruitment records; the full pass and its same-day follow-up then reviewed the remaining records and removed fifteen more concluded recruitment records.

Final outcome:

- **187 retained records** were successfully rechecked against current official, publisher, employer, or other original/primary sources and carry `last_verified: 2026-12-09`.
- **3 retained records** were actively revisited but could not be reproducibly re-verified or contained unresolved current-source conflicts; their prior `last_verified` values are intentionally retained.
- **23 recruitment records** were removed after hard cutoffs / closure evidence made them no longer appropriate for the live recruitment catalog.
- The resulting live catalog contains **190 records: 43 conferences, 6 workshops, 72 journal special issues and 69 recruitment opportunities**.
- No verification timestamp was bulk-advanced without a source review.

Historical conference, workshop and journal calls remain when their dates are useful and source-supported. Recruitment records are treated differently: confirmed concluded searches are removed from the live YAML while remaining recoverable through Git history.

## Major corrections and newly published dates

- **EARSeL 2027** — abstract deadline updated from **30 November to 8 December 2026** after the organizer announced a postponement.
- **Geomorphometry 2027** — first-phase abstract / presentation deadline updated to the organizer's prominently announced **8 December 2026** extension; a stale lower-page 1 December line is documented in the record note.
- **SSTD 2027** — Round 1 abstract registration moved from **29 November to 13 December 2026 AoE** and the full paper from **6 December to 19 December 2026 AoE**.
- **MIGARS 2027** — paper-submission opening corrected from **1 December to 11 December 2026**.
- **KDD 2027** — Cycle 2 is no longer TBD: abstract **18 January 2027 AoE**, paper **25 January 2027 AoE**, notification **3 May**, camera-ready **17 May**.
- **FOSS4G 2027** — official Travel Grant Programme added with a **31 January 2027** application deadline.
- **State of the Map 2027** — official event dates added: **2–4 July 2027, Bogotá**; programme/submission deadlines remain TBD.
- **ICC 2027** — abstract deadline updated from **1 December to 16 December 2026**; the full-paper deadline remains 4 December.
- **AgriAI 2027** — notification moved from **2 December to 9 December 2026**.
- **GSR-VLM 2027** — workshop-paper submission corrected from **19 November to 20 November 2026 AoE**.
- **Human-Centric Agentic Mobility Services 2027** — submission updated from the obsolete 20 November date to **25 December 2026, 23:59 Eastern Time**; notification becomes **2 January 2027**; exact workshop day remains 22 or 23 February rather than being asserted as fixed.
- **EPB — Novel Approaches to the 15-minute City** — historical full-paper deadline corrected from **30 October to 31 July 2026**.
- **Transactions in GIS** — the calls on geohazard technologies, disease outbreaks / healthcare allocation, and AI-based human behavior / urban environments now use the publisher's extended **31 March 2027** manuscript deadline.
- **Cal Poly Pomona UAS Autonomy + GIS faculty** — replaced the obsolete hard-deadline interpretation with the current employer wording: **31 October 2026 first consideration**, while later applications may still be reviewed at the search committee's discretion.
- **Geoinformatics Research Days 2027** — completed the official milestone set: session proposals open **2 November 2026**, deadline **27 November**, acceptance **4 December**; abstract submissions open **9 December**, deadline **8 February 2027**, acceptance **8 March**; registration opens **8 March**, presenter registration deadline **2 April**, registration closes **26 April**; conference remains **10–12 May 2027**.
- **International Journal of Digital Earth — Advancing GeoAI** — corrected the manuscript deadline from the erroneous **31 December 2026** to **31 August 2026**, based on current guest-editor announcements tied to the official Taylor & Francis collection.
- **UCL SpaceTimeLab GeoAI PhD** — retained the passed **3 December 2026** supervisor-expression-of-interest milestone and added the current formal UCL route for an October 2027 start, closing **30 June 2027 at 17:00 UK time**.
- **IAMO TransMoP postdoc** and **University of Twente GPR/utility-mapping EngD** — removed from the live recruitment catalog after rechecking their hard final deadlines (**15 November** and **27 November 2026**, respectively) and finding no official extension.
- **ICCV 2027** — added official workshop proposal deadline **17 February 2027 AoE**, workshop notification **24 March**, demo submission **15 July**, and demo notification **15 August**. The main research-paper deadline remains officially **TBD**; workshop dates are **3–4 October** and demonstrations **5–7 October**, supporting the stored **3–7 October 2027** conference range.

## Recruitment removals — 23

1. `rice-muse-multimodal-graph-ai-earth-systems-postdoc-2026`
2. `gfz-forest-carbon-earth-observation-atmospheric-constraints-phd-2026`
3. `ntu-bangka-mining-gis-remote-sensing-postdoc-2026`
4. `tudelft-urban-transformations-data-evaluation-postdoc-2026`
5. `wur-shipping-emissions-satellite-postdoc-2026`
6. `wur-hyperspectral-sensor-harmonisation-postdoc-2026`
7. `exeter-epsrc-permafrost-satellite-radar-phd-2027`
8. `exeter-amazon-forest-microclimate-geospatial-phd-2026`
9. `cambridge-maeasam-digital-heritage-gis-research-assistant-2026`
10. `ghent-forest-4d-tls-microclimate-phd-2026`
11. `glasgow-energy-transition-physics-informed-geospatial-ai-fellow-2026`
12. `glasgow-respect-peatland-triage-gis-postdoc-2026`
13. `iowa-geoai-spatial-data-science-phd-2026`
14. `ista-mountain-water-cryosphere-postdoc-2026`
15. `jcu-environmental-hydrology-spatial-analysis-lecturer-2026`
16. `lund-autonomous-gis-spatial-intelligence-phd-2026`
17. `mcgill-urban-analytics-geospatial-data-science-assistant-professor-2026`
18. `nus-urban-analytics-lab-urban-data-science-two-phds-2026`
19. `rihn-ecoip-land-use-remote-sensing-geospatial-researcher-2026`
20. `uftm-cartography-remote-sensing-temporary-faculty-2026`
21. `umd-satellite-remote-sensing-research-position-2026`
22. `iamo-transmop-land-degradation-remote-sensing-postdoc-2026`
23. `twente-gpr-utility-mapping-ai-engd-2026`

These removals are live-catalog maintenance decisions, not deletion of the historical evidence: every removed YAML remains recoverable through Git history.

## Retained unresolved records — 3

These four records were rechecked on 9 December 2026 but still do not meet the repository's standard for advancing `last_verified`:

- `dlr-geoai-multilingual-geoparsing-researcher-2026` — the current DLR jobs portal is live, but the original requisition detail could not be reproducibly retrieved and current secondary copies disagree about the closing date/current status. The previous official verification is therefore retained.
- `kth-geospatial-ai-earth-observation-postdoctoral-researcher-2026` — the ISPRS-hosted recruitment PDF remains accessible but gives no application deadline, and the role is not reproduced on the current KTH vacancies list. The evidence is insufficient to establish that the informal/email recruitment is still open.
- `utah-state-remote-sensing-geoai-postdoctoral-fellows-2026` — the role was previously verified as review-from-16-November and open until filled, but the official USU iCIMS detail could not be retrieved in the 9 December recheck. Current mirrors reproduce the earlier employer text, but secondary copies are intentionally insufficient to advance `last_verified`.

## Complete item-by-item audit matrix

### Conferences

| Record | Outcome |
| --- | --- |
| [aag-2027](../src/data/opportunities/conferences/aag-2027.yml) | Verified / rechecked 2026-12-09 |
| [agile-2027](../src/data/opportunities/conferences/agile-2027.yml) | Verified / rechecked 2026-12-09 |
| [agu-2027](../src/data/opportunities/conferences/agu-2027.yml) | Verified / rechecked 2026-12-09 |
| [aogs-2027](../src/data/opportunities/conferences/aogs-2027.yml) | Verified / rechecked 2026-12-09 |
| [cagis-2026](../src/data/opportunities/conferences/cagis-2026.yml) | Verified / rechecked 2026-12-09 |
| [chi-2027](../src/data/opportunities/conferences/chi-2027.yml) | Verified / rechecked 2026-12-09 |
| [cosit-2026](../src/data/opportunities/conferences/cosit-2026.yml) | Verified / rechecked 2026-12-09 |
| [cpgis-2027](../src/data/opportunities/conferences/cpgis-2027.yml) | Verified / rechecked 2026-12-09 |
| [cupum-2027](../src/data/opportunities/conferences/cupum-2027.yml) | Verified / rechecked 2026-12-09 |
| [cvpr-2027](../src/data/opportunities/conferences/cvpr-2027.yml) | Verified / rechecked 2026-12-09 |
| [earsel-2027](../src/data/opportunities/conferences/earsel-2027.yml) | Verified + corrected 2026-12-09 |
| [egu-2027](../src/data/opportunities/conferences/egu-2027.yml) | Verified / rechecked 2026-12-09 |
| [foss4g-2026](../src/data/opportunities/conferences/foss4g-2026.yml) | Verified / rechecked 2026-12-09 |
| [foss4g-2027](../src/data/opportunities/conferences/foss4g-2027.yml) | Verified + corrected 2026-12-09 |
| [geo-week-2027](../src/data/opportunities/conferences/geo-week-2027.yml) | Verified / rechecked 2026-12-09 |
| [geoai-2027](../src/data/opportunities/conferences/geoai-2027.yml) | Verified / rechecked 2026-12-09 |
| [geoinformatics-research-days-2027](../src/data/opportunities/conferences/geoinformatics-research-days-2027.yml) | Verified + milestone set completed 2026-12-09 |
| [geomorphometry-2027](../src/data/opportunities/conferences/geomorphometry-2027.yml) | Verified + corrected 2026-12-09 |
| [geoprocessing-2027](../src/data/opportunities/conferences/geoprocessing-2027.yml) | Verified / rechecked 2026-12-09 |
| [gis-ostrava-2027](../src/data/opportunities/conferences/gis-ostrava-2027.yml) | Verified / rechecked 2026-12-09 |
| [giscience-2027](../src/data/opportunities/conferences/giscience-2027.yml) | Verified / rechecked 2026-12-09 |
| [gisruk-2027](../src/data/opportunities/conferences/gisruk-2027.yml) | Verified / rechecked 2026-12-09 |
| [gistam-2027](../src/data/opportunities/conferences/gistam-2027.yml) | Verified / rechecked 2026-12-09 |
| [icc-2027](../src/data/opportunities/conferences/icc-2027.yml) | Verified + corrected 2026-12-09 |
| [iccv-2027](../src/data/opportunities/conferences/iccv-2027.yml) | Verified + workshop/demo deadlines added 2026-12-09 |
| [iclr-2027](../src/data/opportunities/conferences/iclr-2027.yml) | Verified / rechecked 2026-12-09 |
| [icml-2027](../src/data/opportunities/conferences/icml-2027.yml) | Verified / rechecked 2026-12-09 |
| [igarss-2027](../src/data/opportunities/conferences/igarss-2027.yml) | Verified / rechecked 2026-12-09 |
| [iocgm-2027](../src/data/opportunities/conferences/iocgm-2027.yml) | Verified / rechecked 2026-12-09 |
| [isprs-geospatial-week-2027](../src/data/opportunities/conferences/isprs-geospatial-week-2027.yml) | Verified / rechecked 2026-12-09 |
| [iugg-2027](../src/data/opportunities/conferences/iugg-2027.yml) | Verified / rechecked 2026-12-09 |
| [jisdm-2027](../src/data/opportunities/conferences/jisdm-2027.yml) | Verified / rechecked 2026-12-09 |
| [jurse-2027](../src/data/opportunities/conferences/jurse-2027.yml) | Verified / rechecked 2026-12-09 |
| [kdd-2027](../src/data/opportunities/conferences/kdd-2027.yml) | Verified + corrected 2026-12-09 |
| [lbs-2026](../src/data/opportunities/conferences/lbs-2026.yml) | Verified / rechecked 2026-12-09 |
| [migars-2027](../src/data/opportunities/conferences/migars-2027.yml) | Verified + corrected 2026-12-09 |
| [neurips-2027](../src/data/opportunities/conferences/neurips-2027.yml) | Verified / rechecked 2026-12-09 |
| [sigspatial-2026](../src/data/opportunities/conferences/sigspatial-2026.yml) | Verified / rechecked 2026-12-09 |
| [silvilaser-2027](../src/data/opportunities/conferences/silvilaser-2027.yml) | Verified / rechecked 2026-12-09 |
| [spatial-statistics-2027](../src/data/opportunities/conferences/spatial-statistics-2027.yml) | Verified / rechecked 2026-12-09 |
| [sstd-2027](../src/data/opportunities/conferences/sstd-2027.yml) | Verified + corrected 2026-12-09 |
| [state-of-the-map-2027](../src/data/opportunities/conferences/state-of-the-map-2027.yml) | Verified + corrected 2026-12-09 |
| [ucgis-2027](../src/data/opportunities/conferences/ucgis-2027.yml) | Verified / rechecked 2026-12-09 |

### Workshops

| Record | Outcome |
| --- | --- |
| [agri-ai-2027](../src/data/opportunities/workshops/agri-ai-2027.yml) | Verified + corrected 2026-12-09 |
| [astad-2027](../src/data/opportunities/workshops/astad-2027.yml) | Verified / rechecked 2026-12-09 |
| [fosdem-geospatial-2027](../src/data/opportunities/workshops/fosdem-geospatial-2027.yml) | Verified / rechecked 2026-12-09 |
| [geoai-2026](../src/data/opportunities/workshops/geoai-2026.yml) | Verified / rechecked 2026-12-09 |
| [gsr-vlm-2027](../src/data/opportunities/workshops/gsr-vlm-2027.yml) | Verified + corrected 2026-12-09 |
| [human-centric-agms-2027](../src/data/opportunities/workshops/human-centric-agms-2027.yml) | Verified + corrected 2026-12-09 |

### Journal special issues

| Record | Outcome |
| --- | --- |
| [annals-gis-geographical-principles-2026](../src/data/opportunities/special-issues/annals-gis-geographical-principles-2026.yml) | Verified / rechecked 2026-12-09 |
| [applied-sciences-geoai-rainfall-geohazard-risk-2027](../src/data/opportunities/special-issues/applied-sciences-geoai-rainfall-geohazard-risk-2027.yml) | Verified / rechecked 2026-12-09 |
| [bdes-geoai-earth-surface-environmental-change-2027](../src/data/opportunities/special-issues/bdes-geoai-earth-surface-environmental-change-2027.yml) | Verified / rechecked 2026-12-09 |
| [ceus-digital-twins-ai-healthy-sustainable-cities-2025](../src/data/opportunities/special-issues/ceus-digital-twins-ai-healthy-sustainable-cities-2025.yml) | Verified / rechecked 2026-12-09 |
| [ceus-geoai-spatial-data-science-fire-research-2026](../src/data/opportunities/special-issues/ceus-geoai-spatial-data-science-fire-research-2026.yml) | Verified / rechecked 2026-12-09 |
| [ceus-open-urban-data-science-2026](../src/data/opportunities/special-issues/ceus-open-urban-data-science-2026.yml) | Verified / rechecked 2026-12-09 |
| [environments-geoai-foundation-model-earth-observation-2027](../src/data/opportunities/special-issues/environments-geoai-foundation-model-earth-observation-2027.yml) | Verified / rechecked 2026-12-09 |
| [epb-geogames-2026](../src/data/opportunities/special-issues/epb-geogames-2026.yml) | Verified / rechecked 2026-12-09 |
| [epb-novel-approaches-15-minute-city-2026](../src/data/opportunities/special-issues/epb-novel-approaches-15-minute-city-2026.yml) | Verified + corrected 2026-12-09 |
| [frontiers-multimodal-mobility-data-ai-transport-2027](../src/data/opportunities/special-issues/frontiers-multimodal-mobility-data-ai-transport-2027.yml) | Verified / rechecked 2026-12-09 |
| [gisrs-swot-surface-water-hydrology-2027](../src/data/opportunities/special-issues/gisrs-swot-surface-water-hydrology-2027.yml) | Verified / rechecked 2026-12-09 |
| [gisrs-urban-remote-sensing-environment-2027](../src/data/opportunities/special-issues/gisrs-urban-remote-sensing-environment-2027.yml) | Verified / rechecked 2026-12-09 |
| [gisrs-vlm-remote-sensing-imagery-2027](../src/data/opportunities/special-issues/gisrs-vlm-remote-sensing-imagery-2027.yml) | Verified / rechecked 2026-12-09 |
| [gsis-spatiotemporal-intelligence-foundation-models-2027](../src/data/opportunities/special-issues/gsis-spatiotemporal-intelligence-foundation-models-2027.yml) | Verified / rechecked 2026-12-09 |
| [ijde-advancing-geoai-2026](../src/data/opportunities/special-issues/ijde-advancing-geoai-2026.yml) | Verified + corrected 2026-12-09 |
| [ijde-urban-environmental-intelligence-2027](../src/data/opportunities/special-issues/ijde-urban-environmental-intelligence-2027.yml) | Verified / rechecked 2026-12-09 |
| [ijgi-3d-gis-comprehensive-model-2027](../src/data/opportunities/special-issues/ijgi-3d-gis-comprehensive-model-2027.yml) | Verified / rechecked 2026-12-09 |
| [ijgi-equitable-geospatial-intelligence-2027](../src/data/opportunities/special-issues/ijgi-equitable-geospatial-intelligence-2027.yml) | Verified / rechecked 2026-12-09 |
| [ijgi-geoai-digital-twins-resilient-urban-environments-2027](../src/data/opportunities/special-issues/ijgi-geoai-digital-twins-resilient-urban-environments-2027.yml) | Verified / rechecked 2026-12-09 |
| [ijgi-geoinformation-urban-sustainability-2027](../src/data/opportunities/special-issues/ijgi-geoinformation-urban-sustainability-2027.yml) | Verified / rechecked 2026-12-09 |
| [ijgi-geospatial-databases-models-ai-urban-science-2026](../src/data/opportunities/special-issues/ijgi-geospatial-databases-models-ai-urban-science-2026.yml) | Verified / rechecked 2026-12-09 |
| [ijgi-geospatial-optimization-intelligent-algorithms-2027](../src/data/opportunities/special-issues/ijgi-geospatial-optimization-intelligent-algorithms-2027.yml) | Verified / rechecked 2026-12-09 |
| [ijgi-indoor-mapping-location-knowledge-services-2027](../src/data/opportunities/special-issues/ijgi-indoor-mapping-location-knowledge-services-2027.yml) | Verified / rechecked 2026-12-09 |
| [ijgi-innovative-mobility-smart-cities-2026](../src/data/opportunities/special-issues/ijgi-innovative-mobility-smart-cities-2026.yml) | Verified / rechecked 2026-12-09 |
| [ijgi-living-spaces-2026](../src/data/opportunities/special-issues/ijgi-living-spaces-2026.yml) | Verified / rechecked 2026-12-09 |
| [ijgi-llm4gis-2026](../src/data/opportunities/special-issues/ijgi-llm4gis-2026.yml) | Verified / rechecked 2026-12-09 |
| [ijgi-spatial-data-science-knowledge-discovery-2027](../src/data/opportunities/special-issues/ijgi-spatial-data-science-knowledge-discovery-2027.yml) | Verified / rechecked 2026-12-09 |
| [ijgi-urban-digital-twins-2026](../src/data/opportunities/special-issues/ijgi-urban-digital-twins-2026.yml) | Verified / rechecked 2026-12-09 |
| [ijgis-critical-challenges-geoai-2026](../src/data/opportunities/special-issues/ijgis-critical-challenges-geoai-2026.yml) | Verified / rechecked 2026-12-09 |
| [ijgis-ethics-geospatial-ai-2026](../src/data/opportunities/special-issues/ijgis-ethics-geospatial-ai-2026.yml) | Verified / rechecked 2026-12-09 |
| [jpcch-geocomputation-geoai-community-health-2027](../src/data/opportunities/special-issues/jpcch-geocomputation-geoai-community-health-2027.yml) | Verified / rechecked 2026-12-09 |
| [jstars-ai-remote-sensing-image-compression-2027](../src/data/opportunities/special-issues/jstars-ai-remote-sensing-image-compression-2027.yml) | Verified / rechecked 2026-12-09 |
| [jstars-ap-garss-2026-special-issue-2027](../src/data/opportunities/special-issues/jstars-ap-garss-2026-special-issue-2027.yml) | Verified / rechecked 2026-12-09 |
| [jstars-embodied-agentic-uav-extreme-environments-2027](../src/data/opportunities/special-issues/jstars-embodied-agentic-uav-extreme-environments-2027.yml) | Verified / rechecked 2026-12-09 |
| [jstars-foundation-models-agents-earth-observation-2026](../src/data/opportunities/special-issues/jstars-foundation-models-agents-earth-observation-2026.yml) | Verified / rechecked 2026-12-09 |
| [jstars-foundation-models-water-resources-2027](../src/data/opportunities/special-issues/jstars-foundation-models-water-resources-2027.yml) | Verified / rechecked 2026-12-09 |
| [jstars-generalist-specialist-model-synergy-2027](../src/data/opportunities/special-issues/jstars-generalist-specialist-model-synergy-2027.yml) | Verified / rechecked 2026-12-09 |
| [jstars-hyperspectral-image-processing-interpretation-2027](../src/data/opportunities/special-issues/jstars-hyperspectral-image-processing-interpretation-2027.yml) | Verified / rechecked 2026-12-09 |
| [jstars-igarss-2026-special-issue-2027](../src/data/opportunities/special-issues/jstars-igarss-2026-special-issue-2027.yml) | Verified / rechecked 2026-12-09 |
| [jstars-microwave-remote-sensing-cryosphere-2026](../src/data/opportunities/special-issues/jstars-microwave-remote-sensing-cryosphere-2026.yml) | Verified / rechecked 2026-12-09 |
| [jstars-multisource-multimodal-remote-sensing-2027](../src/data/opportunities/special-issues/jstars-multisource-multimodal-remote-sensing-2027.yml) | Verified / rechecked 2026-12-09 |
| [jstars-open-world-earth-observation-2027](../src/data/opportunities/special-issues/jstars-open-world-earth-observation-2027.yml) | Verified / rechecked 2026-12-09 |
| [jstars-resource-constrained-multimodal-foundation-models-2027](../src/data/opportunities/special-issues/jstars-resource-constrained-multimodal-foundation-models-2027.yml) | Verified / rechecked 2026-12-09 |
| [jstars-vlm-semantic-reasoning-remote-sensing-2026](../src/data/opportunities/special-issues/jstars-vlm-semantic-reasoning-remote-sensing-2026.yml) | Verified / rechecked 2026-12-09 |
| [npj-digital-public-health-geospatial-ai-2027](../src/data/opportunities/special-issues/npj-digital-public-health-geospatial-ai-2027.yml) | Verified / rechecked 2026-12-09 |
| [remote-sensing-deep-learning-foundation-models-hyperspectral-2027](../src/data/opportunities/special-issues/remote-sensing-deep-learning-foundation-models-hyperspectral-2027.yml) | Verified / rechecked 2026-12-09 |
| [remote-sensing-foundation-model-multimodal-data-fusion-2027](../src/data/opportunities/special-issues/remote-sensing-foundation-model-multimodal-data-fusion-2027.yml) | Verified / rechecked 2026-12-09 |
| [scientific-reports-geospatial-climate-resilient-settlements-2027](../src/data/opportunities/special-issues/scientific-reports-geospatial-climate-resilient-settlements-2027.yml) | Verified / rechecked 2026-12-09 |
| [scientific-reports-geospatial-data-science-2027](../src/data/opportunities/special-issues/scientific-reports-geospatial-data-science-2027.yml) | Verified / rechecked 2026-12-09 |
| [tgis-autonomous-gis-2027](../src/data/opportunities/special-issues/tgis-autonomous-gis-2027.yml) | Verified / rechecked 2026-12-09 |
| [tgis-disease-outbreaks-healthcare-resource-allocation-2026](../src/data/opportunities/special-issues/tgis-disease-outbreaks-healthcare-resource-allocation-2026.yml) | Verified + corrected 2026-12-09 |
| [tgis-geo-agentic-ai-2027](../src/data/opportunities/special-issues/tgis-geo-agentic-ai-2027.yml) | Verified / rechecked 2026-12-09 |
| [tgis-geohazard-technologies-2026](../src/data/opportunities/special-issues/tgis-geohazard-technologies-2026.yml) | Verified + corrected 2026-12-09 |
| [tgis-giscience-education-2027](../src/data/opportunities/special-issues/tgis-giscience-education-2027.yml) | Verified / rechecked 2026-12-09 |
| [tgis-human-behavior-urban-environments-ai-2026](../src/data/opportunities/special-issues/tgis-human-behavior-urban-environments-ai-2026.yml) | Verified + corrected 2026-12-09 |
| [tgis-spatial-data-sharing-governance-2026](../src/data/opportunities/special-issues/tgis-spatial-data-sharing-governance-2026.yml) | Verified / rechecked 2026-12-09 |
| [tgis-spatiotemporal-big-data-planning-2027](../src/data/opportunities/special-issues/tgis-spatiotemporal-big-data-planning-2027.yml) | Verified / rechecked 2026-12-09 |
| [tus-active-sensing-cities-2026](../src/data/opportunities/special-issues/tus-active-sensing-cities-2026.yml) | Verified / rechecked 2026-12-09 |
| [tus-ai-transportation-human-mobility-2026](../src/data/opportunities/special-issues/tus-ai-transportation-human-mobility-2026.yml) | Verified / rechecked 2026-12-09 |
| [tus-behavioral-resilience-extreme-weather-2026](../src/data/opportunities/special-issues/tus-behavioral-resilience-extreme-weather-2026.yml) | Verified / rechecked 2026-12-09 |
| [tus-geoai-urban-dynamics-2026](../src/data/opportunities/special-issues/tus-geoai-urban-dynamics-2026.yml) | Verified / rechecked 2026-12-09 |
| [tus-geoai-urban-sustainability-2026](../src/data/opportunities/special-issues/tus-geoai-urban-sustainability-2026.yml) | Verified / rechecked 2026-12-09 |
| [tus-science-new-cities-2026](../src/data/opportunities/special-issues/tus-science-new-cities-2026.yml) | Verified / rechecked 2026-12-09 |
| [tus-sensing-built-environment-2026](../src/data/opportunities/special-issues/tus-sensing-built-environment-2026.yml) | Verified / rechecked 2026-12-09 |
| [tus-sensing-world-heritage-cities-2026](../src/data/opportunities/special-issues/tus-sensing-world-heritage-cities-2026.yml) | Verified / rechecked 2026-12-09 |
| [tus-shifting-urban-lives-2026](../src/data/opportunities/special-issues/tus-shifting-urban-lives-2026.yml) | Verified / rechecked 2026-12-09 |
| [tus-shrinking-cities-data-intelligence-2026](../src/data/opportunities/special-issues/tus-shrinking-cities-data-intelligence-2026.yml) | Verified / rechecked 2026-12-09 |
| [tus-spatiotemporal-data-mining-social-sensing-2026](../src/data/opportunities/special-issues/tus-spatiotemporal-data-mining-social-sensing-2026.yml) | Verified / rechecked 2026-12-09 |
| [tus-spatiotemporal-intelligence-city-management-2026](../src/data/opportunities/special-issues/tus-spatiotemporal-intelligence-city-management-2026.yml) | Verified / rechecked 2026-12-09 |
| [tus-transport-human-mobility-2026](../src/data/opportunities/special-issues/tus-transport-human-mobility-2026.yml) | Verified / rechecked 2026-12-09 |
| [tus-urban-artificial-intelligence-2026](../src/data/opportunities/special-issues/tus-urban-artificial-intelligence-2026.yml) | Verified / rechecked 2026-12-09 |
| [tus-virtual-real-behaviours-2026](../src/data/opportunities/special-issues/tus-virtual-real-behaviours-2026.yml) | Verified / rechecked 2026-12-09 |

### Recruitment

| Record | Outcome |
| --- | --- |
| [ait-satellite-remote-sensing-infrastructure-phd-2026](../src/data/opportunities/positions/ait-satellite-remote-sensing-infrastructure-phd-2026.yml) | Verified / rechecked 2026-12-09 |
| [alabama-environmental-physical-geography-assistant-professor-2026](../src/data/opportunities/positions/alabama-environmental-physical-geography-assistant-professor-2026.yml) | Verified / rechecked 2026-12-09 |
| [cincinnati-geoai-gis-assistant-professor-2026](../src/data/opportunities/positions/cincinnati-geoai-gis-assistant-professor-2026.yml) | Verified / rechecked 2026-12-09 |
| [colgate-climate-science-geography-assistant-professor-2026](../src/data/opportunities/positions/colgate-climate-science-geography-assistant-professor-2026.yml) | Verified / rechecked 2026-12-09 |
| [cornell-dare-machine-learning-remote-sensing-infrastructure-postdoc-2026](../src/data/opportunities/positions/cornell-dare-machine-learning-remote-sensing-infrastructure-postdoc-2026.yml) | Verified / rechecked 2026-12-09 |
| [cpp-applied-geospatial-analysis-plant-sciences-faculty-2026](../src/data/opportunities/positions/cpp-applied-geospatial-analysis-plant-sciences-faculty-2026.yml) | Verified / rechecked 2026-12-09 |
| [cpp-criminology-gis-spatial-analysis-assistant-professor-2026](../src/data/opportunities/positions/cpp-criminology-gis-spatial-analysis-assistant-professor-2026.yml) | Verified / rechecked 2026-12-09 |
| [cpp-geological-sciences-remote-sensing-gis-faculty-2026](../src/data/opportunities/positions/cpp-geological-sciences-remote-sensing-gis-faculty-2026.yml) | Verified / rechecked 2026-12-09 |
| [cpp-uas-autonomy-gis-assistant-professor-2026](../src/data/opportunities/positions/cpp-uas-autonomy-gis-assistant-professor-2026.yml) | Verified + corrected 2026-12-09 |
| [csuf-physical-geography-assistant-professor-2026](../src/data/opportunities/positions/csuf-physical-geography-assistant-professor-2026.yml) | Verified / rechecked 2026-12-09 |
| [cuhk-iseis-geospatial-ai-remote-sensing-research-assistant-professor-2026](../src/data/opportunities/positions/cuhk-iseis-geospatial-ai-remote-sensing-research-assistant-professor-2026.yml) | Verified / rechecked 2026-12-09 |
| [dlr-geoai-multilingual-geoparsing-researcher-2026](../src/data/opportunities/positions/dlr-geoai-multilingual-geoparsing-researcher-2026.yml) | Rechecked but unresolved; prior `last_verified` retained |
| [ethz-3d-scene-reconstruction-digital-twins-phd-2026](../src/data/opportunities/positions/ethz-3d-scene-reconstruction-digital-twins-phd-2026.yml) | Verified / rechecked 2026-12-09 |
| [gwu-geography-environmental-change-assistant-professor-2026](../src/data/opportunities/positions/gwu-geography-environmental-change-assistant-professor-2026.yml) | Verified / rechecked 2026-12-09 |
| [harvard-remote-sensing-biodiversity-land-surface-tenure-track-2026](../src/data/opportunities/positions/harvard-remote-sensing-biodiversity-land-surface-tenure-track-2026.yml) | Verified / rechecked 2026-12-09 |
| [heigit-humanitarian-geoai-senior-machine-learning-engineer-2026](../src/data/opportunities/positions/heigit-humanitarian-geoai-senior-machine-learning-engineer-2026.yml) | Verified / rechecked 2026-12-09 |
| [hku-iearth-geospatial-ai-earth-observation-postdoc-research-assistants-2026](../src/data/opportunities/positions/hku-iearth-geospatial-ai-earth-observation-postdoc-research-assistants-2026.yml) | Verified / rechecked 2026-12-09 |
| [hku-transport-urban-spatial-data-science-postdoc-2026](../src/data/opportunities/positions/hku-transport-urban-spatial-data-science-postdoc-2026.yml) | Verified / rechecked 2026-12-09 |
| [hkust-gz-3d-gis-cim-ai-recruitment-2026](../src/data/opportunities/positions/hkust-gz-3d-gis-cim-ai-recruitment-2026.yml) | Verified / rechecked 2026-12-09 |
| [idaho-health-geography-gis-assistant-professor-2026](../src/data/opportunities/positions/idaho-health-geography-gis-assistant-professor-2026.yml) | Verified / rechecked 2026-12-09 |
| [kth-geospatial-ai-earth-observation-postdoctoral-researcher-2026](../src/data/opportunities/positions/kth-geospatial-ai-earth-observation-postdoctoral-researcher-2026.yml) | Rechecked but unresolved; prior `last_verified` retained |
| [kth-urban-regional-studies-gis-postdoc-2026](../src/data/opportunities/positions/kth-urban-regional-studies-gis-postdoc-2026.yml) | Verified / rechecked 2026-12-09 |
| [mit-senseable-dubai-postdoc-2026](../src/data/opportunities/positions/mit-senseable-dubai-postdoc-2026.yml) | Verified / rechecked 2026-12-09 |
| [ncsu-geospatial-analytics-funded-phd-2026](../src/data/opportunities/positions/ncsu-geospatial-analytics-funded-phd-2026.yml) | Verified / rechecked 2026-12-09 |
| [oulu-peatland-restoration-hydrology-remote-sensing-phd-2026](../src/data/opportunities/positions/oulu-peatland-restoration-hydrology-remote-sensing-phd-2026.yml) | Verified / rechecked 2026-12-09 |
| [oxford-intelligent-earth-ai-environment-cdt-phd-2027](../src/data/opportunities/positions/oxford-intelligent-earth-ai-environment-cdt-phd-2027.yml) | Verified / rechecked 2026-12-09 |
| [polyu-gift-geospatial-transport-phd-2026](../src/data/opportunities/positions/polyu-gift-geospatial-transport-phd-2026.yml) | Verified / rechecked 2026-12-09 |
| [polyu-low-altitude-remote-sensing-research-assistant-professor-2026](../src/data/opportunities/positions/polyu-low-altitude-remote-sensing-research-assistant-professor-2026.yml) | Verified / rechecked 2026-12-09 |
| [polyu-satellite-positioning-research-assistant-professor-2026](../src/data/opportunities/positions/polyu-satellite-positioning-research-assistant-professor-2026.yml) | Verified / rechecked 2026-12-09 |
| [polyu-smart-cities-urban-informatics-research-assistant-professor-2026](../src/data/opportunities/positions/polyu-smart-cities-urban-informatics-research-assistant-professor-2026.yml) | Verified / rechecked 2026-12-09 |
| [polyu-space-edge-computing-research-assistant-professor-2026](../src/data/opportunities/positions/polyu-space-edge-computing-research-assistant-professor-2026.yml) | Verified / rechecked 2026-12-09 |
| [polyu-urban-climate-remote-sensing-geoai-postdocs-2026](../src/data/opportunities/positions/polyu-urban-climate-remote-sensing-geoai-postdocs-2026.yml) | Verified / rechecked 2026-12-09 |
| [sjsu-urban-regional-spatial-data-analysis-assistant-professor-2026](../src/data/opportunities/positions/sjsu-urban-regional-spatial-data-analysis-assistant-professor-2026.yml) | Verified / rechecked 2026-12-09 |
| [south-dakota-mines-gis-teaching-faculty-2026](../src/data/opportunities/positions/south-dakota-mines-gis-teaching-faculty-2026.yml) | Verified / rechecked 2026-12-09 |
| [sron-atmospheric-satellite-remote-sensing-postdoc-2026](../src/data/opportunities/positions/sron-atmospheric-satellite-remote-sensing-postdoc-2026.yml) | Verified / rechecked 2026-12-09 |
| [stanford-climate-science-assistant-professor-2026](../src/data/opportunities/positions/stanford-climate-science-assistant-professor-2026.yml) | Verified / rechecked 2026-12-09 |
| [ttu-earth-observation-ai-phd-2026](../src/data/opportunities/positions/ttu-earth-observation-ai-phd-2026.yml) | Verified / rechecked 2026-12-09 |
| [tugraz-geoinformation-phd-2026](../src/data/opportunities/positions/tugraz-geoinformation-phd-2026.yml) | Verified / rechecked 2026-12-09 |
| [turku-forest-biodiversity-remote-sensing-postdoc-2026](../src/data/opportunities/positions/turku-forest-biodiversity-remote-sensing-postdoc-2026.yml) | Verified / rechecked 2026-12-09 |
| [uci-hydrology-remote-sensing-postdoc-2026](../src/data/opportunities/positions/uci-hydrology-remote-sensing-postdoc-2026.yml) | Verified / rechecked 2026-12-09 |
| [ucl-spacetimelab-spatiotemporal-geoai-phd-2027](../src/data/opportunities/positions/ucl-spacetimelab-spatiotemporal-geoai-phd-2027.yml) | Verified + current application route updated 2026-12-09 |
| [uf-coastal-water-remote-sensing-geospatial-analysis-assistant-professor-2026](../src/data/opportunities/positions/uf-coastal-water-remote-sensing-geospatial-analysis-assistant-professor-2026.yml) | Verified / rechecked 2026-12-09 |
| [uf-gator-dggs-postdoc-2026](../src/data/opportunities/positions/uf-gator-dggs-postdoc-2026.yml) | Verified / rechecked 2026-12-09 |
| [uf-gator-geoai-dggs-phd-2026](../src/data/opportunities/positions/uf-gator-geoai-dggs-phd-2026.yml) | Verified / rechecked 2026-12-09 |
| [uf-remote-sensing-assistant-associate-professor-2026](../src/data/opportunities/positions/uf-remote-sensing-assistant-associate-professor-2026.yml) | Verified / rechecked 2026-12-09 |
| [uh-manoa-spatial-statistics-geoai-assistant-professor-2026](../src/data/opportunities/positions/uh-manoa-spatial-statistics-geoai-assistant-professor-2026.yml) | Verified / rechecked 2026-12-09 |
| [uiuc-geoai-geospatial-computing-phd-2026](../src/data/opportunities/positions/uiuc-geoai-geospatial-computing-phd-2026.yml) | Verified / rechecked 2026-12-09 |
| [uliege-earth-system-modelling-remote-sensing-faculty-2026](../src/data/opportunities/positions/uliege-earth-system-modelling-remote-sensing-faculty-2026.yml) | Verified / rechecked 2026-12-09 |
| [umass-amherst-remote-sensing-systems-assistant-professor-2026](../src/data/opportunities/positions/umass-amherst-remote-sensing-systems-assistant-professor-2026.yml) | Verified / rechecked 2026-12-09 |
| [umd-coastal-geomorphology-remote-sensing-phd-2026](../src/data/opportunities/positions/umd-coastal-geomorphology-remote-sensing-phd-2026.yml) | Verified / rechecked 2026-12-09 |
| [umd-land-modeling-satellite-data-assimilation-postdoc-2026](../src/data/opportunities/positions/umd-land-modeling-satellite-data-assimilation-postdoc-2026.yml) | Verified / rechecked 2026-12-09 |
| [umd-satellite-data-geospatial-visualization-software-developer-2026](../src/data/opportunities/positions/umd-satellite-data-geospatial-visualization-software-developer-2026.yml) | Verified / rechecked 2026-12-09 |
| [uncg-urban-economic-geography-assistant-professor-2026](../src/data/opportunities/positions/uncg-urban-economic-geography-assistant-professor-2026.yml) | Verified / rechecked 2026-12-09 |
| [uottawa-urban-sustainability-assistant-professor-2026](../src/data/opportunities/positions/uottawa-urban-sustainability-assistant-professor-2026.yml) | Verified / rechecked 2026-12-09 |
| [upei-hydroterra-ai-earth-observation-environmental-data-science-phd-2026](../src/data/opportunities/positions/upei-hydroterra-ai-earth-observation-environmental-data-science-phd-2026.yml) | Verified / rechecked 2026-12-09 |
| [uq-grainbelt-earth-observation-spatiotemporal-forecasting-phd-2027](../src/data/opportunities/positions/uq-grainbelt-earth-observation-spatiotemporal-forecasting-phd-2027.yml) | Verified / rechecked 2026-12-09 |
| [usask-gig-cities-geoai-urban-heat-phd-2026](../src/data/opportunities/positions/usask-gig-cities-geoai-urban-heat-phd-2026.yml) | Verified / rechecked 2026-12-09 |
| [usc-applied-gis-instructor-2026](../src/data/opportunities/positions/usc-applied-gis-instructor-2026.yml) | Verified / rechecked 2026-12-09 |
| [usc-geospatial-data-science-instructor-2026](../src/data/opportunities/positions/usc-geospatial-data-science-instructor-2026.yml) | Verified / rechecked 2026-12-09 |
| [usc-giscience-assistant-professor-2026](../src/data/opportunities/positions/usc-giscience-assistant-professor-2026.yml) | Verified / rechecked 2026-12-09 |
| [ut-austin-geoai-phd-2026](../src/data/opportunities/positions/ut-austin-geoai-phd-2026.yml) | Verified / rechecked 2026-12-09 |
| [utah-state-remote-sensing-geoai-postdoctoral-fellows-2026](../src/data/opportunities/positions/utah-state-remote-sensing-geoai-postdoctoral-fellows-2026.yml) | Rechecked but unresolved; prior `last_verified` retained |
| [utoronto-geographic-data-science-teaching-faculty-2026](../src/data/opportunities/positions/utoronto-geographic-data-science-teaching-faculty-2026.yml) | Verified / rechecked 2026-12-09 |
| [utoronto-urban-environmental-remote-sensing-assistant-professor-2026](../src/data/opportunities/positions/utoronto-urban-environmental-remote-sensing-assistant-professor-2026.yml) | Verified / rechecked 2026-12-09 |
| [uzh-glacier-ice-rheology-thermodynamics-phd-2026](../src/data/opportunities/positions/uzh-glacier-ice-rheology-thermodynamics-phd-2026.yml) | Verified / rechecked 2026-12-09 |
| [virginia-tech-geoai-phd-2026](../src/data/opportunities/positions/virginia-tech-geoai-phd-2026.yml) | Verified / rechecked 2026-12-09 |
| [wsl-dense-green-health-urban-gis-environmental-social-science-postdoc-2026](../src/data/opportunities/positions/wsl-dense-green-health-urban-gis-environmental-social-science-postdoc-2026.yml) | Verified / rechecked 2026-12-09 |
| [wsl-hydrasense-forest-water-optical-microwave-remote-sensing-postdoc-2026](../src/data/opportunities/positions/wsl-hydrasense-forest-water-optical-microwave-remote-sensing-postdoc-2026.yml) | Verified / rechecked 2026-12-09 |
| [wsl-spatial-planning-qgis-urban-sprawl-research-assistant-2026](../src/data/opportunities/positions/wsl-spatial-planning-qgis-urban-sprawl-research-assistant-2026.yml) | Verified / rechecked 2026-12-09 |


## Verification policy retained

A passed review/priority date is not treated as proof of recruitment closure when a current employer source still states open until filled, continuing review, or discretionary late review. Conversely, a hard final cutoff plus current closure/disappearance evidence is sufficient to remove a recruitment entry. For conferences and journal calls, passed deadlines are normally retained as historical records rather than deleted.

This document supersedes the earlier same-day partial-refresh note. The preceding complete baseline remains [27 November 2026](verification-refresh-2026-11-27.md).
