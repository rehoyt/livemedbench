# LiveMedBench inter-rater reliability (IRR) analysis

Code that reproduces the inter-rater reliability results in *The Performance of OpenEvidence and Doximity Ask on LiveMedBench* (Results 4.7 and 4.9). Three board-certified clinicians and the GPT-4.1 judge each rated the same 251 rubric items (40 model responses, 10 each from OpenEvidence, Doximity Ask Instant, Doximity Ask Thinking and GPT-5.2) as *criterion met* or *not met*.

## What the script computes

| Output file | Contents |
|---|---|
| `1_rater_summary.csv` | Items rated, number and percent met, per rater |
| `2_pairwise_agreement.csv` | Percent agreement, Cohen's κ with SE and 95% CI, Gwet's AC1, for the 3 clinician pairs and the 3 GPT-4.1-vs-clinician pairs |
| `2b_pairwise_group_means.csv` | Unweighted means of each group of three pairs |
| `3_multirater_fleiss.csv` | Percent unanimous, mean pairwise agreement (Fleiss' P̄), Fleiss' κ with jackknife SE and 95% CI, for 3 clinicians and for 3 clinicians + GPT-4.1 |
| `4_error_analysis_items.csv`, `4b_error_pattern_counts.csv` | Items where the clinicians split or GPT-4.1 departs from the clinician majority, classified into three patterns |
| `5_rescoring_by_model.csv` | Each model's score when the clinician majority (or each clinician) decides which criteria were met, compared with the GPT-4.1 judge |
| `manuscript_tables.md` | The pairwise and multi-rater tables formatted as in the manuscript |

### Methods

- **Unit of analysis:** one rubric item. A rater "meets" a criterion when they award its points; negative-point criteria (undesirable behaviours) are "met" when the behaviour is present.
- **Cohen's κ** [1] uses each rater's own marginal proportions for chance agreement. The 95% CI is κ ± 1.96 × SE, with Cohen's approximate standard error SE = √[p_o(1 − p_o) / (n(1 − p_e)²)] [1].
- **Gwet's AC1** [2] uses chance agreement 2q(1 − q), where q is the mean proportion "met" across the two raters. AC1 is less sensitive than κ to the prevalence of "met" ratings.
- **Fleiss' κ** [3] for 3 and 4 raters. The 95% CI uses the leave-one-item-out jackknife standard error [4].
- **Interpretation labels** follow Landis and Koch [5].
- **Error-analysis patterns:** (1) all three clinicians agree and GPT-4.1 disagrees; (2) clinicians split 2–1 and GPT-4.1 sides with the one; (3) clinicians split 2–1 and GPT-4.1 sides with the two.
- **Re-scoring:** score = points earned ÷ maximum positive points, pooled over each model's rated items; clinician majority = at least 2 of 3 clinicians marked the criterion met.

All statistics are implemented directly with NumPy [6] and pandas [7] so each formula is visible in the code. If scikit-learn [8] and statsmodels [9] are installed, the script also checks Cohen's and Fleiss' κ against their implementations (both agree to within 1e-15 on the study data).

## Data format

`data/rubric_item_ratings.csv`, one row per rubric item:

| Column | Meaning |
|---|---|
| `case_id` | LiveMedBench case identifier |
| `model` | Model whose response was rated |
| `model_letter` | Blinding letter shown to raters |
| `rubric_item` | Item number within the case's rubric |
| `criterion` | Rubric criterion text (from LiveMedBench) |
| `axis` | LiveMedBench axis (Accuracy, Completeness, Communication Quality, Context Awareness, Safety) |
| `points` | Rubric weight (negative for undesirable behaviours) |
| `judge_gpt`, `judge_1`, `judge_2`, `judge_3` | Points each rater awarded (0 or `points`) |
| `judge_gpt_met`, `judge_1_met`, `judge_2_met`, `judge_3_met` | 1 = criterion met, 0 = not met |

`judge_1`–`judge_3` are the three clinicians (Clinician 1–3 in the manuscript). The script checks that every `*_met` value equals "awarded non-zero points" and warns otherwise.

## How to run

```
pip install -r requirements.txt
python livemedbench_irr.py --input data/rubric_item_ratings.csv --outdir results
```

To check every reported value against the manuscript:

```
python livemedbench_irr.py --input data/rubric_item_ratings.csv --outdir results --expected expected_draft_values.json
```

Tested with Python 3.13, NumPy 2 and pandas 2. The script is deterministic (no random seeds).

## Results on the study data

| Comparison | Agreement, % | Cohen's κ (95% CI) | Gwet's AC1 |
|---|---|---|---|
| Clinician 1 vs Clinician 2 | 82.1% | 0.64 (0.54–0.74) | 0.65 |
| Clinician 1 vs Clinician 3 | 80.5% | 0.61 (0.51–0.71) | 0.61 |
| Clinician 2 vs Clinician 3 | 84.1% | 0.69 (0.60–0.77) | 0.68 |
| GPT-4.1 judge vs Clinician 1 | 86.1% | 0.72 (0.64–0.81) | 0.72 |
| GPT-4.1 judge vs Clinician 2 | 89.6% | 0.79 (0.72–0.87) | 0.80 |
| GPT-4.1 judge vs Clinician 3 | 85.7% | 0.71 (0.63–0.80) | 0.71 |
| Mean, clinician vs clinician | 82.2% | 0.65 | 0.65 |
| Mean, LLM judge vs clinician | 87.1% | 0.74 | 0.74 |

| Rater set | Unanimous, % | Pairwise agreement, % | Fleiss' κ (95% CI) |
|---|---|---|---|
| 3 clinicians | 73.3% | 82.2% | 0.64 (0.57–0.72) |
| 3 clinicians + GPT-4.1 judge | 71.3% | 84.7% | 0.69 (0.63–0.75) |

Error-analysis patterns: 5 items (clinicians unanimous vs GPT-4.1), 15 (GPT-4.1 with the minority), 52 (GPT-4.1 with the majority); 72 flagged items in total.

## Citation

Please cite the LiveMedBench benchmark and the article as given in the published manuscript.

## References

1. Cohen J. A coefficient of agreement for nominal scales. *Educ Psychol Meas*. 1960;20(1):37-46.
2. Gwet KL. Computing inter-rater reliability and its variance in the presence of high agreement. *Br J Math Stat Psychol*. 2008;61(1):29-48.
3. Fleiss JL. Measuring nominal scale agreement among many raters. *Psychol Bull*. 1971;76(5):378-382.
4. Efron B. *The Jackknife, the Bootstrap and Other Resampling Plans*. Philadelphia: SIAM; 1982.
5. Landis JR, Koch GG. The measurement of observer agreement for categorical data. *Biometrics*. 1977;33(1):159-174.
6. Harris CR, Millman KJ, van der Walt SJ, et al. Array programming with NumPy. *Nature*. 2020;585:357-362.
7. McKinney W. Data structures for statistical computing in Python. In: *Proceedings of the 9th Python in Science Conference*. 2010:56-61.
8. Pedregosa F, Varoquaux G, Gramfort A, et al. Scikit-learn: machine learning in Python. *J Mach Learn Res*. 2011;12:2825-2830.
9. Seabold S, Perktold J. Statsmodels: econometric and statistical modeling with Python. In: *Proceedings of the 9th Python in Science Conference*. 2010:92-96.
