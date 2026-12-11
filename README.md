# UK–Netherlands trade: a 55% break the record does not declare

**Published: DOI [10.5281/zenodo.25026040](https://doi.org/10.5281/zenodo.25026040)**

**A data note on one defect in a published trade series.** UK goods imports from the Netherlands, measured
by two official publications, diverge by a factor of 2.5 from 2022 onward. Both are correct: they count the
same goods under different country attributions — **country of origin** and **country of dispatch** — and
the international database publishes no field through which a user can tell which basis a record uses, or
that it changed.

Section 13 records the three questions this note cannot answer, and
[`foi-request.md`](foi-request.md) carries a request any reader may send to ONS or HMRC.

This note accuses nobody. It reports arithmetic on public tables and identifies a documentation defect. It
does not assert that any figure is wrong, or that anyone acted improperly.

**Web page:** <https://cardigan2894.github.io/uk-trade-attribution-break/>

## Read it

| file | what it is |
| --- | --- |
| [`data-note.md`](data-note.md) | **the note** — one-page brief, then the evidence, then the ask. **Read this one.** |
| [`implications.md`](implications.md) | what follows from it, and what does not |
| [`evidence/SOURCES.md`](evidence/SOURCES.md) | 203 sources, each with a sha256 |
| [`evidence/comtrade-rows.jsonl`](evidence/comtrade-rows.jsonl) | the same register, machine-readable |
| [`evidence/ARCHIVE.md`](evidence/ARCHIVE.md) | eleven archived captures |
| [`evidence/constraints/`](evidence/constraints) | the reconciliation constraints |
| [`foi-request.md`](foi-request.md) | a request any reader may copy and send to ONS or HMRC |

## The finding in one paragraph

A UN Comtrade record for UK imports carries 47 fields, eight of them estimation or quality flags. A user can
learn whether the *net weight was estimated*; no field says whether the *partner attribution changed*. For
UK imports from the Netherlands the ratio of the Comtrade series to the UK's own was 0.90–1.00 for seven
years (0.96–1.00 for six of them), then 0.406, 0.406, 0.406, 0.411 for four. Four of six peer reporters
tracked move by less than 7% across the same break.
The ratio of the two attributions, measured from HMRC's raw customs records, predicts the gap to
**r = 0.962**.

## The ask

Add a partner-basis field to the annual import records (remedy R2 in §12), or at minimum publish a release
note naming the change (R1). Three remedies, with owners and costs, are in §12.

If you want to ask the authorities directly, [`foi-request.md`](foi-request.md) carries a request to ONS and
to HMRC that anyone may copy, fill in and send.

## Verify it

Every source is content-addressed in [`evidence/SOURCES.md`](evidence/SOURCES.md) and machine-readable in
[`evidence/comtrade-rows.jsonl`](evidence/comtrade-rows.jsonl). Re-fetch a URL and compare the hash: if the
bytes differ, the publisher has revised and this note is pinned to what it read.

The documentary sources are also held in the Internet Archive — eleven captures, each verified — in
[`evidence/ARCHIVE.md`](evidence/ARCHIVE.md).

## What this is not

Not a claim that any number is wrong. Not a claim about anyone's conduct. Not a pattern: one reporter has an
eleven-year series and the peer control covers six reporters across two years. Not annual, where the EU-share
figure is concerned — that uses six months of 2022, stated in the note. Not a discovery of the origin/dispatch
distinction, which is standard; what is undocumented is **which basis this series uses, and when it changed**.

The limits are stated in §9.

## Licence

Prose and the register: **CC BY 4.0**. See [`LICENSE`](LICENSE).
