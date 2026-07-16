---
name: reviewer-response-report
description: >-
  Draft, audit, revise, or triage academic manuscript response reports and point-by-point reviewer replies, especially for engineering, AI, computer-vision, materials, manufacturing, and Chinese-author revision workflows. Use when the user provides reviewer comments, editor letters, response report DOCX/text, manuscript change notes, or asks for 审稿意见回复, 逐点回复, response report, rebuttal letter, 大修/小修回复, 润色句子, 质疑创新点回复, 方法解释, 补实验, 对比实验, 图表修改, 参考文献补充, or 返修问题分类.
---

# Reviewer Response Report

Use this skill to turn reviewer/editor comments and author revision notes into an auditable response report: classify every issue, choose a response action, draft point-by-point English replies, and keep a Chinese author-facing check block when useful.

This skill is tuned from local response-report patterns in engineering/AI manuscripts. It keeps the useful habits (point-by-point structure, visible revision locations, tables/figures/experiments as evidence) and fixes common weak habits (overlong thanks, vague "we revised accordingly", missing locations, defensive wording, invented certainty).

## Default Stance

- Preserve reviewer comments faithfully before answering them.
- Answer every editor and reviewer concern with a concrete action, evidence, manuscript location, or visible missing-input flag.
- Do not invent experiments, data, metrics, citations, figure panels, code links, page/line numbers, or manuscript changes.
- Prefer concise, traceable responses over ceremonial thanks.
- Treat reviewer misunderstanding as a clarity problem first: revise wording or figure labels if the manuscript may have caused confusion.
- For Chinese notes such as "已经改了", convert them into exact evidence requirements: what changed, where, and what result supports it.

## Routing

1. Identify task mode: `draft`, `audit`, `revise`, `triage-only`, or `final-polish`.
2. Identify decision type if supplied: minor revision, major revision, revise-and-resubmit, transfer after review, or unclear.
3. Extract editor comments first as `E.1`, `E.2`; then reviewer items as `R1.1`, `R1.2`, `R2.1`.
4. Read [references/comment-taxonomy.md](references/comment-taxonomy.md) to classify each item and assign severity/action.
5. Read [references/response-patterns.md](references/response-patterns.md) before drafting or rewriting response prose.
6. Read [references/qa-checklist.md](references/qa-checklist.md) before finalizing or auditing a response report.

For DOCX/PDF response reports, extract text and preserve stable comment boundaries. If the user asks to edit a polished DOCX deliverable, also use the document/PDF workflow available in the environment for rendering and layout QA.

## Comment Tracker

Build an internal tracker before drafting:

```markdown
| ID | Concern | Category | Severity | Action | Readiness | Missing input |
|---|---|---|---|---|---|---|
| R1.1 | Innovation appears limited | novelty_innovation | major | STRENGTHEN_POSITIONING + ADD_ANALYSIS | needs_author_input | Need exact new contribution, added comparison, revised location |
```

Use these readiness states:

- `ready_to_submit`: action and location are supplied, no placeholder remains.
- `draft_with_placeholders`: useful response text can be drafted, but visible placeholders remain.
- `needs_author_input`: final wording would require facts the author has not supplied.
- `blocked`: ethics, integrity, missing central evidence, unavailable data/code, or journal-scope issue prevents a credible response.

## Action Labels

- `ACCEPT_TEXT`: revise wording, terminology, abstract, introduction, discussion, section structure, or legends.
- `POLISH_LANGUAGE`: fix grammar, sentence expression, typos, and inconsistent wording.
- `STRENGTHEN_POSITIONING`: clarify novelty, contribution, differences from prior work, or motivation.
- `ADD_CITATION`: add verified references or related-work context.
- `CLARIFY_METHOD`: explain model, module, formula, parameter, training procedure, or implementation detail.
- `ADD_ANALYSIS`: add quantitative analysis, theoretical analysis, failure-case analysis, sensitivity analysis, or statistics.
- `ADD_EXPERIMENT`: add real experiments, ablations, validation sets, comparison baselines, or robustness tests.
- `UPDATE_FIGURE_TABLE`: correct figures, tables, bold values, captions, labels, panels, or visualizations.
- `SOFTEN_CLAIM`: reduce overclaiming and add scope or limitations.
- `RELEASE_OR_EXPLAIN_CODE`: add repository/readme/reproducibility detail or explain access constraints.
- `DISAGREE_NARROWLY`: respectfully disagree using evidence or scope logic.
- `AUTHOR_INPUT_NEEDED`: required facts are missing.
- `BLOCKING`: cannot draft a credible answer until the author resolves the issue.

## Output Shape

Unless the user asks for another format, return:

```text
Response strategy summary
- Decision type:
- Task mode:
- Package readiness:
- Overall posture:
- Major risks:

Comment-response tracker
[table]

Draft point-by-point response report
[editor-readable English]

Manuscript change checklist
- [specific changes or placeholders]

Missing information / risk flags
- [specific unresolved items]

中文核对
- [only when the user writes Chinese or author actions need Chinese confirmation]
```

For audit tasks, put findings first, ordered by severity, then give revised replacement text only for the weak sections.
