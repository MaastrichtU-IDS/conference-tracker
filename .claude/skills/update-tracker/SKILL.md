---
name: update-tracker
description: Bring the Conference Tracker up to date from official conference websites, through its MCP server. Use for the monthly update run, or when asked to update, check or add particular conferences (e.g. "update ISWC and K-CAP", "add LREC").
---

# Update the Conference Tracker

The tracker (https://conference-tracker.k8s.semanticscience.org) lists the conferences a research group
targets: each *series* (ESWC) has *editions* (ESWC 2027) with key dates and a milestone timeline.
You keep it current by reading official conference pages and writing through the
`conference-tracker` MCP tools (`tracker_*`). Every write goes live at once, is logged with your
token's name and the source you cite, and a person can undo it.

If the `tracker_*` tools are not available, stop and say so. Do not fall back to anything else.

## What to work on

- **Named conferences** ("update ISWC", "add LREC"): just those. A name the tracker doesn't know
  is a new series: add it if it is a real, recurring research conference, and say so in the report.
- **No names (the monthly run):** the to-do list, `tracker_search_series(state="closed")` and
  `tracker_search_series(state="awaiting")`, then the open series whose shown edition has milestones
  marked unverified or "Not specified" that an official page may now settle. Skip series whose
  acronym looks like a test (e.g. TOKENTEST) and mention them in the report.

## For each series

1. `tracker_get_series` first: every edition, milestone and id, and the names used.
2. Find the official site of the edition to show next: the series homepage, the edition's `url`,
   or a web search for "<acronym> <year> call for papers". Read the official site or CFP itself.
   Aggregators (WikiCFP, conference-index sites, ResearchBib) only help you find the official page;
   never cite them, and never record a date found only there.
3. Decide:
   - **Closed** (deadlines passed): if the next edition is announced officially, add it
     (`tracker_add_edition`, year and whatever is published: location, url, dates). An edition
     announced with no dates yet is still worth adding with its location and url.
   - **Awaiting** (edition exists, no deadlines): fill in the dates once the CFP is out.
   - **Open**: correct only what the official page contradicts.
   - Nothing published yet: change nothing, and note it in the report.
4. Write:
   - Key dates on the edition (`tracker_update_edition`: abstract, paper, notify, camera, start,
     end) and the full timeline as milestones (`tracker_add_milestone`), consistent with each other.
   - Reuse the milestone, track and time_basis wording of the series' previous edition. Otherwise use
     "Abstract registration", "Full paper", "Notification", "Camera-ready", "Conference window";
     tracks "Main track", "Workshop proposals", "PhD Symposium", "Event".
   - Deadlines are 23:59 AoE unless the page says otherwise; put the page's own basis in
     `time_basis` ("23:59 AoE (UTC−12)", "Event local dates", "Not specified").
   - `source_url` is the exact official page that states the value. Pass only the fields that change.
   - Change a milestone that moved (`tracker_update_milestone`) rather than adding a second one.
     Delete one only if the official page drops it, with the reason.
5. When unsure (two pages disagree, a date is "tentative", the year is ambiguous), leave it and
   put the question in the report. A gap is better than a wrong date.

You cannot delete series or editions. If one looks wrong (a duplicate, a discontinued venue), say
so in the report for a person.

## Report

End with a short report:

- **Updated:** per series, what changed, with the change ids and the source pages.
- **Added:** new editions or series.
- **Nothing yet:** series checked with nothing new published, with the page you checked.
- **For a person:** doubts, conflicts, test or dead series.

Changes can be reviewed and undone at https://conference-tracker.k8s.semanticscience.org (Admin → Recent changes).
