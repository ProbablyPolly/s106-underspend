# Data sources and methodology

This file documents where every figure in `data/*.json` came from, and flags
anything that required researcher judgement rather than being stated directly in
a source. All research below was originally done in the context of `councils` v1
(see that project's `data/SOURCES.md` for the parallel NCIL/SCIL work) and
formalized into this project on 2026-08-19.

## Haringey S106 register — `haringey-s106-register-2023-24.json`

**Source**: [Haringey IFS 2023/24](https://haringey.gov.uk/sites/default/files/2025-05/infrastructure-funding-statement-ifs-2023-24.pdf),
Table 1(g), pp.35-40. Official, legally-required annual publication.

**Extraction method**: The council's site serves this as a PDF with garbled/binary
text when run through generic AI PDF summarization - required direct `pdfplumber`
text extraction page-by-page, then manual transcription and verification against
the document's own printed category subtotals (all subtotals matched exactly).

**What's directly sourced**: every row's planning application reference, site
address, category label, amount, and allocation status is transcribed verbatim.

**What required researcher judgement**: `category_group` is a normalization
applied for analysis (e.g. grouping "Apprenticeship Contribution", "Skills
Contribution" and "Local Labour Contribution" under "Employment/Skills"). The
`category_raw` field preserves the original label so this grouping can be
re-checked or redone differently.

**Known gap, not our omission**: the council's own Table 1 summary shows
£4,624,029 retained under "Transport/Highways/S278" with zero itemized rows
anywhere in the document. See the `known_gap` field in the register file. This
is itself a finding worth stating in any published narrative - the single
largest unspent category is also the least accountable one in the council's own
report.

## Haringey year-on-year summary — `haringey-s106-summary-by-year.json`

**Source**: same three Haringey IFS documents used by `councils` v1
(2021/22, 2022/23, 2023/24 editions), Table 1 "By Category" summary rows only
(the final "Total" column of each row, not the per-category breakdown).

**Caveat**: the "retained_total" figure is computed (received-not-allocated +
allocated-not-spent) rather than always being a printed line in the source. It
was verified to match the 2023/24 report's own printed total exactly
(£12,175,726) - the same computation is applied to 2021/22 and 2022/23 for
consistency, but wasn't independently checked against a printed total in those
two editions (they don't appear to print that exact summary row).

## Age analysis — `haringey-s106-age-analysis.json`

**Fully derived**, not independently sourced - computed from the register file
above using the year embedded in each `HGY/YYYY/NNNN` planning reference.

**Read the methodology field before using these numbers anywhere.** This is a
proxy for age, not a measured one: the reference year is when the planning
permission was granted, not when S106 cash was actually paid (typically
triggered later, at commencement or occupation - Haringey's IFS does not
publish payment dates). The true age of the money is probably somewhat younger
than this analysis suggests. State this caveat every time the "6.0 years"
average or the age-bucket percentages are cited publicly.

## National context — `national-hbf-2024-top20.json`

**Source**: Home Builders Federation, ["Section 106 agreements and unspent
developer contributions in England and Wales"](https://www.hbf.co.uk/documents/14032/2024_Unspent_developer_contributions_report.pdf),
2024 edition. FOI-based survey, 208 full responses (61% of local authorities in
England and Wales).

**Read `attribution_warning` in the file before using this data anywhere.**
HBF is a trade body representing housebuilders - not a neutral source. Their
policy position is that developer obligations should be reduced. Every public
use of this data must say who produced it. See `CLAUDE.md`'s narrative section
for why this project uses their FOI-sourced figures without adopting their
framing.

**What's directly sourced**: the "Top 20 local authorities" table (page 6 of
the PDF) was transcribed verbatim after direct `pdfplumber` extraction - the
same approach used for the Haringey documents, because generic PDF-to-text
summarization tools failed on this document too.

**What's lower-confidence, flagged in the file**: the per-household outlier
figures (Brent, Kensington & Chelsea, national average) came from a fetch
tool's summary of an HBF web page, not direct transcription of a source table.
Treat these as needing re-verification before they're used in any published
figure or chart - see `still_to_do` in that file.

**Not yet done**: the HBF's most recent (2026) edition puts the combined
S106+CIL national figure at ~£9bn, but that edition's own Top 20/per-council
table hasn't been pulled and verified the same way as the 2024 edition's has.
Don't mix "2024 Top 20 councils" with "2026 headline total" as if they're the
same vintage of data without saying so.

## Other research consulted (not yet turned into a data file)

- **Viability loophole**: Shelter, ["Slipping Through the Loophole: How
  viability assessments are reducing affordable housing supply in
  England"](https://assets.ctfassets.net/6sxvmndnpn0s/4CzQDIXrSQXLFGlIGZeSVl/634340e83ce2cb1e2dec9879d19a5db3/2017.11.01_Slipping_through_the_loophole.pdf)
  (Nov 2017). Directly extracted via pdfplumber and read in full for the
  Chapter 3 findings (179 planning permissions, 11 local authorities, 9 English
  cities; 2,500 affordable homes/year lost where viability assessments used,
  79% shortfall against policy). This is national/other-city research, **not**
  Haringey-specific - no Haringey viability assessment cases have been pulled
  yet. This report is also nine years old as of 2026; no more recent equivalent
  study was found in initial searching - worth checking again periodically.
- **Government policy context**: 2024-2026 NPPF "Golden Rules" reform checked
  directly via web search - confirmed to restrict viability assessments only on
  Green Belt/grey-belt sites. Haringey (and most inner-London boroughs) has
  essentially no Green Belt, so this reform does not meaningfully touch the
  kind of urban viability negotiation relevant here. The LGA's own public
  position is that the safeguards "do not go far enough."
- **National dataset landscape**: `planning.data.gov.uk`'s
  `infrastructure-funding-statement` dataset was queried directly
  (`entity.json?dataset=infrastructure-funding-statement`) and confirmed to
  contain only document metadata and PDF links (231 entries), not extracted
  financial figures. Confirms there is no shortcut to a multi-council
  itemized/categorized dataset - any council beyond Haringey requires the same
  manual PDF-extraction process.

## Known open items for a future pass

- [ ] Re-verify HBF per-household figures directly from source (currently
      fetch-tool-summarized, flagged as lower-confidence)
- [ ] Pull and verify the HBF 2026 edition's own Top 20/per-household tables
- [ ] Extract itemized S106 registers for 2-3 comparison councils (Phase 5 of
      the roadmap in `CLAUDE.md`) - candidates discussed: Tower Hamlets
      (largest London outlier), Oxfordshire (largest overall, county-scale not
      borough-scale)
- [ ] Find or commission Haringey-specific viability assessment research - the
      Shelter figures are national/other-city, not proof of what's happened on
      Haringey's own schemes
- [ ] Decide and build the professional-contribution CTA submission mechanism
