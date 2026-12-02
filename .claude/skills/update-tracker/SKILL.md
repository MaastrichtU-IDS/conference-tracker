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
- **No names (the monthly run):** every series, in three lists:
  1. `tracker_search_series(state="closed")` and `tracker_search_series(state="awaiting")`: the to-do list.
  2. `tracker_search_series(state="open")`: run `tracker_get_series` on each and check those whose
     next deadline falls within three months (confirm it hasn't moved) or whose milestones are
     marked unverified, tentative or "Not specified".

  Open series matter as much as the to-do list: a moved deadline there is the costliest mistake.
  Skip series whose acronym looks like a test (e.g. TOKENTEST) and mention them in the report.

## For each series

1. `tracker_get_series` first: every edition, milestone and id, and the names used.
2. Find the official site of the edition to show next: the series homepage, the edition's `url`,
   or a web search for "<acronym> <year> call for papers". Read the official site or CFP itself.
   Aggregators (WikiCFP, conference-index sites, ResearchBib) only help you find the official page;
   never cite them, and never record a date found only there.
   - A series counts as checked only once you have opened its official site. Search results alone
     are not a check: if you couldn't find or open the site, list the series under "For a person".
   - Look for the next edition where the series announces it: a "future meetings" or "next
     edition" page, the steering committee or association page, the last edition's closing news.
   - A site that refuses automated access (403, a bot check) is left to a person: list it under
     "For a person" with the url. Don't try to get round the refusal.
   - When the series homepage is empty and you found the official series site, set it
     (`tracker_update_series`), so the next run starts there. The series site is the one that
     outlives a single year: a society or steering page (neurips.cc, iclr.cc,
     iaoa.org/index.php/fois/, biohackathon.org), not an edition's site (iswc2027.semanticweb.org).
3. Decide:
   - **Closed** (deadlines passed): if the next edition is announced officially, add it
     (`tracker_add_edition`, year and whatever is published: location, url, dates). An edition
     announced with no dates yet is still worth adding with its location and url.
   - **Awaiting** (edition exists, no deadlines): fill in the dates once the CFP is out.
   - **Open**: correct only what the official page contradicts.
   - Whatever the state, record what the official pages publish even without a CFP: event dates,
     location, the edition's url.
   - Notes that the official page now settles ("to be confirmed", "reconfirm") can be updated to
     say what the page says, citing it.
   - A series that does not run every year (biennial, merged into another event) may have an
     edition the tracker should not have: say so under "For a person" with the page that shows it.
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

Take the time to do every series properly: a run that opens twenty official sites carefully is
the point, not a quick pass over search results.

You cannot delete series or editions. If one looks wrong (a duplicate, a discontinued venue), say
so in the report for a person.

## Report

End with a short report in which every series you were asked to look at appears exactly once,
so nothing is skipped silently (for an open series with nothing to check, one line in "Nothing yet"
saying so is enough):

- **Updated:** per series, what changed, with the change ids and the source pages.
- **Added:** new editions or series.
- **Nothing yet:** series checked with nothing new published, with the official page you opened.
- **For a person:** doubts, conflicts, test or dead series.

Changes can be reviewed and undone at https://conference-tracker.k8s.semanticscience.org (Admin → Recent changes).
