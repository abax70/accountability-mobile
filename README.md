# NC Accountability — Mobile Lookups (Prototype)

**Prototype for feasibility testing — not an official NCDPI site.** The
official accountability dashboards are the NCDPI Tableau workbooks linked from
<https://go.ncdpi.gov/AccountabilityDashboards>.

Phone-friendly, radically simple lookup pages for North Carolina accountability
data: pick a level (state / region / district / school), an entity, and a
student group, and see one number with context.

| App | Path | Status |
|---|---|---|
| Cohort Graduation Rate | [`cgr/`](cgr/) | Prototype |

## Data

All data is public school- and district-level aggregate data as published by
the NC Department of Public Instruction (the same figures served by the public
Tableau dashboards). Small student groups are suppressed at the source before
the data reaches this repo; no student-level data exists here. Each page shows
a "data as of" stamp identifying the vintage of the source files.

## How it works

Static site — no server, no tracking, no build step. Each app is a single
HTML page that fetches one small pre-computed JSON shard per entity
(`<app>/data/<code>.json`), written by the same Python pipelines that produce
the Tableau dashboard extracts.
