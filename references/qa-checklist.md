# QA Checklist

Run this before returning a response report or auditing an existing draft.

## Completeness

- Every editor instruction has an `E.*` ID and appears before reviewer comments.
- Every reviewer concern has a stable `R*.*` ID.
- No reviewer comment is skipped because it seems minor.
- Multi-part comments are split or answered part by part.
- Repeated concerns are cross-referenced rather than ignored.

## Classification

- Each item has a category, severity, action label, and readiness state.
- Innovation/novelty challenges are not treated as simple language polish.
- Statistical, validation, and central-evidence critiques are not marked low risk.
- Editor/journal-scope instructions are higher priority than reviewer preferences.

## Traceability

- Every claimed change has a section, page/line, figure, table, supplement, or visible placeholder.
- Page/line numbers are not invented. Use section names when line numbers are unavailable.
- New experiments, ablations, metrics, statistics, citations, figures, tables, code links, or data records are named only when supplied or verified.
- If the response says text is highlighted, the manuscript/report workflow must actually support that highlight.

## Factuality

- No invented p-values, standard deviations, confidence intervals, sample sizes, replicate counts, hardware, FPS, FLOPs, Params, or memory usage.
- No invented source-code URL, repository status, README content, or license.
- No invented citation metadata.
- No unsupported statement that a paper has been accepted, fully resolved, or made perfect.

## Tone

- Remove repetitive "Many thanks..." paragraphs when they dilute the answer.
- Avoid "the reviewer misunderstood" in final prose; write that the original manuscript was not clear enough.
- Avoid "we believe this is sufficient" without evidence.
- Avoid time, budget, or inconvenience as the primary reason for declining new work.
- Keep disagreement narrow, evidence-based, and polite.

## Response Quality

- Each response contains a direct answer plus an action/evidence/location.
- A language-polish response gives examples or affected sections, not only "we proofread carefully."
- A novelty response explains technical distinction and supporting evidence, not only "our method is novel."
- A figure/table response names the corrected visual item.
- A statistics response identifies test/repeat/metric details or flags missing input.
- A source-code response gives repository/access details or a credible reproducibility alternative.

## Final Readiness Gate

Label the package honestly:

- `ready_to_submit`: no unresolved placeholders, all actions supplied and traceable.
- `draft_with_placeholders`: draft exists but visible placeholders remain.
- `needs_author_input`: author facts are required before final wording.
- `blocked`: credible response is impossible until a major issue is resolved.

Never label the package `ready_to_submit` if any item remains `draft_with_placeholders`, `needs_author_input`, or `blocked`.
