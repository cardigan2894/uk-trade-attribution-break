# Implications

Each entry states what follows, how firmly, and what it does not license.

---

## 1. Any level-based time series of UK imports from Comtrade breaks at 2022

**Firmness: proven for the Netherlands.**

The two publications tracked within 10% for seven years and diverged by 59% in one. Anyone plotting UK
imports by partner from Comtrade across 2022 gets a structural break that is an artefact of attribution,
not of trade.

- **Within-year, cross-partner work is unaffected.** Both bases are internally consistent in any one year.
- **Across-year work is affected**, and only for series that straddle 2021/2022.
- **Affected work is not hypothetical:** gravity models, import-demand elasticities, and the whole
  "mirror statistics" literature use exactly this data.

## 2. Brexit-era studies face a coincidence they cannot see

**Firmness: the timing is proven; the effect on published research is not measured.**

The break lands in the first full post-Brexit year. A study measuring "the effect of the UK's exit on
trade with the EU", using Comtrade, would read the Netherlands as falling 31% in dollars and could
attribute it to policy. The UK's own data says imports from the Netherlands rose 70%.

**Not claimed:** that any such study got it wrong. That would require reading them, and is a separate
exercise.

## 3. Two politically-loaded statistics move mechanically

**Firmness: measured directly from HMRC's raw 2022 H2 records.**

| measure | on dispatch | on origin | difference |
| --- | ---: | ---: | ---: |
| EU share of UK goods imports | **44.76%** | **35.40%** | **−9.36 pp** |

"UK imports from the EU" — a headline figure in the Brexit debate — differs by **9.4 percentage points**
depending only on which side of the same customs record you count.

**Why this matters more than the others:** the EU share is quoted in public argument constantly, and
nothing in either publication tells a reader that two defensible answers sit 9 points apart.

## 4. The defect is invisible where there is no independent national source

**Firmness: structural, from the API field list.**

The break was detectable **only because** the UK publishes its own series, in a different basis, that can
be held against it. For a reporter with no such cross-check — most of them — the same class of change
would be undetectable from the database.

So the population of affected series is **unknown and unknowable from inside Comtrade**. The UK is not
the worst case; it is the only *checkable* case.

## 5. The record flags the small thing and not the big one

**Firmness: field listing, verifiable against one row.**

A Comtrade row carries eight estimation flags — `isQtyEstimated`, `isNetWgtEstimated`,
`isGrossWgtEstimated`, `isAltQtyEstimated`, `legacyEstimationFlag`, `isReported`, `isAggregate`,
`isOriginalClassification` — and **none** for partner attribution.

Net weight is a secondary variable. Country attribution determines what the row *is about*. The metadata
budget is spent on the first and silent on the second.

**A system that measures exhaustively and does not record the thing that decides what the measurement
means.**

## 6. Who should fix it, and who changed is not known

**Firmness: open question, and it matters.**

The two publications are established to differ in basis. It is **not** established who moved:

- did UNSD switch the UK series to origin when the data became available; or
- did the UK begin submitting origin-basis figures to Comtrade from 2022; or
- are both true?

The remedy differs completely: a database decision requires a metadata fix, a submission decision requires
the reporter to publish both series. **This is the first of the open questions in §13.**

## 7. For anyone building a discrepancy detector

**Firmness: method finding.**

A detector built to find "two records that must agree and don't" will mostly find differences that are
precision, definition, or OCR — a classifier, not a detector.

This case shows the better target: **the finding was not the disagreement. It was the absence of a
declaration.** The numbers were both right. What was wrong was that the record could not
tell its user which question it was answering.

**That reframes the instrument.** The useful thing to detect is not a discrepancy between two numbers, but
an **undeclared break in a series** — a step with no field, note or flag explaining it. That is a smaller,
cheaper, and more defensible product:

- input: a series and its metadata;
- test: does any structural break coincide with a documented methodology change?
- output: breaks with no corresponding declaration.

An undeclared break, by contrast, is a measured, checkable, non-accusatory finding.

## 8. What these implications do not license

- **Not a claim of error.** Both numbers are correct on their own basis.
- **Not a claim of concealment.** HMRC documents its own basis; the Comtrade record simply does not
  document the change.
- **Not a general pattern.** One reporter has an eleven-year check. The peer control covers two years.
- **Not a claim about other countries' attribution.** Untested.
- **Not a policy claim.** The note says nothing about whether origin or dispatch is the better basis —
  both answer legitimate questions.

## 9. What would change these implications most

| development | effect |
| --- | --- |
| UNSD shows the basis is declared somewhere | §5 weakens to discoverability, §1–3 stand |
| The UK says it changed its submission in 2022 | §6 closes; the finding becomes a submission change, not a database defect |
| A second reporter shows an undeclared break | §4 strengthens from structural argument to measured pattern |
| A published study is shown to have used the broken series | §2 stops being hypothetical |
