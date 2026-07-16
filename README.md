# Reviewer Response Report Skill

A Codex skill for drafting, auditing, revising, and triaging point-by-point academic reviewer response reports.

It is intended for engineering, AI, computer vision, materials, and manufacturing papers, with workflows that support Chinese-speaking authors. The skill classifies each reviewer concern, maps it to a concrete response action, drafts traceable English replies, and flags missing author evidence rather than inventing it.

## What It Covers

- Language and sentence polishing
- Novelty and contribution challenges
- Method, mechanism, and formula clarification
- Experiments, ablations, robustness, and statistical validation
- Baseline, SOTA, complexity, and efficiency comparisons
- Dataset details and data statistics
- Figures, tables, captions, and visual presentation
- Citations and related work
- Claim scope and limitations
- Code, data, and reproducibility
- Editor policy and journal-fit requests

## Install

Copy or clone this directory into your Codex skills directory:

```powershell
git clone https://github.com/snipp-zha/reviewer-response-report.git "$HOME/.codex/skills/reviewer-response-report"
```

## Use

Ask Codex to use the skill, then provide reviewer comments, a response draft, manuscript revision notes, or a DOCX/PDF response report:

```text
Use $reviewer-response-report to classify these reviewer comments and draft a point-by-point response report.
```

The core instructions are in [SKILL.md](SKILL.md). Taxonomy, response patterns, and the final QA checklist are in [references](references).

## Integrity Rules

The skill does not invent experiments, data, metrics, citations, figures, code links, or manuscript locations. When evidence is unavailable, it marks the missing input explicitly so the author can complete a credible revision.
