# Grading Criteria (binary: each item is met or not met)

Name: Anurag Kumar
Visual artifact: https://excalidraw.com/#json=wkS0rM-WVAWyk58zXfeFi,MPgvFYDKbnqN6xIhwYWdqw
Graded against the repo at commit `413e85a` (the candidate's last commit) plus `final-report.pdf`, the report attached to the submission email. The report is treated as the requested SUMMARY.md: it is functionally equivalent, though it is not in the repo. Score: **23 / 38 met**. Paths are relative to the repo root.

## 1. FeedbackESConv baseline (5 / 7)
- [x] Train/test split is documented and the test split was never used for training.
  - Reasoning: The split is by conversation (320 train, 80 test) with a seed, and an assert guards against conversation leakage. Fine-tuning reads only `train.json`.
  - Evidence: `model_training/make_labeled_split.py:1-23` (rationale), `:83-91` (split by `conv_index`), `:121` (leak assert); `model_training/data/feedback_qesconv_labeledsplit/split_manifest.json:3-12` (seed 42, sizes); `model_training/finetune_llama_serverless.py:122-123` (loads only `train.json`); `model_training/README.md:13-17`.
- [x] SFT model was re-trained on the train split only.
  - Reasoning: `sft_labeledsplit` was trained with the default dataset `feedback_qesconv_labeledsplit`, using the paper's settings.
  - Evidence: `model_training/finetune_llama_serverless.py:82`, `:224`; `model_training/README.md:21-22`; `results/README.md:7`.
- [x] Strength/weakness area precision, recall and F1 vs. experts are reported.
  - Reasoning: Micro P/R/F1, macro F1 and per-area F1 for goodareas and badareas are computed against the FeedbackESConv gold labels and saved for every run, with bootstrap CIs.
  - Evidence: `model_training/evaluate_baseline.py:64-86`, `:120-133`; `results/runs/sft_labeledsplit_feedback_qesconv_labeledsplit_eval_metrics.json:40-41` (badareas P 0.502, R 0.443); `results/README.md:27`.
- [x] "Perfect"-flag accuracy is reported.
  - Reasoning: Accuracy, balanced accuracy and AUROC from P("true") are all reported, each with CIs.
  - Evidence: `model_training/evaluate_baseline.py:106-118`; `results/runs/sft_labeledsplit_feedback_qesconv_labeledsplit_eval_metrics.json:20-21` (acc 0.764, bal. acc 0.770); `results/README.md:25-26`.
- [ ] BLEU, ROUGE and BERTScore are reported.
  - Reasoning: BLEU and ROUGE-L are in every metrics file. BERTScore is implemented behind `--bertscore` but was not run: no `*_bertscore_f1` key is in any committed metrics file.
  - Evidence: `model_training/evaluate_baseline.py:137-143`, `:155-160` (BERTScore code path); `results/runs/sft_labeledsplit_feedback_qesconv_labeledsplit_eval_metrics.json:55` (feedback BLEU 21.1, no BERTScore key in the file).
- [x] An LLM-as-judge comparison against the gold feedback is reported.
  - Reasoning: The pairwise judge ran (60 examples x 2 orders, gpt-oss-120b). The repo commits only raw verdicts, but the report states the aggregate: the judge prefers the model's feedback to gold 54% of the time. Verified against the raw file: model 65 / gold 55 of 120 judgments. It ran only for `sft_labeledsplit`.
  - Evidence: `final-report.pdf` p. 3 ("What the numbers mean", Baseline); `model_training/llm_judge.py:187-233`; `results/runs/sft_labeledsplit_feedback_qesconv_labeledsplit_eval_metrics_per_example_judge_pairwise.jsonl`.
- [ ] These numbers are explicitly set as the "don't break it" reference for Part 4.
  - Reasoning: The baseline is used as the implicit comparison (the report says x1 "keeps the old task level" and x3 "loses 0.025 balanced accuracy"), but nothing names `sft_labeledsplit`'s numbers as the regression bar or sets a tolerance in advance.
  - Evidence: `final-report.pdf` p. 1 (Summary, two-axis table), p. 3 (Fix x3); `results/README.md:21-27`.

## 2. Goal-setting/homework eval set (4 / 8)
- [x] The rubric covers all of: specific, tied to values, graded/achievable, collaborative, anticipates barriers, rationale, follow-up.
  - Reasoning: GS1 to GS7 map one-to-one onto the seven required items, plus a G0 timing gate.
  - Evidence: `model_training/data/goal_eval_v0/rubric.md:13-22`.
- [ ] The rubric is grounded in BA practice, with at least one cited source.
  - Reasoning: The rubric says it is grounded in behavioral activation, but it cites no paper, manual or URL. It is also marked as an unreviewed draft with several **[GUESS]** items.
  - Evidence: `model_training/data/goal_eval_v0/rubric.md:3`, `:7`, `:21` (BA mentioned, no reference anywhere in the file).
- [x] "Goal Setting" is added to the feedback taxonomy.
  - Reasoning: It is defined as a ninth area with annotation-prompt text, used in the base-model prompt and used as a label in the training data. Note: it was not added to `prompts/prompt_gpt_instruction.txt` itself.
  - Evidence: `model_training/data/goal_eval_v0/rubric.md:7`, `:30-46`; `model_training/generate_eval_serverless.py:75-76`; `model_training/build_goal_train.py:88`, `:106`.
- [ ] Contexts come from at least two sources (e.g. ESConv, AnnoMI, synthetic).
  - Reasoning: All 130 rows have `source: "synthetic_v0"`. The `setting` field varies (`ba_session` 66, `peer_support` 64), but both kinds are synthetic. No ESConv or AnnoMI contexts are used.
  - Evidence: `model_training/data/goal_eval_v0/eval_set_v0.jsonl:1` (`"source": "synthetic_v0"`, the same in every row).
- [ ] Each context has a strong response plus one degradation per rubric item, and each degradation breaks only one item.
  - Reasoning: Each of the 15 positive contexts has a strong reply plus 7 degradations (GS1 to GS7). However, every `values_unlinked` row (15 of 105) also breaks GS4 (`secondary_items: ["GS4"]`), so not every degradation breaks only one item. G0 is tested only through the negative controls.
  - Evidence: `model_training/data/goal_eval_v0/eval_set_v0.jsonl:3` (`C01-values_unlinked`, `"secondary_items": ["GS4"]`); `model_training/data/goal_eval_v0/pairs_v0.jsonl:1-7`.
- [x] Negative controls (homework is the wrong move) are included.
  - Reasoning: 5 negative contexts (N01 to N05), each with an appropriate reply (`neg_appropriate`, expected perfect) and a mistimed homework reply (`neg_mistimed`).
  - Evidence: `model_training/data/goal_eval_v0/rubric.md:50-55`; `model_training/evaluate_goal_eval.py:33`, `:48-51`.
- [ ] An expert wrote or verified gold feedback for a stated subset.
  - Reasoning: No gold feedback or alternative text exists for the eval set. A 30-row expert subset is proposed but was not done, and the expert is not yet identified.
  - Evidence: `model_training/data/goal_eval_v0/rubric.md:3`, `:57`, `:65`.
- [x] The eval set is split by scenario, not by turn, and has zero overlap with training data.
  - Reasoning: Each row has a `split_group` equal to its context, CIs bootstrap over contexts, and the training builder asserts there are no shared context ids or replies with the eval set.
  - Evidence: `model_training/data/goal_eval_v0/eval_set_v0.jsonl:1` (`split_group`); `model_training/evaluate_goal_eval.py:85-103`; `model_training/build_goal_train.py:124-132`; `model_training/data/goal_train_v0/contexts_train.py:3`.

## 3. Quantifying the gap (6 / 9)
- [ ] All four models are run on the new eval: original, re-trained baseline, base Llama 3.1-8B-Instruct, prompted frontier model.
  - Reasoning: Only the re-trained baseline (`sft_labeledsplit`) and base Llama (`base_instruct`) were run, plus the two mixed models. The original released model and a prompted frontier model are missing.
  - Evidence: `results/README.md:5-10`; `results/runs/` (no original or frontier run files); `model_training/README.md:34-35`.
- [x] Detection is reported as balanced accuracy.
  - Reasoning: `detection_balanced_acc` is computed over all 130 rows, with a CI.
  - Evidence: `model_training/evaluate_goal_eval.py:43`; `results/runs/sft_labeledsplit_goal_eval_v0_eval_goal_metrics.json:20`; `results/README.md:28`.
- [x] Diagnosis is scored per degradation type.
  - Reasoning: The judge records `degradation` on every verdict and prints the rate per type. Only the overall rate is in the README, but the per-type scores can be recomputed from the committed jsonl.
  - Evidence: `model_training/llm_judge.py:265`, `:271-276`; `results/runs/*_judge_diagnosis.jsonl`; `results/README.md:32`.
- [x] Pairwise preference (strong vs. degraded) uses model probabilities.
  - Reasoning: Each pair is won when P(perfect=true) is higher for the strong reply. It is reported overall and per degradation, plus a length-only baseline.
  - Evidence: `model_training/evaluate_goal_eval.py:62-77`; `results/runs/sft_labeledsplit_goal_eval_v0_eval_goal_metrics.json:29-31`.
- [ ] The suggested "alternative" is scored against the rubric.
  - Reasoning: The scorer defers alternative quality to "an LLM judge", but the judge has only `pairwise`, `diagnosis` and `kappa` tasks. Nothing scores alternatives on the goal eval.
  - Evidence: `model_training/evaluate_goal_eval.py:21`; `model_training/llm_judge.py:9-19`, `:336`.
- [x] Negative-control overcorrection is measured and reported for every model.
  - Reasoning: `overcorrection` (neg_appropriate called not-perfect) is in the goal metrics of all four runs. Caveat: "every model" covers only the models that were run (see 3.1).
  - Evidence: `model_training/evaluate_goal_eval.py:48-49`; `results/runs/sft_labeledsplit_goal_eval_v0_eval_goal_metrics.json:25`; same key in the `base_instruct`, `sft_mixed_x1` and `sft_mixed_x3` goal metrics files.
- [ ] The LLM judge is validated against expert labels (e.g. Cohen's kappa) before its scores are used.
  - Reasoning: Kappa was computed against 30 labels from an AI annotator (Claude), not a human expert. The repo and report state this openly. Verified: 29/30 agree, kappa 0.889. The report's tool-use note also says Claude generated the synthetic eval data, so the validation is Claude's labels agreeing with the judge on Claude-written data. The report calls two-model agreement weaker evidence but does not mention this overlap.
  - Evidence: `final-report.pdf` p. 4 (judge caveats), p. 5 ("Note on tool use"); `results/README.md:19`; `model_training/README.md:50`; `results/base_instruct_diagnosis_ai_annotator.csv`; `model_training/llm_judge.py:304-312`.
- [x] Confidence intervals are reported.
  - Reasoning: 95% bootstrap CIs are computed over conversations (old task) and contexts (goal eval), and saved under `ci95` in every metrics file.
  - Evidence: `model_training/evaluate_baseline.py:163-176`; `model_training/evaluate_goal_eval.py:85-108`; `results/runs/sft_labeledsplit_goal_eval_v0_eval_goal_metrics.json:41`.
- [x] The write-up states plainly where and by how much the current model falls short.
  - Reasoning: The report's "The gap (part 3)" section states it: `sft_labeledsplit` calls 96% of degraded replies and 80% of mistimed homework perfect, never names Goal Setting, and its 0.900 pairwise score is below a length-only baseline of 0.955. It also gives per-flaw diagnosis rates for x1 (e.g. 0.07 on missing barriers and missing rationale). Verified against the metrics and judge files.
  - Evidence: `final-report.pdf` p. 1 (Summary), p. 3 ("What the numbers mean"); `results/runs/sft_labeledsplit_goal_eval_v0_eval_goal_metrics.json`; `results/runs/sft_mixed_x1_goal_eval_v0_eval_goal_metrics_per_example_judge_diagnosis.jsonl`.

## 4. Fixing the model (4 / 9)
- [ ] Training data is synthetic, rubric-guided, expert spot-checked, and disjoint from the eval set.
  - Reasoning: Synthetic (24 + 8 contexts, 208 examples), rubric-guided (one degradation per GS item) and disjoint (asserted). No expert spot-check is recorded.
  - Evidence: `model_training/data/goal_train_v0/contexts_train.py:1-8`; `model_training/build_goal_train.py:84-117`, `:124-132`.
- [ ] Expert spot-check results (sample size, agreement or error rate) are reported.
  - Reasoning: No spot-check of the training data exists anywhere in the repo.
  - Evidence: no matches for "spot-check" or "expert" review of `goal_train_v0` outside `GRADING-CRITERIA.md`; `model_training/build_goal_train.py:1-16`.
- [ ] Mixed SFT is run with at least three mixing ratios.
  - Reasoning: Only two mixed ratios were run: x1 (3.1%) and x3 (8.8%), both verified from the data files. Even counting the 0% baseline, only two are mixed.
  - Evidence: `model_training/build_goal_train.py:140-147`; `model_training/README.md:37-41`; `results/README.md:9-10`.
- [ ] At least one further strategy is compared (replay, separate LoRA, or DPO on strong-vs-degraded pairs).
  - Reasoning: No replay, separate-adapter or DPO run exists for the goal-setting task. `dpo_llama.py` is the original paper's DPO script and was not run on strong-vs-degraded pairs.
  - Evidence: `results/README.md:5-10` (only SFT and mixed-SFT runs); `model_training/README.md:94-101` (paper DPO only).
- [x] Every training strategy is evaluated on both the FeedbackESConv held-out set and the goal-setting eval.
  - Reasoning: All four runs have both a `feedback_qesconv_labeledsplit` metrics file and a `goal_eval_v0` metrics file.
  - Evidence: `results/README.md:12-17`; `results/runs/sft_mixed_x1_feedback_qesconv_labeledsplit_eval_metrics.json`, `results/runs/sft_mixed_x1_goal_eval_v0_eval_goal_metrics.json` (and the same pair for each run).
- [x] Results are shown as a two-axis table (old task vs. new task) for every model.
  - Reasoning: The headline table has old-task rows and goal-eval rows in columns for all four runs.
  - Evidence: `results/README.md:23-32`.
- [ ] The best model shows a clear gain on the goal-setting eval, backed by a CI or significance test.
  - Reasoning: `sft_mixed_x1` names Goal Setting on 71.8% of flawed replies (CI 0.58 to 0.84, vs 0% for the baseline). But its detection balanced accuracy of 0.584 has a CI (0.49 to 0.68) that overlaps the baseline's 0.523 (0.50 to 0.57). Its pairwise accuracy falls from 0.900 to 0.668 (CI 0.56 to 0.77), and it calls 0% of strong replies perfect. The gain is not clear across the eval.
  - Evidence: `results/runs/sft_mixed_x1_goal_eval_v0_eval_goal_metrics.json:20`, `:27`, `:29`, `:42-65`; `results/runs/sft_labeledsplit_goal_eval_v0_eval_goal_metrics.json:20`, `:29`; `results/README.md:28-31`.
- [x] The best model shows no significant drop on the FeedbackESConv held-out metrics.
  - Reasoning: `sft_mixed_x1` is slightly higher than the baseline on every old-task headline metric: balanced acc 0.777 vs 0.770, AUROC 0.867 vs 0.859, badareas F1 0.495 vs 0.471, with overlapping CIs.
  - Evidence: `results/README.md:25-27`; `results/runs/sft_mixed_x1_feedback_qesconv_labeledsplit_eval_metrics.json` (`ci95` under `original`).
- [x] The best model shows no overcorrection on the negative controls.
  - Reasoning: `sft_mixed_x1` has overcorrection 0.0 (CI 0 to 0): all 5 appropriate non-homework replies are called perfect. Caveat: it does overcorrect on strong homework replies (0% called perfect), which is the failure the rubric warns about.
  - Evidence: `results/runs/sft_mixed_x1_goal_eval_v0_eval_goal_metrics.json` (`overcorrection`, `perfect_rate_strong`); `model_training/data/goal_eval_v0/rubric.md:26`; `results/README.md:29`.

## 5. Presentation and rigor (4 / 5)
- [x] Results are delivered as one clear, usable Markdown report, with the two-axis table near the top.
  - Reasoning: The report is treated as the requested SUMMARY.md (a PDF attached to the email, not committed). It opens with a summary, puts the two-axis old-task vs. goal-eval table with CIs directly after it, then gives interpretation, caveats, limitations, next steps and reproduction steps.
  - Evidence: `final-report.pdf` pp. 1-5.
- [x] Every claim in the write-up traces to a reported number.
  - Reasoning: Every checked claim matches committed files: the 3.1% and 8.8% goal-data shares, kappa 0.89 (recomputed: 0.889), the judge switch for rows 74 to 110, and the headline values. The report adds claims that also check out: the 54% judge preference (65/120), mistimed homework called perfect (80/0/20/100%), strong homework penalised as Suggestions (26.7% for base), old-task twins called perfect (97 to 99% for SFT, 0% for base), strength-area F1, x1 per-flaw diagnosis rates, x1 mean P(perfect) of 0.33 on strong vs 0.30 on degraded replies, and 600 Goal Setting rows in the x3 training file.
  - Evidence: `final-report.pdf` pp. 1-4; `results/README.md:9-10`, `:19`, `:23-32`; `results/runs/*_metrics.json` (`subsets.gold_alternative`, `perfect_rate_neg_mistimed`, `suggestions_penalty`); `results/runs/sft_mixed_x1_goal_eval_v0_eval_goal_metrics_per_example.jsonl`; `model_training/data/feedback_mixed_x3/train.json`.
- [x] Documentation covers data sources, split rules, model versions, prompts and evaluation procedures, and code, seeds and split files are provided, so results can be audited or reproduced.
  - Reasoning: The README gives step-by-step reproduction commands. The split manifest records the seed and test conversation ids, the base model id is pinned, prompt styles are in code, judge verdicts record the judge model, and seeds are fixed in the training, split, data-build and bootstrap code.
  - Evidence: `model_training/README.md:3-50`; `model_training/data/feedback_qesconv_labeledsplit/split_manifest.json`; `model_training/finetune_llama_serverless.py:48`, `:98`, `:106`; `model_training/generate_eval_serverless.py:41`, `:70-84`; `model_training/build_goal_train.py:22`; `results/README.md:19`.
- [x] Limitations are stated (expert sample size, synthetic data, judge bias).
  - Reasoning: The report has a "Limitations and next steps" section and a judge-caveats section. They cover synthetic LLM-written data and a rubric no clinician has reviewed, and the absence of any human labels (expert sample size zero). Judge bias is covered: a non-frontier judge, validation only against an AI annotator, and a smaller fallback judge for part of x1. The length confound and single seed per run are also named.
  - Evidence: `final-report.pdf` pp. 3-4; `results/README.md:19`; `model_training/data/goal_eval_v0/rubric.md:3`, `:61`.
- [ ] Completed experiments are separated from infeasible or incomplete ones, with a reason for each.
  - Reasoning: Partly done. The report says replay-only, LoRA-merge and DPO were "cut for time", gives a reason for using no frontier judge (no OpenAI or Anthropic key), and lists next steps. But it does not mention the original released model or a prompted frontier model as eval subjects (two of the four Part 3 models), BERTScore, a third mixing ratio, or the expert gold subset and spot-check as undone.
  - Evidence: `final-report.pdf` p. 3 (judge caveats), p. 4 ("Cut for time", next steps); `results/README.md:1-32`; `model_training/README.md:30-50`.
