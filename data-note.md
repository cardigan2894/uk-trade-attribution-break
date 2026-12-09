# UK imports from the Netherlands: one series reports a 55% break that the record does not declare

*Why UN Comtrade and ONS disagree by 55% on UK imports from the Netherlands from 2022 — country of origin versus country of dispatch, and why the database cannot tell you which it uses.*

| | |
| --- | --- |
| **Author** | `cardigan2894` |
| **Licence** | Prose and register CC BY 4.0 |
| **DOI** | 10.5281/zenodo.25026040 |
| **Evidence** | 203 hashed documents (`SOURCES.md`), 11 archived captures (`ARCHIVE.md`) |
| **Declarations** | No funding. No employment by, or position in, any body named here. Written from public documents and public data files. |

---

## The brief — one page

**The problem.** A time series published by UN Comtrade and the equivalent series published by the UK's
statistical authorities describe the same imports and diverge by a factor of 2.5 from 2022 onward. Neither
is wrong: they count the same goods under different country attributions — **origin** versus **dispatch**.
The database publishes no field that tells a user which basis a record uses, or that it changed.

**What was measured.** For UK imports from the Netherlands, the ratio of the two series:

| | 2015–2020 | 2022–2025 |
| --- | ---: | ---: |
| Comtrade ÷ ONS | 0.960 – 0.998 | **0.406 – 0.411** |
| band width | 4.0% | **1.2%** |

Before 2022 the two tracked each other within 10%, and usually within 4%. From 2022 Comtrade's series became a **rigid
fraction** of the UK's — the same ratio to three decimal places three years running, then 0.411. That is
what a formula produces, not what year-to-year trade produces.

**The evidence that it is not noise.** Six other EU reporters of the same partner, same years, show no
step. Four of six move by less than 7% across the break; Italy (+19.0%) and Poland (+12.9%) move further,
but gradually. The UK moves 34% in one year.

**The evidence that the cause is attribution.** HMRC's raw import records carry both fields — dispatch and
origin — on every line, and they differ on 57% of 2022 records. The ratio of the two, times the exchange
rate, **predicts** the gap between the two publications to a correlation of **r = 0.962** across eight
partners.

**The defect.** A Comtrade annual record carries 47 fields, eight of them estimation or quality flags. A
user can learn whether the *net weight was estimated*, and cannot learn whether the *partner attribution
changed*. That is the finding.

**The ask.** Add a partner-basis field to the record (R2 below), or at minimum publish a release note that
names the change (R1).

**What this note does not claim.** That any figure is wrong. That anyone acted improperly. That the
mechanism is unknown to specialists — origin-versus-dispatch is standard; what is undocumented is *which
basis this series uses, and when it changed*.

---

## 1. The harm, stated as a user experiences it

The people who meet this defect are the ones who treat UN Comtrade as a time series: analysts building
gravity models, researchers estimating import demand, journalists charting UK trade after Brexit, and
statisticians comparing a national publication against the international one.

Any of them, plotting UK goods imports from the Netherlands from 2015 to 2025, gets a series that tracks the
UK's own figure to within 10%, and usually within 4%, for seven years and then, in 2022, becomes a fixed fraction of it:
**0.406 of the UK's own figure, and stays there for four years.**

Read straight, the series says UK imports from the Netherlands **fell 31% in dollars** in 2022 and never
recovered — 23% once both series are in sterling. The UK's own published series, for the same flow and the
same years, says they **rose 70%** and stayed at record levels.

**Both series are correct.** They count the same goods under different country attributions, and the change
inside Comtrade's UK series is undeclared. The Comtrade record exposes **eight** estimation and quality
flags and **none** that names or flags a country-attribution basis.

That is the harm: **a published series that breaks, in a database that cannot tell its user it broke.** It
is a defect in the record — not an allegation about a person, an institution, or a number.

## 2. The ledger — what is provable and what is not

| # | claim | standing | evidence |
| --- | --- | --- | --- |
| P1 | Comtrade's UK imports from NL fall 31.2% in dollars in 2022 (23.2% in sterling), then hold the new level through 2025 | **provable** | §3; 11 years of frozen API rows |
| P2 | The UK's own series for the same flow rises 70.1% in 2022 | **provable** | §3; ONS workbook |
| P3 | Before 2022 the two series tracked within 10% and usually within 4%; the ratio ranged 0.900–0.998 | **provable** | §3 |
| P4 | The break is a level shift, not noise: the ratio falls from a 0.900–0.998 band to 0.406–0.411 and holds | **provable** | §3, §4 |
| P5 | The break is specific to the UK's record: six other EU reporters of the same partner do not show it | **provable** | §5 |
| P6 | The attribution basis differs between the two publications, and that ratio predicts the gap to r = 0.962 | **provable** | §6 |
| P7 | The Comtrade payload carries eight estimation/quality flags and no attribution-basis flag | **provable** | §7 |
| P8 | The EU share of UK goods imports is 44.8% on dispatch and 35.4% on origin — 9.4 pp apart | **provable** | §8 |
| N1 | That anyone erred, concealed, or intended an effect | **not claimed** | — |
| N2 | That the break is caused by bad faith | **not claimed** | — |
| N3 | That the same break exists for other reporters | **not established** | one reporter measured |

**The note makes claims P1–P8 and none of N1–N2.** Every P claim is arithmetic or a field listing, and
every one can be reproduced from public files.

## 3. The break

UK imports from the Netherlands, both sources. Comtrade is converted at the **World Bank official annual
average GBP/USD rate** — an independent authority, not a rate chosen for this note.

| year | rate | Comtrade $m | Comtrade £m | ONS £m | ratio |
| --- | ---: | ---: | ---: | ---: | ---: |
| 2015 | 1.528 | 47,549 | 31,123 | 31,182 | 0.998 |
| 2016 | 1.350 | 47,382 | 35,093 | 35,415 | 0.991 |
| 2017 | 1.287 | 51,348 | 39,897 | 40,452 | 0.986 |
| 2018 | 1.334 | 55,888 | 41,889 | 43,646 | 0.960 |
| 2019 | 1.276 | 53,928 | 42,250 | 43,639 | 0.968 |
| 2020 | 1.282 | 46,244 | 36,069 | 36,914 | 0.977 |
| 2021 | 1.375 | 41,621 | 30,261 | 33,612 | 0.900 |
| **2022** | 1.233 | 28,644 | 23,239 | 57,168 | **0.406** |
| 2023 | 1.243 | 27,188 | 21,875 | 53,842 | 0.406 |
| 2024 | 1.278 | 26,194 | 20,494 | 50,471 | 0.406 |
| 2025 | 1.317 | 27,877 | 21,172 | 51,508 | 0.411 |

**Two things are true and they are different.**

1. **Before 2022 the two series tracked each other closely but not exactly** — the ratio wandered between
   0.900 and 0.998 over seven years.
2. **After 2022 the ratio is rigid** — 0.406, 0.406, 0.406, 0.411: the same value to three decimal
   places three years running, then 0.411. The whole four-year band is 1.2% wide.

**The rigidity sits on the far side of the break.** After the change, one series became a fixed multiple
of the other. That is what a formula produces, and it is stronger evidence of a definitional change than
mere agreement would be.

The Netherlands' share of the UK's total imports, which needs no exchange rate:

| year | ONS | Comtrade | gap |
| --- | ---: | ---: | ---: |
| 2015–2020 | 8.35–8.49% | 7.29–7.79% | 0.15–1.06 pp |
| 2021 | 6.80% | 6.05% | 0.75 pp |
| **2022** | **8.91%** | **3.52%** | **5.39 pp** |
| 2023 | 8.93% | 3.43% | 5.50 pp |
| 2024 | 8.51% | 3.22% | 5.29 pp |
| 2025 | 8.25% | 2.94% | 5.31 pp |

## 4. It is a break, not noise

| period | ratio band | spread |
| --- | --- | ---: |
| 2015–2020 | 0.960 – 0.998 | 4.0% |
| 2021 | 0.900 | (dips below the band) |
| **2022–2025** | **0.406 – 0.411** | **1.2%** |

**The post-break ratio is not only far lower, it is far tighter.** A band of 1.2% across four years of
successive data vintages is what a fixed transformation produces; year-to-year economic variation cannot
hold a ratio to ±0.005.

**The 2021 dip to 0.900 is not explained by this note.** It sits 10% below the 2015–2020 band, before the
break. It may be a valuation-timing effect, a vintage difference, or the beginning of the change. It is
recorded as unresolved rather than smoothed away.

## 5. It is specific to one reporter

R imports from NL ÷ NL exports to R, the same measure, six peers plus the UK:

| reporter | 2015 | 2019 | 2021 | 2022 | 2023 | 2025 | change 2021→22-25 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Germany | 0.806 | 0.761 | 0.665 | 0.608 | 0.646 | 0.607 | −6.7% |
| Belgium | 1.134 | 1.110 | 1.123 | 1.056 | 1.033 | 1.046 | −6.9% |
| Italy | 1.184 | 1.087 | 1.101 | 1.227 | 1.330 | 1.373 | +19.0% |
| Poland | 0.647 | 0.613 | 0.630 | 0.708 | 0.746 | 0.680 | +12.8% |
| Spain | 0.951 | 0.892 | 0.906 | 0.897 | 0.924 | 0.892 | −0.2% |
| Austria | 0.707 | 0.673 | 0.644 | 0.658 | 0.678 | 0.681 | +4.4% |
| **UK** | **1.175** | **1.209** | **0.923** | **0.629** | **0.599** | **0.597** | **−34.1%** |

Four of six peers move by less than 7%; the two that move further — Italy (+19.0%) and Poland (+12.9%) —
change gradually. None steps at 2022. **The break is a property of the UK's record, not of the database or
of the Netherlands.**

## 6. The attribution difference, measured

HMRC publishes raw import records; each 85-character record carries **two country fields** — dispatch
(offset 29:31) and origin (offset 40:42) — and 57% of 2022 records differ between them.

Aggregated over 2022 H2 (£bn):

| partner | dispatch | origin | ratio |
| --- | ---: | ---: | ---: |
| Netherlands | 28.83 | 11.37 | 2.54 |
| Germany | 34.04 | 27.47 | 1.24 |
| China | 36.01 | 46.99 | 0.77 |
| United States | 34.92 | 42.12 | 0.83 |
| Hong Kong | 2.82 | 0.78 | 3.62 |

**The UK's published series matches the dispatch column**: ONS reports £57.2bn for the year, and the
six-month dispatch total doubled is £57.7bn — a crude annualisation, 0.9% above the true annual figure.
The origin column would give £22.7bn. **Comtrade's UK series matches the origin column**: £23.2bn
converted, against £22.7bn measured from the raw records.

The crude doubling is used only as a cross-check on which column each series follows; it is not the basis
of any claim in this note, and the 0.9% difference is stated rather than smoothed.

The relation is predictive, not merely consistent:

> implied rate (Comtrade ÷ ONS) ≈ market rate × (origin ÷ dispatch)

| partner | predicted | actual | error |
| --- | ---: | ---: | ---: |
| United States | 1.492 | 1.552 | +0.060 |
| China | 1.614 | 1.550 | −0.064 |
| Germany | 0.998 | 1.030 | +0.032 |
| Ireland | 0.710 | 0.938 | +0.228 |
| UAE | 1.043 | 0.894 | −0.149 |
| Singapore | 0.966 | 0.833 | −0.133 |
| **Netherlands** | **0.488** | **0.501** | **+0.013** |
| Hong Kong | 0.342 | 0.388 | +0.046 |

**Mean absolute error 0.090; correlation r = 0.962.**

The "actual" column is Comtrade's dollars over ONS's pounds, an implied exchange rate. Converted to sterling
at the market rate, the same Netherlands figure is the 0.406 of §3.

**This section is the diagnostic, not the finding.** That the two margins differ is well understood by trade statisticians and is not news. What is new is that **the difference is undeclared in the database that carries both**, and that it moved by a step in 2022.

## 7. The defect, measured against the payload

A Comtrade annual row for UK imports carries 47 fields. Eight of them are estimation or quality flags:

`isReported` · `legacyEstimationFlag` · `isAggregate` · `isOriginalClassification` ·
`isQtyEstimated` · `isAltQtyEstimated` · `isNetWgtEstimated` · `isGrossWgtEstimated`

**None names or flags the country-attribution basis.** Searching the field list for `basis`, `origin`,
`dispatch`, `method` or `vintage` returns nothing. The public reference files (`Reporters.json`,
`partnerAreas.json`) carry no basis field either, and the reference index returns 404.

So a user can be told whether **net weight was estimated** for a row, but not whether the **partner
attribution changed between one year and the next**.

**That is the provable harm, and it is the whole of the finding.** The break exists (P1–P5), its cause is
identified (P6), and the record cannot tell its user (P7).

## 8. The largest consequence: the EU share moves 9.4 points

The EU share of UK goods imports, computed from the same 2022 customs records, two ways:

| basis | EU imports | total | EU share |
| --- | ---: | ---: | ---: |
| country of dispatch | £153bn | £341bn | **44.76%** |
| country of origin | £119bn | £337bn | **35.40%** |

**A 9.4 percentage point difference, from the same underlying records.**

"UK imports from the EU" is one of the most-quoted statistics in British public argument. Whichever basis
a publication uses, the other answer is nine points away, and neither publication's record says which
question it is answering.

**Caveat, stated:** this comparison uses six months of 2022 (H2); H1 is not part of the comparison. The two
six-month totals differ by 1.4%, so the figure is representative of the year but is not an annual
calculation.

## 9. What this note does not claim

- **Not that any number is wrong.** Both series are correct on their own basis.
- **Not that the change was improper.** National statistics bodies and international databases routinely
  reconcile attribution bases, and HMRC documents its own basis in published guidance.
- **Not that the mechanism is a discovery.** Origin-versus-dispatch is standard trade statistics. What is
  documented here is the **size, the timing, and the absence of any declaration in the record**.
- **Not a pattern.** One reporter, one partner has an eleven-year series. The peer check covers one pair
  of years.
- **Not annual.** The EU-share comparison in §8 uses six months of 2022 (H2); H1 is not part of the
  comparison. The two six-month totals differ by 1.4%, so the figure is representative but not annual.
- **Not a claim that the basis is undeclared anywhere.** "No attribution field" is a statement about the
  Comtrade preview payload and the public reference files. The full Comtrade API is subscription-only, so
  a metadata service behind it is not excluded.
- **Not a statement about anyone's conduct.**

## 10. What would refute this

- **A published field or note in Comtrade declaring the UK's attribution basis and any change in it.**
  Then P7 fails and the harm is only the user's inattention.
- **The UK series not having broken.** P1 is arithmetic on the published record; a revision that removed
  the break would refute it.
- **The origin/dispatch ratio not predicting the gap.** It predicts at r = 0.962; a larger sample failing
  to replicate would weaken §6.
- **Evidence that the break predates 2022 in a series not examined here.** Only 2015–2025 is measured.

## 11. Reproduction

1. **Comtrade rows** — `https://comtradeapi.un.org/public/v1/preview/C/A/HS`, for reporter 826, partner
   528, period 2022, flow M, `cmdCode=TOTAL`.
2. **HMRC OTS aggregates** — `https://api.uktradeinfo.com/OTS`, filtered to `CountryId eq 3`, `MonthId`
   202201–202212, `FlowTypeId eq 1`, aggregating `Value`.
3. **HMRC raw import records, 2022 H2** — `https://www.uktradeinfo.com/media/guaigoer/bdsimp_jul-dec22archive.zip`.
   85-character fixed-width records; per HMRC's own record specification, `COD-ALPHA` is the country of
   dispatch at columns 30–31, `COO-ALPHA` the country of origin at columns 41–42, and `STAT-VALUE` the
   statistical value at columns 45–56.

All 203 frozen documents are hashed in `SOURCES.md`.

## 12. What would fix it

Four remedies, increasing in cost. **R2 is the ask; R1 is the interim.**

| # | remedy | who acts | cost | what it achieves |
| --- | --- | --- | --- | --- |
| **R1** | Publish a release note naming the basis and the 2022 change | database | hours | warns a reader of release notes; does not reach a user querying the API |
| **R2** | Add a `partnerBasis` field to the annual import records | database | days–weeks | machine-readable, queryable, carried with every row. **This is the correct fix.** |
| **R3** | Publish the basis in the reporter metadata (e.g. `Reporters.json`) | database | weeks | covers every historical year at once, not only 2022 onward |
| **R4** | Publish the pre-2022 series on the new basis, or both bases | reporter + database | months | removes the break entirely |

**On blast radius.** One reporter of seven checked shows the step. The sample is two years and is small,
so the honest statement is: **at least one series, plausibly few, and here is the test that would bound
it** — run the §5 peer measure across all reporters of a partner for a year either side of any known
submission change. That test is cheap and could be run by the database's own staff in an afternoon.

**On ownership.** Three parties are involved and a fix needs two: the **reporter** decides whether to
submit on origin or dispatch; the **database** decides what metadata to publish; the **national publisher**
decides what to publish nationally. R2 and R3 need only the database.

## 13. The questions this note cannot answer

Three questions would decide whether the defect is a database decision, a submission decision, or both:

1. **Does the Comtrade UK series declare its country-attribution basis** — dispatch or origin — and did it
   change for reference year 2022?
2. **Is there a published field, release note or metadata service** through which a user could detect such
   a change? If so, where — because it is not in the preview payload, `Reporters.json` or
   `partnerAreas.json`, and the reference index returns 404.
3. **Is the 2022 timing consistent with the availability of country-of-origin data** for GB imports from
   the EU, which HMRC records as becoming available on Comtrade from 2022?

An answer to the first closes P7 and shrinks this note to a documentation question; the other two locate
the decision. They are open.

[`foi-request.md`](foi-request.md) carries a request to ONS and to HMRC that anyone may copy, fill in and
send. Both are public authorities under the Freedom of Information Act 2000 and must respond within 20
working days. UNSD is not, so the questions to it are correspondence rather than a statutory request.
