<!-- Generated from the canonical handbook; edit the source guide and regenerate. -->
[Canonical source](../blob/3fbfb85fd2b08204058766a6f3f3eb91a353a6e6/docs/guide/pages/14-memo-archive.md) · Bellomberg 0.8.0

# F14 — Memo Archive

[Handbook](Home) · [Previous: F13](Page-13-Agent-Progress) · [Next: F15](Page-15-Decisions)

![F14 Memo Archive: Memo — English DEMO screenshot](../raw/3fbfb85fd2b08204058766a6f3f3eb91a353a6e6/docs/assets/screenshots/memo-archive-en.png)

*English app screenshot with invented DEMO data. Analytics and histories are
authored synthetic snapshots, not results measured on a real account.*

Read saved committee memos, compare runs and recover the reasoning behind a
decision. The archive is a historical record: yesterday's report does not become
current merely because you opened it today.

## Use it
1. Select a run by date and inspect its available memo.
2. Use section navigation or the archive's text search. The search shortcut is
   **Ctrl+Shift+F** where provided.
3. Inspect the specialist reasoning, synthesis, sources and declared gaps.
4. Open linked decisions and outcomes for the same run.
5. Download or open the PDF and valuation appendix when that output exists.

## Availability and counts
The page reports records with neither readable content nor an available PDF in
the returned sample, up to 200 records. That is a row-level observation, not a
count of failed runs. The readable memo list has its own limit, so subtracting
the two list lengths would not establish how many memos are missing.

A PDF, appendix and saved text can have different availability after an
interrupted run. Do not assume all attachments exist because the memo text is
present. Inspect the run state in [Agents Live](Page-12-Agents-Live) before retrying
an expensive generation.

The original-language badge describes the saved output when known. A legacy
record without language metadata remains unknown. Changing interface language
updates labels and tooltips while preserving the selected memo, search text and
original document; it does not request a fresh generation or translate the PDF.

## Use the archive as evidence
Read a source tag in its context and date. An old model output is not a live
provider quote. Compare successive memos to see what changed in the thesis,
inputs or recommendation.

Respond to actionable recommendations in [Decisions](Page-15-Decisions). Record
your own independent thesis in the [Journal](Page-18-Mandate-Journal), where each
save preserves a revision. Exported memos and PDFs can contain your positions
and views; they belong with your private research, not public screenshots.
