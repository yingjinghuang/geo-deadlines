# GeoDeadlines agent maintenance workflow

This file is the default operating procedure for AI agents maintaining the GeoDeadlines repository.

When the repository owner asks to **update**, **refresh**, **check**, **clean**, or **search for new deadlines**, do not require them to restate the workflow below. Apply it automatically unless the request is explicitly scoped to a subset of records.

For data-format and contribution rules, also read [CONTRIBUTING.md](CONTRIBUTING.md).

## Core principle

Accuracy, current official evidence, and honest uncertainty are more important than catalog size.

A complete maintenance pass has two distinct parts:

1. **Refresh the existing live catalog** against current primary sources.
2. **Run a new discovery sweep** for relevant opportunities that are not already tracked.

Do not stop after only one of these phases unless the user explicitly asks for a partial update.

---

## 1. Start with repository state and inventory

Before editing data:

1. Read the current branch head and repository status.
2. Enumerate all YAML records under:
   - `src/data/opportunities/conferences/`
   - `src/data/opportunities/workshops/`
   - `src/data/opportunities/special-issues/`
   - `src/data/opportunities/positions/`
3. Run or inspect the equivalent of:
   - `npm run audit:freshness`
   - `npm run validate`
4. Record the starting counts by category and total.
5. Check the latest dated refresh/discovery report in `docs/`.

A freshness timestamp is only a triage signal. It is **not** proof that a deadline is still correct.

---

## 2. Refresh every existing record

A full refresh means every live record receives an item-by-item outcome.

For each record, open the best current **official or primary source** and verify:

- whether the opportunity/call still exists;
- whether it is open, closed, rolling, archived, or not yet open;
- every currently published submission/application milestone;
- extensions, postponements, reopenings, and new rounds/cycles;
- exact time and timezone where published;
- event dates and location for conferences/workshops;
- registration, notification, camera-ready, proposal, demo, tutorial, and other relevant milestones;
- current employer/publisher/organizer status.

### Source priority

Use this order where possible:

1. official organizer / university HR / publisher page;
2. official department, lab, PI, institutional announcement, or publisher CFP index;
3. official society-hosted PDF or archived official call;
4. secondary source only as a discovery lead.

Do not use a search snippet, aggregator, mailing list, or repost as the canonical source when a first-party source exists.

If a page is difficult to index but visibly accessible in a browser, inspect the page itself before declaring it unresolved.

### Do not bulk-bump verification dates

Update `last_verified` only after actually reviewing the source for that record.

Never advance every timestamp simply because a refresh was requested.

---

## 3. Outcome rules

Every existing record should end the refresh in one of these states:

### Verified unchanged

The current primary source confirms the stored data.

- Keep deadlines unchanged.
- Set `last_verified` to the current review date.
- Improve notes when needed to explain source semantics.

### Verified corrected

The source shows a changed or newly published value.

Examples:

- deadline extension;
- new submission round;
- newly published workshop/tutorial/demo deadline;
- corrected event dates;
- new registration or notification milestone.

Update the YAML and set `last_verified`.

### Officially TBD

`TBD` is a valid **verified state** when the current official source has not yet announced that deadline.

Do **not** mark a record unresolved merely because its main paper/application deadline is not yet published.

If other milestones are known, store them now.

Example: a conference may have:

- main paper: `TBD`;
- workshop proposal: known;
- demo submission: known.

That record can still be fully verified.

### Historical / archived

Conference, workshop, and journal records may remain after a deadline has passed when the call is useful historical data and still source-supported.

### Recruitment removal

Recruitment is stricter because live cards should remain actionable.

Remove a position from the live catalog when:

- a hard final deadline has passed and no official extension/reopening is found;
- the employer marks it closed/expired/unavailable;
- it disappears from the current employer system and no current official continuation can be established;
- or, after a reasonable official-source recheck, the current status **cannot be confirmed**.

This last rule reflects the repository owner's preference: **do not keep stale unverifiable recruitment records in the live catalog**.

Preserve removed records through Git history and document the reason in the dated audit report.

Do not remove a position merely because:

- a review-begins date passed;
- a first-consideration/priority date passed;
- the official source explicitly says open until filled / rolling;
- or a single URL returns 403 while the position is still listed elsewhere on the official employer site.

---

## 4. Capture all deadlines, not only one

One opportunity can have many meaningful milestones. Store all official milestones that help a user act.

Typical conference/workshop milestones include:

- workshop/tutorial proposal opens;
- workshop/tutorial proposal deadline;
- abstract registration;
- abstract deadline;
- full-paper deadline;
- short-paper/poster deadline;
- demo submission;
- author notification;
- camera-ready;
- early-bird registration;
- presenter registration;
- registration close;
- conference/workshop dates.

Typical position milestones include:

- application opening;
- priority/full-consideration date;
- review-begins date;
- final deadline;
- rolling/open-until-filled state.

Typical special-issue milestones include:

- abstract/expression-of-interest stage;
- invited-manuscript stage;
- final manuscript deadline.

### Same-day milestones

Do not collapse different official tracks in the data merely because they share a date.

For example, Full Paper, Workshop Proposal, Poster, and YIF Abstract can each remain separate YAML deadlines even when two or more occur on the same day.

The UI may later group same-date milestones for display, but the data model should preserve the official distinctions.

### Submission-first semantics

Use the correct `type` so submission deadlines remain actionable in the UI.

Do not let notification, camera-ready, or registration milestones replace the next real submission/application deadline.

---

## 5. Time and timezone rules

Follow the official precision exactly.

If the source gives an exact instant:

```yaml
datetime: "2027-01-18T23:59:00-12:00"
timezone: "AoE"
```

For Anywhere on Earth, store the explicit `-12:00` offset.

If the source gives only a calendar date:

```yaml
datetime: "2027-01-18"
precision: date
timezone: null
```

Never invent 23:59, UTC, local time, or a timezone that the source did not publish.

If two official pages express the same instant in different timezones, store one exact ISO instant and explain the equivalence in the note when useful.

---

## 6. Resolve apparent source conflicts before calling something unresolved

Do not mark a record unresolved too quickly.

Before giving up:

1. inspect the dedicated CFP/dates page;
2. inspect the event homepage;
3. inspect official society/publisher indexes;
4. inspect official PDFs or announcements;
5. distinguish different stages/tracks;
6. distinguish event dates from venue-booking or broader program dates;
7. distinguish a priority date from a hard close;
8. distinguish a lab expression-of-interest from the formal university application route.

Prefer the most specific official source for the specific milestone.

Record genuine remaining conflicts in notes.

Ask the repository owner to manually verify only after reasonable official-source paths have been exhausted.

---

## 7. After refresh, run a global discovery sweep

A substantive update is not complete after cleaning existing records.

Search broadly for **new, relevant deadlines that are not yet in the repository**.

### Shared search terms

Use the following terms in two separate searches, one for conference and workshop calls and one for recruitment. Apply the source and admission rules for each search independently.

- GIScience;
- GeoAI;
- geoinformatics;
- urban analytics;
- mobility.

### Conferences and workshops

Search for current and upcoming calls using the [shared terms](#shared-search-terms) and these additional topics.

- cartography;
- spatial computing;
- spatial databases;
- remote sensing / Earth observation;
- spatial cognition;
- geographic HCI;
- adjacent AI / ML / CV venues with strong geospatial relevance.

Check official organizer pages, society calendars, calls for workshops/tutorials/demos, and newly published 2027/next-cycle dates.

### Recruitment

Search separately for:

- PhD / doctoral / graduate assistantships;
- postdocs / research fellows;
- faculty / tenure-track / lecturer-equivalent research roles;
- research scientist / research software / geospatial engineering roles when clearly relevant.

Search university HR portals, departments, labs, faculty pages, current vacancy indexes, and public PI/lab recruiting announcements.

Use the [shared terms](#shared-search-terms) and these additional keyword families.

- geospatial;
- spatial data science;
- Earth observation;
- remote sensing;
- digital twins;
- spatial statistics;
- geographic information science.

Do not rely only on job titles. Read the description.

### Journal special issues

Review every journal in `src/data/journal-watchlist.yml`.

Also search current publisher CFP indexes for newly launched relevant calls, including GeoAI, multimodal geospatial AI, foundation models, digital twins, remote sensing, Earth observation, spatial data science, urban analytics, mobility, climate, and geospatial intelligence.

### Discovery admission rule

Add a new live record only when:

- it is not already represented in the repository;
- it is materially relevant to GeoDeadlines;
- a current official/primary source supports the opportunity;
- and the deadline/status can be represented honestly.

Secondary sources can identify candidates, but candidates without a stable original source should stay out of the live catalog.

List strong withheld candidates in the dated discovery report.

---

## 8. De-duplicate before adding

Before creating a YAML file, compare against:

- filename slugs;
- titles and short names;
- organizations;
- URLs;
- journal special-issue titles;
- lab/PI opportunities;
- prior Git history when relevant.

A newly discovered page may be:

- an already tracked opportunity with a new deadline;
- another page for the same special issue;
- another round/cycle of the same conference;
- a departmental application date for an existing PI recruitment.

Prefer updating the existing record over creating a duplicate.

---

## 9. Documentation required for every substantive refresh

Create or update dated reports under `docs/`.

A full-catalog refresh report should include:

- starting count;
- final count;
- counts by category;
- verified unchanged;
- verified corrected;
- removed recruitment;
- unresolved records, if any;
- major corrections;
- an item-by-item audit matrix.

A discovery report should include:

- search scope;
- number of new records;
- new records by category;
- existing records updated due to newly published milestones;
- candidates screened but intentionally not added;
- final catalog counts.

Update `README.md` counts and links whenever the catalog size changes.

Do not claim `N/N verified` while live unresolved records remain.

---

## 10. Repository-owner preference for unresolved records

The preferred end state after a full refresh is:

- verified current records;
- source-supported historical conference/workshop/journal records;
- actionable recruitment;
- **zero unexplained unresolved live records**.

For conferences/workshops/special issues, preserve source-supported historical records and use verified `TBD` where appropriate.

For recruitment, if current validity cannot be established from official sources after reasonable effort, remove it from the live catalog and document the removal.

---

## 11. Validation and deployment are part of the task

After edits, run or confirm all of:

```bash
npm run validate
npm run check
npm test
npm run build
```

Then confirm the latest GitHub Actions:

- **Validate** succeeds;
- **Deploy to GitHub Pages** succeeds.

Do not report the maintenance task as complete if the latest data commit fails validation or deployment.

If CI fails:

1. inspect the failing job log;
2. fix the actual error;
3. re-run/trigger through the new commit;
4. confirm success.

Never ignore a failed validation because an earlier commit passed.

---

## 12. Git hygiene

Prefer coherent logical commits instead of one commit per record.

Good examples:

- `data: full-catalog source refresh YYYY-MM-DD`
- `data: global geospatial deadline discovery YYYY-MM-DD`
- `docs: update verification counts after refresh`
- `fix: repair <record> after verification refresh`

Do not overwrite or force-push unrelated work.

When multiple servers or agents may be active, re-read the branch head before writing and avoid assuming the working tree has not moved.

---

## 13. Default completion report to the repository owner

At the end, summarize:

- how many existing records were reviewed;
- how many were corrected;
- how many positions were removed;
- whether any unresolved records remain;
- how many new records were discovered;
- final counts by category;
- the most important newly added or changed deadlines;
- final commit SHA;
- validation/test/build result;
- Pages deployment result.

Do not ask the owner to repeat the workflow next time. This file is the workflow.
