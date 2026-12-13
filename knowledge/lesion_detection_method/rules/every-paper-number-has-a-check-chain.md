---
id: every-paper-number-has-a-check-chain
typ: regel
status: vorschlag
thema: knowledge/lesion_detection_method
stand: 2026-12-13
herkunft: Own run 2026-12-13, clinical CMB detection manuscript (code folder with numbered steps, Word manuscript and supplement)
verweist_auf: [reference-first-then-metric-then-model, count-cases-behind-pooled-numbers]
---

# Every number of a paper has a check chain: code -> tables -> figures -> text

## Aussage
A number in a paper is only safe when it is recomputed by a script and compared with the place where it is printed.
Build and check in one direction: numbered analysis scripts write result files; tables are built from those files and each
table gets a check script that reads the table straight out of the .docx (a .docx is a zip with word/document.xml, so the
standard library suffices) and compares every cell, with the printed rounding, against recomputed values; figures read the
result files and assert the key totals; the running text is checked by phrase against the CURRENT .docx.

Observed on 2026-12-13 (own run):
- A text check built from numbers typed off an older version of the manuscript still passed after the size definition had
  changed, so it could not see the new values. Checks must read the document as it stands.
- One analysis step still used an older size rule while the manuscript, table and supplement used the new one; the chain
  found it because the step's output no longer matched the table. The definition change had been made in the text first.
- Each check was proven by planting three wrong numbers in a copy of the .docx: all three were reported, nothing else.

Rules:
- When a definition changes (size rule, reference standard, cut-off, counting rule): code first, rerun everything, then
  tables and figures, then list every sentence that uses the old value. Never the text first.
- Point values must match at the printed decimals. Bootstrap CI bounds may differ by about 0.01 between scripts with
  different seeds (2,000 resamples, percentile intervals; Efron and Tibshirani 1994); say which script the paper uses.
- A colour or threshold in a figure needs a reason a reviewer accepts (an F1 "below 0.8 in red" had none and was removed).
- Evaluation split by subject, never by label set: a model trained on a subject's images is never evaluated on that subject
  with another rater's or a consensus label (same images, mostly the same lesions, optimistic scores).

## Traegt
Any manuscript whose numbers come from code: lesion detection results, tables of counts and rates, bootstrap intervals,
supplementary tables.

## Traegt nicht
Values that are not computed from the study data (scanner parameters, literature values, design choices on public data):
check those against their source file instead and name the source.

## Bruchindikator
A check that passes on a copy with planted wrong numbers. Then it compares the wrong things, and every PASS it gave is void.

## Ablesung
- Own run 2026-12-13: 4 table checks (39, 46, 34, 242 cells) PASS on the current documents; planted-error test caught 3 of 3.
- Efron B, Tibshirani RJ. An Introduction to the Bootstrap. Chapman and Hall/CRC; 1994. doi:10.1201/9780429246593 (book, no PMID).
- Journal AI rules: Sage requires disclosure of generative AI use that affects methods, analysis or results (including
  AI-assisted analysis code) at submission; language polishing needs none (https://www.sagepub.com/journals/publication-ethics-policies/artificial-intelligence-policy; page not readable by fetch on 2026-12-13, wording from search results: unverified).
- Skill: paper-number-chain (Claude Code skills of this workstation).
