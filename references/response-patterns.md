# Response Patterns

Use these patterns to draft concise, traceable replies. Adapt facts; do not copy placeholders into final text unless information is genuinely missing.

## Opening

Prefer:

```text
Dear Editor and Reviewers,

Thank you for the opportunity to revise our manuscript. We appreciate the editor's and reviewers' constructive comments. We have revised the manuscript point by point, and the main changes are summarized below.
```

Avoid repeating long gratitude paragraphs before every answer. A short thank-you is enough; the response must still give action, evidence, and location.

## Default Reply Anatomy

```text
Reviewer comment R1.1
[Preserved comment]

Response
We thank the reviewer for this helpful comment. We agree that [issue] was not sufficiently clear in the original manuscript. We have revised [section/figure/table] to [specific action]. The change appears in [page/line/section/figure/table placeholder].
```

If the action is not supplied:

```text
AUTHOR_INPUT_NEEDED: Please provide [result/location/detail] before this response can be made submission-ready.
```

## Language or Sentence Polish

```text
We thank the reviewer for pointing this out. We have carefully proofread the manuscript and revised the wording to improve clarity and consistency. For example, [old term/sentence] has been revised to [new term/sentence] in [location], and similar wording issues were corrected throughout the manuscript.
```

Use when the reviewer asks for grammar, language errors, dense abstract, repeated wording, or inconsistent terms. Do not overclaim that the whole manuscript is perfect.

## Novelty or Innovation Challenge

```text
We appreciate the reviewer raising this important concern. We agree that the original manuscript did not state the contribution clearly enough. We have revised [Introduction/Contribution/Discussion] to clarify that the novelty of this work lies in [specific technical contribution], which differs from prior work by [specific distinction]. We also added [comparison/ablation/citation/analysis] in [location] to support this positioning.
```

If the method is an integration of known components, avoid saying "completely novel." Explain the task-specific design, interaction between modules, evidence that each component is necessary, and what practical limitation it solves.

## Method, Mechanism, or Formula Explanation

```text
We agree that the original description did not explain the method flow sufficiently. We have revised [Methods/Subsection/Fig.] to clarify [module/formula/training step/parameter]. Specifically, [concise explanation]. This revision makes the relationship between [component A] and [component B] explicit in [location].
```

Use a figure/table update when the problem is visual or structural, not only prose.

## Experiment, Ablation, or Validation Request

```text
To address this concern, we added [experiment/analysis] using [dataset/setup]. The results show [real result summary], which supports [claim] and is now reported in [Table/Fig./Section]. We also discuss [limitation or failure case] in [Discussion location].
```

If no new experiment was performed:

```text
We agree that [requested experiment] would provide additional evidence. However, it would require [new dataset/system/design], which is outside the scope of the present revision. To avoid overstatement, we have revised [location] to state [softened claim] and added this limitation in [location].
```

Do not cite time, budget, or convenience as the primary reason.

## Baseline, SOTA, Complexity, or Efficiency

```text
We thank the reviewer for this suggestion. We have added [baseline/metric/trade-off analysis] to provide a fairer comparison. The revised manuscript reports [Params/FLOPs/FPS/memory/accuracy metric] in [Table/Fig.], measured under [hardware/setup if supplied]. These results clarify the trade-off between performance and computational complexity.
```

For journal-fit comments:

```text
In response to the editor's instruction, we revised [Introduction/Discussion/Experiments] to explain why the method is relevant to [journal scope], specifically [real-time/HPC/parallel/distributed/practical deployment aspect]. The supporting evidence is provided in [location].
```

## Data, Dataset, or Statistics

```text
We agree that the reliability of the results should be reported more explicitly. We have added [repeat runs/statistical test/standard deviation/confidence interval/sample split] in [location]. The revised Results now report [real values or placeholder], and the Methods describe [replicate unit/test/correction] in [location].
```

If values are missing, keep placeholders visible and mark `AUTHOR_INPUT_NEEDED`.

## Figure or Table Correction

```text
We thank the reviewer for identifying this inconsistency. We have corrected [Figure/Table number, caption, bold value, label, reference] in the revised manuscript. The corrected item now [specific visible change] in [location].
```

Use exact figure/table numbers only when supplied.

## Citation or Related Work

```text
We agree that the related work needed stronger context. We have added discussion of [method/paper family] and included the relevant references in [Introduction/Related Work]. This revision clarifies how the proposed method differs from [prior method] in [specific distinction].
```

Do not fabricate citation metadata. If the user gives only "add references", ask for or search verified citations when appropriate.

## Claim Softening and Limitations

```text
We agree that the original wording could be interpreted as overgeneralizing the conclusion. We have softened the claim from [old claim] to [new claim] in [location] and added a limitation noting that [limitation]. This wording better matches the evidence provided by [data/experiment].
```

## Code and Reproducibility

```text
We thank the reviewer for emphasizing reproducibility. We have added [repository/readme/training-testing instructions/environment details] and clarified the implementation details in [Methods/Supplementary Material]. The code/materials are available at [URL or access route].
```

If code cannot be released, explain the reason and compensate with enough implementation detail for reproducibility.

## Respectful Disagreement

```text
We appreciate the reviewer raising this point. We respectfully disagree that [narrow point], because [evidence/scope reason]. To avoid possible confusion, we have revised [location] to clarify [specific wording].
```

Use disagreement sparingly. Prefer clarification when the reviewer may have been misled by the original presentation.

## Chinese Author Notes

Convert common Chinese notes before drafting:

| Author note | Treat as | Needed detail |
|---|---|---|
| `已经改了` / `按意见修改` | Too vague | What changed, exact location, revised wording |
| `补了实验` | Evidence missing | Experiment setup, dataset, metric, result, figure/table |
| `补了分析` | Evidence missing | Analysis type, method, result, location |
| `审稿人误解了` | Tone risk | Reframe as manuscript clarity issue |
| `由于时间原因没做` | Weak reason | Use study-design/scope boundary or flag risk |
| `创新性被质疑` | Major risk | Contribution, prior-work distinction, added evidence |
