# s106-underspend

A campaign/portfolio tool scrutinising why developer contributions (Section 106 and
CIL) meant for community infrastructure sit unspent by councils across England —
and who benefits when they do. Sibling project to `councils` (v1, Haringey spend vs.
deprivation) and `councils-v2` (highways complaint responsiveness) at
`/Users/pollyrobbins/Documents/Claude/`. Separate build, not a phase of either.

## Why this project exists

Same portfolio/networking purpose as v1 and v2: the user is building a career in
social value, built environment, community campaigning, and local economic
consultancy, and may share this with potential partners/employers (CLES, Bureau of
Investigative Journalism, Platform Places). Same rigor bar applies: every figure must
trace to a cited real source, no fabricated/placeholder data ever presented as real.

## Origin

Grew out of `councils` v1's S106 research (Phase 1b was deferred there). Haringey's
own itemized S106 register was pulled from its 2021/22, 2022/23 and 2023/24
Infrastructure Funding Statements and analyzed for patterns — geographic
concentration, which categories stall vs. move, and how long money sits unspent
(a money-weighted average of 6.0 years in Haringey's 2023/24 register, some items
16+ years old). National research then surfaced the same pattern at scale: the Home
Builders Federation's FOI-based research puts unspent developer contributions
nationally at ~£9bn (2026 figure), a third of it held 5+ years.

## Critical rule: no fabricated data (same as v1/v2)

Every figure must trace to a cited real source. Never leave placeholder/invented data
unflagged. Where a figure comes from an interested party (see narrative note below on
the Home Builders Federation), that must be stated plainly, not laundered as neutral.

## The narrative — agreed 2026-08-19, do not drift from this without explicit re-confirmation

**Do not simply amplify "councils are hoarding £9bn."** That framing, taken at face
value, is exactly what the developer lobby (HBF, who produced that headline figure)
wants said — it hands them a ready-made argument for why future obligations should
be reduced ("why should we pay if it's not even being spent?"). Uncritical use of
their framing works against the communities this project is meant to serve.

**The actual argument has two distinct chokepoints, and only one of them is about
councils:**
1. **Before collection** — developers use viability assessments to negotiate
   obligations down at the application stage, sometimes after having overpaid for
   land on the assumption they'll claw the difference back later (see Shelter's 2017
   "Slipping Through the Loophole" research: viability assessments cut affordable
   housing to 7% of units vs. a 28% policy average where used).
2. **After collection** — under-resourced council planning/regeneration capacity
   (a resourcing problem tied to over a decade of local government funding cuts, not
   incompetence or bad faith) struggles to convert what's collected into delivered
   outcomes.

Both failures have the same effect — money doesn't reach communities — but
conflating them into "councils are hoarding cash" is both inaccurate and
strategically self-defeating: it supplies ammunition for chokepoint #1 to get worse.
**The hook:** unless chokepoint #2 is fixed, developers get a stronger and stronger
argument for chokepoint #1 — "why pay more if you can't even spend what you have."
This is a shared-stakes framing, not a council-blame one.

**Call to action:** aimed at sector professionals (planners, S106/CIL officers,
consultants, academics), not the general public — "contribute your ideas about why
this is happening and what can be done about it." Doubles as genuine engagement
with the CLES/BIJ/Platform Places-adjacent audience this project is partly built to
reach. Submission mechanism not yet decided (Phase 6).

## Roadmap

1. **Data foundation** — largely already done via `councils` v1's research, being
   formalized into this project's own sourced data files:
   - Haringey's itemized S106 register (93 obligations, 2023/24 IFS `Table 1(g)`),
     categorized, geo-tagged by postcode district, and age-analyzed
   - National landscape: HBF's Top 20 councils by unspent S106 + per-household
     rankings (their own published PDF report, not the member-gated interactive
     table); confirmed no ready-made structured national dataset exists —
     `planning.data.gov.uk`'s infrastructure-funding-statement dataset is links to
     each council's PDF only, not extracted figures
   - Still to do: format these into `data/*.json` + `data/SOURCES.md` per v1's
     documentation standard (see below)
2. **The argument** — write up the two-chokepoint narrative above as the site's
   core written argument, with the CTA built in from the start.
3. **Site build** — multi-page site, plain HTML/CSS/JS (matching v1/v2's stack
   unless reconsidered), housing the visualizations.
4. **Visualizations**:
   - National leaderboard (sortable, per-council/per-household, HBF-sourced) —
     cheapest to build, already have the data
   - Sankey/flow diagram (developer payment → category → allocated/spent status)
     — Haringey-deep, already have the itemized data
   - Aging chart (money-weighted age distribution) — Haringey-deep, already have
     the data
5. **Comparison council extraction** — extend itemized (address/category/age-level)
   analysis to 2-3 more councils, chosen for contrast (e.g. an outlier like Tower
   Hamlets, a shire county like Oxfordshire), so the Sankey/aging visuals aren't
   Haringey-only. Each council's IFS is a differently-formatted PDF — this is manual
   extraction work each time, not a data download.
6. **Campaign CTA mechanism** — build the actual professional-contribution
   submission path (form/backend decision still open).
7. **Longer-term** — expand the comparison set further if the pattern holds,
   mirroring v1/v2's "prove it small, then scale" logic.

## Data sources identified so far

- Haringey IFS 2021/22, 2022/23, 2023/24 (haringey.gov.uk) — same documents used
  by v1, S106 sections extracted separately for this project
- HBF "Unspent developer contributions" reports (2023–2026 editions,
  hbf.co.uk) — FOI-based, ~200-240 council responses per year; **industry body,
  cite with that context stated, not as a neutral source**
- Shelter, "Slipping Through the Loophole" (Nov 2017) — viability assessment
  research, 179 planning permissions across 11 councils/9 cities
- `planning.data.gov.uk` infrastructure-funding-statement dataset — checked
  directly, confirmed to be document links only (231 entries), not usable as a
  structured figures source
- Government "Golden Rules" viability reform (2024-2026 NPPF changes) — checked,
  confirmed to apply to Green Belt/grey-belt sites only; does not touch ordinary
  urban viability negotiation of the kind relevant to boroughs like Haringey

Full formal sourcing to be written up in `data/SOURCES.md` (not yet created).

## Working practices (same conventions as v1/v2)

- Git-tracked from 2026-08-19. GitHub repo: public,
  `github.com/ProbablyPolly/s106-underspend` (to be created).
- Commit at meaningful checkpoints, not every micro-edit.
- Project management via GitHub Issues + Milestones (one milestone per roadmap
  phase above), not Jira — decided 2026-08-19. `gh` CLI is installed and
  authenticated in this environment.

## Status log

- 2026-08-19: Project created as a fresh sibling to v1/v2 (not built on either).
  Narrative framing agreed (two-chokepoint model, CTA aimed at sector
  professionals). Roadmap and known data sources documented above, carried over
  from prior research done in v1's context. Data files not yet migrated into this
  repo; GitHub repo not yet created.
