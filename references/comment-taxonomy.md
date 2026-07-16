# Comment Taxonomy

Classify each reviewer/editor item before drafting. Multiple categories may apply; choose the dominant category for the tracker and add secondary tags when useful.

## Severity

| Severity | Meaning | Default handling |
|---|---|---|
| `minor` | Language, formatting, label, simple clarification, reference numbering, typo, or small wording inconsistency | Usually draftable with `ACCEPT_TEXT`, `POLISH_LANGUAGE`, or `UPDATE_FIGURE_TABLE` |
| `medium` | Figure/table consistency, method detail, related-work gap, reproducibility detail, or modest extra analysis | Draft with specific location; flag missing facts |
| `major` | Novelty, evidence sufficiency, baseline choice, validation, statistics, complexity, code availability, central claim, or journal fit | Needs concrete evidence, analysis, experiment, or claim softening |
| `blocking` | Ethics/compliance, data integrity, unavailable required data/code, unsupported central claim, or journal-scope mismatch that cannot be repaired by text | Do not draft confident final wording |
| `unclear` | Comment boundaries or required action are ambiguous | Ask for targeted author input or proceed with visible placeholders |

## Categories

### `language_polish`

Signals: grammar errors, awkward English, dense abstract, repeated ideas, confusing sentence, inconsistent terminology, "proofread", "language errors", "润色句子".

Default actions: `POLISH_LANGUAGE`, `ACCEPT_TEXT`.

Required inputs: revised sentence or target section if the response must quote the final wording.

Response strategy: acknowledge clarity issue, state that wording was revised throughout or in the named section, give 1-3 examples only if useful.

### `novelty_innovation`

Signals: poor innovation, limited contribution, incremental method, common network/module, heuristic idea, insufficient novelty, "质疑创新点".

Default actions: `STRENGTHEN_POSITIONING`, `ADD_EXPERIMENT`, `ADD_ANALYSIS`, `ADD_CITATION`, `SOFTEN_CLAIM`.

Required inputs: exact claimed contribution, what is newly added or changed, comparisons/ablation results, revised contribution paragraph location.

Response strategy: do not merely insist the method is novel. Reframe novelty as a concrete technical combination, task-specific adaptation, validated performance gain, efficiency trade-off, or practical problem solved. Add stronger prior-work positioning and soften any overbroad novelty claim.

### `method_mechanism_detail`

Signals: unclear module logic, training process missing, formula explanation, parameter choice, network architecture inconsistency, "why/how", method flow mismatch.

Default actions: `CLARIFY_METHOD`, `UPDATE_FIGURE_TABLE`, `ACCEPT_TEXT`.

Required inputs: exact method detail, formula meaning, parameter rationale, training/inference flow, figure/table location.

Response strategy: state the confusion was caused by insufficient explanation; add or revise method text, architecture figure, algorithm box, or supplementary detail.

### `experiment_validation`

Signals: insufficient validation, lack of ablation, failure cases, robustness/generalization, sensitivity analysis, extra dataset, real-world test.

Default actions: `ADD_EXPERIMENT`, `ADD_ANALYSIS`, `SOFTEN_CLAIM`, `AUTHOR_INPUT_NEEDED`.

Required inputs: experiment name, dataset/sample, baseline, metric, result direction, key numbers, figure/table location.

Response strategy: if experiment exists, report the exact added evidence and location. If not feasible, explain study-design boundary, provide alternative evidence, and add limitation/claim softening.

### `comparison_baseline_complexity`

Signals: missing SOTA baselines, traditional comparisons only, performance-complexity trade-off, FLOPs, Params, FPS, memory, HPC/real-time capability.

Default actions: `ADD_EXPERIMENT`, `ADD_ANALYSIS`, `UPDATE_FIGURE_TABLE`, `STRENGTHEN_POSITIONING`.

Required inputs: baseline names, implementation source, metric values, hardware, FLOPs/Params/FPS/memory, trade-off figure/table location.

Response strategy: add fair comparisons or explain why a baseline is not comparable. For journal-fit comments, explicitly map method properties to the journal scope.

### `data_dataset_statistics`

Signals: small dataset, class imbalance, single-run result, missing standard deviation, confidence interval, significance test, replicate definition, metric choice.

Default actions: `ADD_ANALYSIS`, `ADD_EXPERIMENT`, `CLARIFY_METHOD`, `AUTHOR_INPUT_NEEDED`.

Required inputs: dataset size/split, augmentation, repeats, statistical test, replicate unit, effect size, p-value/CI only when real.

Response strategy: treat statistical critiques as high risk. Do not invent values. If only single-run results are available, state limitation and avoid overstating significance.

### `figure_table_visual`

Signals: figure labels unclear, teacher/student not visible, wrong bold values, inconsistent table count, wrong figure/table reference, captions missing.

Default actions: `UPDATE_FIGURE_TABLE`, `ACCEPT_TEXT`.

Required inputs: corrected figure/table number, caption/legend change, revised visual if applicable.

Response strategy: say exactly what was corrected and where. Do not answer with prose only when the reviewer asked for a visual fix.

### `citation_related_work`

Signals: missing related work, reviewer asks for references, prior work not positioned, comparison methods not introduced, reference numbering incorrect.

Default actions: `ADD_CITATION`, `STRENGTHEN_POSITIONING`, `ACCEPT_TEXT`.

Required inputs: verified citation metadata, reason each citation is relevant, revised location.

Response strategy: add only relevant verified citations. Do not imply reviewer coercion or fabricate bibliographic details.

### `claim_scope_limitation`

Signals: overclaiming, broad conclusion, future work too vague, missing limitation, causal wording, scope/feasibility issue.

Default actions: `SOFTEN_CLAIM`, `ADD_ANALYSIS`, `DISAGREE_NARROWLY`, `ACCEPT_TEXT`.

Required inputs: original claim, revised claim, existing evidence, limitation location.

Response strategy: calibrate verbs: "demonstrate/show" only with strong direct evidence; "suggest/indicate/support" for moderate evidence; "are consistent with/may" for limited or associative evidence.

### `structure_section_alignment`

Signals: abstract dense, introduction unclear, logical structure poor, section/table mismatch, title/keyword mismatch, inconsistent task wording.

Default actions: `ACCEPT_TEXT`, `POLISH_LANGUAGE`, `UPDATE_FIGURE_TABLE`.

Required inputs: revised section outline, replaced terminology, affected sections.

Response strategy: state the manuscript structure or terminology was revised globally and list the affected sections.

### `code_reproducibility`

Signals: source code should be published, readme missing, replication unclear, implementation details insufficient.

Default actions: `RELEASE_OR_EXPLAIN_CODE`, `CLARIFY_METHOD`, `AUTHOR_INPUT_NEEDED`, `BLOCKING`.

Required inputs: repository URL, access condition, README/training/testing instructions, environment/dependency details, reason for any restriction.

Response strategy: provide code/readme details if available. If code cannot be released, explain the constraint and add reproducibility detail in Methods/Supplementary Material.

### `editor_policy_journal_fit`

Signals: editor asks for extensive revision, journal scope, audience benefit, HPC/supercomputing fit, real-time/parallel/distributed processing requirement.

Default actions: `STRENGTHEN_POSITIONING`, `ADD_ANALYSIS`, `ACCEPT_TEXT`, `SOFTEN_CLAIM`.

Required inputs: journal-specific scope requirement, manuscript sections revised, evidence aligning the paper to the journal.

Response strategy: address editor instructions before reviewer comments. If editor and reviewer requests conflict, surface the conflict and follow the editor's explicit priority.
