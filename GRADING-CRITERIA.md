# Grading Criteria (binary: each item is met or not met)

## 1. FeedbackESConv baseline
- [ ] Train/test split is documented and the test split was never used for training.
- [ ] SFT model was re-trained on the train split only.
- [ ] Strength/weakness area precision, recall and F1 vs. experts are reported.
- [ ] "Perfect"-flag accuracy is reported.
- [ ] BLEU, ROUGE and BERTScore are reported.
- [ ] An LLM-as-judge comparison against the gold feedback is reported.
- [ ] These numbers are explicitly set as the "don't break it" reference for Part 4.

## 2. Goal-setting/homework eval set
- [ ] The rubric covers all of: specific, tied to values, graded/achievable, collaborative, anticipates barriers, rationale, follow-up.
- [ ] The rubric is grounded in BA practice, with at least one cited source.
- [ ] "Goal Setting" is added to the feedback taxonomy.
- [ ] Contexts come from at least two sources (e.g. ESConv, AnnoMI, synthetic).
- [ ] Each context has a strong response plus one degradation per rubric item, and each degradation breaks only one item.
- [ ] Negative controls (homework is the wrong move) are included.
- [ ] An expert wrote or verified gold feedback for a stated subset.
- [ ] The eval set is split by scenario, not by turn, and has zero overlap with training data.

## 3. Quantifying the gap
- [ ] All four models are run on the new eval: original, re-trained baseline, base Llama 3.1-8B-Instruct, prompted frontier model.
- [ ] Detection is reported as balanced accuracy.
- [ ] Diagnosis is scored per degradation type.
- [ ] Pairwise preference (strong vs. degraded) uses model probabilities.
- [ ] The suggested "alternative" is scored against the rubric.
- [ ] Negative-control overcorrection is measured and reported for every model.
- [ ] The LLM judge is validated against expert labels (e.g. Cohen's kappa) before its scores are used.
- [ ] Confidence intervals are reported.
- [ ] The write-up states plainly where and by how much the current model falls short.

## 4. Fixing the model
- [ ] Training data is synthetic, rubric-guided, expert spot-checked, and disjoint from the eval set.
- [ ] Expert spot-check results (sample size, agreement or error rate) are reported.
- [ ] Mixed SFT is run with at least three mixing ratios.
- [ ] At least one further strategy is compared (replay, separate LoRA, or DPO on strong-vs-degraded pairs).
- [ ] Every training strategy is evaluated on both the FeedbackESConv held-out set and the goal-setting eval.
- [ ] Results are shown as a two-axis table (old task vs. new task) for every model.
- [ ] The best model shows a clear gain on the goal-setting eval, backed by a CI or significance test.
- [ ] The best model shows no significant drop on the FeedbackESConv held-out metrics.
- [ ] The best model shows no overcorrection on the negative controls.

## 5. Presentation and rigor
- [ ] Results are delivered as one clear, usable Markdown report, with the two-axis table near the top.
- [ ] Every claim in the write-up traces to a reported number.
- [ ] Documentation covers data sources, split rules, model versions, prompts and evaluation procedures, and code, seeds and split files are provided, so results can be audited or reproduced.
- [ ] Limitations are stated (expert sample size, synthetic data, judge bias).
- [ ] Completed experiments are separated from infeasible or incomplete ones, with a reason for each.

