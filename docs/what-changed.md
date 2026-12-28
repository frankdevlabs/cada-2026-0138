# What changed — full provision-by-provision diff

> **Not yet active.** This page becomes the authority on what moved — tracing every tracked provision
> **Commission proposal → latest Council text → EP position** — once a co-legislator produces a text.
> The Irish Presidency **drafted the first Council compromise text in two parts** (Pillar 3 presented in
> WP Telecom on 10 Nov 2026; Pillars 1–2 + general/final provisions on 24 Nov 2026 — see
> [`TIMELINE.md`](../TIMELINE.md) and progress report [ST 15300/26](../sources/README.md#council)), but
> **its operative text has not yet been obtained or transcribed** and carries no public ST number. Until
> it is transcribed into [`extracts/council/`](../extracts/), there is nothing to diff provision-by-
> provision — the progress report §9–10 describes the Presidency's *direction of travel*, not the text.

When the first Council compromise text (a new ST number) or EP draft report is obtained:

1. Transcribe it into [`extracts/`](../extracts/) (the `transcribe-council-extract` skill), one file per
   slice in [`tracker.yaml`](../tracker.yaml) `extract_slices`.
2. Add one row per tracked provision here and in [`data/positions.csv`](../data/positions.csv), with deep
   links into the operative extracts (`extracts/...md#anchor`).
3. Promote a headline subset to `STATUS.md`'s "What changed in the latest text vs earlier reporting"
   section (format: [`reporting-standard.md`](reporting-standard.md)).

Until then, the baseline is the transcribed Commission operative text in
[`extracts/commission/`](../extracts/commission/) (anchors `article-N`), with analysis in
[`provisions/`](provisions/).
