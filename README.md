<p align="center">
  <img src="https://github.com/hamzza07x/AI-Usage-Impact-on-Students-and-Professionals-Forensic-Data-Cleaning-EDA-and-Visualization/blob/main/figures/figures/ai-usage-impact-analysis.png" alt="AI Usage and Impact: data cleaning, EDA and visualization" width="100%">
</p>

<h1 align="center">AI Usage &amp; Impact on Students and Professionals</h1>
<p align="center"><b>Forensic data cleaning, exploratory analysis and visualization in Python</b></p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white" alt="Python 3.10+">
  <img src="https://img.shields.io/badge/pandas-2.x%20%7C%203.x-150458?logo=pandas&logoColor=white" alt="pandas">
  <img src="https://img.shields.io/badge/scikit--learn-scaling-F7931E?logo=scikitlearn&logoColor=white" alt="scikit-learn">
  <img src="https://img.shields.io/badge/Jupyter-notebook-F37626?logo=jupyter&logoColor=white" alt="Jupyter">
  <img src="https://img.shields.io/badge/charts-10-2ea44f" alt="10 charts">
  <img src="https://img.shields.io/badge/license-MIT-blue" alt="MIT license">
</p>

> **TL;DR.** I took a survey of 1,000 students and professionals who use AI tools, cleaned it end to end and answered five research questions. The surprise: **the file is really two datasets.** The first 300 records behave like measurements (AI use vs hours saved: *r* = 0.78). The other 700 look machine-generated (*r* = 0.05) and hold almost every impossible value. Pool them and you get *r* = 0.15, which would have led to the wrong conclusion that AI use hardly matters.

---

## Table of contents
· [Why this project](#why-this-project)
· [Key findings](#key-findings)
· [The two-datasets problem](#the-two-datasets-problem)
· [Data-quality audit](#data-quality-audit)
· [Design decisions](#design-decisions-and-what-i-tested)
· [Scaling and transformation](#scaling-and-transformation)
· [Research questions](#the-five-research-questions-answered)
· [Figures](#figures) · [Repository structure](#repository-structure)
· [How to run](#how-to-run) · [Limitations](#limitations)
· [Next steps](#next-steps) · [Author](#author)

## Why this project
Most tutorials hand you clean data. This one did not. Cells read `2 hrs`, `$20`, `1500 USD`, `Free` and `twenty`; education levels were written 17 different ways; scores of 15 appeared on a 0-10 scale; and the same extreme values repeated dozens of times. The goal was to find *every* problem that could distort the answers, fix what could be fixed, flag what could not, and **show with numbers how each decision changes the result**.

What this repository demonstrates:
* **Data forensics:** spotting generated records from value patterns, repeated extremes and broken relationships, not from a label.
* **Defensible cleaning:** every step is logged with the number of records it affected.
* **Statistical judgement:** why missing values were *not* imputed, tested against two alternatives.
* **Communication:** five research questions answered with effect sizes, tests and ten annotated charts.

## Key findings
| # | Finding | Evidence |
|---|---|---|
| 1 | The file mixes real-looking and generated records | Continuous columns take 42-231 distinct values in the first 300 records but only 4-14 in the other 700 |
| 2 | AI use is tied to time saved, but only where the data look measured | *r* = 0.78 in the first 300 records, 0.05 in the other 700, 0.15 pooled (Spearman 0.44) |
| 3 | Typical time saved is about 5 hours a week | Median 5.0 h, mean 10.0 h; 103 answers say exactly 40 h |
| 4 | About 1 answer in 7 contradicts itself | 85 of 578 claim to save more hours than they spend using AI (14.7%) |
| 5 | Students and professionals use and rate AI the same way | Median satisfaction 7.0 vs 7.0 (p = 0.25); median cost $10 vs $10 (p = 0.65) |
| 6 | Imputing the gaps would have been the wrong call | Median imputation shrinks the spread of AI hours by 16% and weakens every correlation |

## The two-datasets problem
| Measure | First 300 records | Other 700 records |
|---|---|---|
| Records | 288 | 700 |
| ID numbering | U0001-U0288, all distinct | U1004-U9996, 628 distinct |
| Distinct values per continuous column | 42 to 231 | 4 to 14 |
| User type contradicts profession | 0 of 274 | 318 of 619 (51%) |
| Hours saved exceed weekly AI use | 1 of 271 | 84 of 307 (27%) |
| *r*: AI hours ~ hours saved | **0.78** | **0.05** |
| *r*: AI hours ~ productivity | 0.66 | 0.05 |
| Median productivity score | 5.0 | 7.5 |

The same round extremes also repeat: an income of 150,000 appears 72 times, 40 hours saved appears 103 times, 14 work hours a day appears 103 times. My reading is that the last 700 records were generated from short menus of preset values; the evidence is strong but the file alone cannot prove it. Every analysis is therefore reported for all records **and** by batch.

<p align="center"><img src="https://github.com/hamzza07x/AI-Usage-Impact-on-Students-and-Professionals-Forensic-Data-Cleaning-EDA-and-Visualization/blob/main/figures/figures/09_rq5_correlation_heatmaps_by_group_and_batch.png" alt="Correlation heatmaps by group and batch" width="92%"></p>

## Data-quality audit
Every cleaning action is logged. **Records affected** counts *different* records changed or flagged by that step.

| Step | What was wrong | Records affected | Decision |
|---|---|---|---|
| 1 | 12 exact duplicate rows; 66 IDs reused by different people | 12 removed | drop copies, never use `User_ID` as a key |
| 2 | Six numeric columns stored as text (`2 hrs`, `$20`, `1500 USD`, `Free`, `twenty`, `unknown`) | 668 | parse with explicit rules, assert nothing is left unparsed |
| 3 | Same category written many ways (gender 12 spellings, education 17, tool 17, country 24) | 819 | canonical labels via explicit dictionaries |
| 4 | Impossible values: negative hours and income, scores of 15 on a 0-10 scale, 26-hour days, age 120; age 35.5 repeated 40 times | 535 (912 cells) | set to NaN, **not** clipped or sign-flipped |
| 5 | Cross-field contradictions (user type vs profession, saved vs used hours, age vs education) | 423 | flagged, kept |
| 6 | Statistical outliers, mostly repeated round extremes | 343 | flagged, kept (RQ2 and RQ4 ask about them) |
| 7 | Missing values: 19% to 31% of the key numeric answers | 484 categorical, 764 numeric | categories to `Unknown`; numbers left as NaN |

## Design decisions and what I tested
| Decision | Why | What the alternative would have done |
|---|---|---|
| Leave numeric gaps as NaN (available-case analysis) | 62% of records have a gap in the four key variables | **Median imputation:** SD of AI hours -16%, *r*(hours, productivity) 0.34 to 0.22. **Listwise deletion:** only 377 records, 66% of them from the real-looking batch |
| Impossible values to NaN, not clipped | the true value is unknown | Clipping scores to 0 or 10 would put 21% of answers on the end points |
| Keep (and flag) the 40-hour answers | possible values, and RQ4 asks about unusual observations | Removing them changes the mean from 10.0 h to 5.6 h and *r* with AI hours from 0.15 to 0.62 |
| Merge `Undergraduate` into `Bachelor's` | same level; the file cannot tell enrolled from completed | Keeping them apart would imply a false ordering in the ordinal encoding |

```mermaid
flowchart LR
    A["Raw CSV<br/>1,000 x 18"] --> B["Remove duplicates<br/>-12"]
    B --> C["Parse text to numbers<br/>6 columns"]
    C --> D["Standardise labels<br/>7 columns"]
    D --> E["Impossible values to NaN<br/>912 cells"]
    E --> F["Cross-field flags<br/>4 checks"]
    F --> G["Flag outliers"]
    G --> H["Missing values<br/>no imputation"]
    H --> I["Scale and transform"]
    I --> J["EDA: 5 research questions"]
    J --> K["10 charts and write-up"]
```

## Scaling and transformation
* **Min-Max and Z-score** (verified: min 0 / max 1; mean ~ 0 / SD ~ 1). Outliers hurt Min-Max more when they are few and extreme (AI hours: range x3.75 vs SD x1.35) and hurt Z-score more when they are a large cluster (time saved: SD x3.37 vs range x2.06).
* **Skewness** before and after `log1p` / square root / Yeo-Johnson: cost 1.86 to -0.03 / 0.59 / -0.01; income 2.84 to -1.04 / 2.48 / 0.03. **Yeo-Johnson** gives the lowest |skew| everywhere; `log1p` is best for interpretability but over-corrects income because 8.7% of incomes are 0.
* **Encodings:** `Age_Group` (5 life-stage bins), ordinal `Education_Level` (High School < Diploma < Bachelor's < Master's < PhD), binary `User_Type_Professional`. Cleaned columns are never overwritten; every new value is a new column.

## The five research questions answered
| RQ | Answer in one line |
|---|---|
| **1. Who are the respondents?** | 54.4% students, 45.6% professionals; 47.0% male / 45.9% female / 7.1% other. ChatGPT leads (33.8% of known tool answers); coding (24.2%) and research (21.6%) lead purposes. Balanced by user type, **not demonstrably representative** |
| **2. Usage and productivity?** | AI use: median 2.0 h/day, right-skewed (skew 2.83), 21 outliers up to 23.0 h. Productivity: median 5.7, symmetric, no outliers, comb-shaped from repeated values |
| **3. Students vs professionals?** | No meaningful difference in satisfaction, cost or shape. Share paying anything: 60% vs 55% (p = 0.15) |
| **4. Time saved?** | Median 5.0 h/week (IQR 3.5-10), mean 10.0 h, CV 120%. 103 answers at exactly 40 h; 14.7% contradict their own usage |
| **5. Relationships?** | Pooled *r* = 0.03 to 0.34; first 300 records 0.43 to 0.78; other 700 about 0. No significant difference between students and professionals |

## Figures
<table>
<tr>
<td width="50%"><a href="figures/04_rq1_respondent_profile.png"><img src="https://github.com/hamzza07x/AI-Usage-Impact-on-Students-and-Professionals-Forensic-Data-Cleaning-EDA-and-Visualization/blob/main/figures/figures/04_rq1_respondent_profile.png" alt="RQ1 respondent profile"></a><br><sub><b>RQ1</b> respondent profile</sub></td>
<td width="50%"><a href="figures/05_rq1_ai_tools_and_purposes.png"><img src="https://github.com/hamzza07x/AI-Usage-Impact-on-Students-and-Professionals-Forensic-Data-Cleaning-EDA-and-Visualization/blob/main/figures/figures/05_rq1_ai_tools_and_purposes.png" alt="RQ1 tools and purposes"></a><br><sub><b>RQ1</b> tools and purposes</sub></td>
</tr>
<tr>
<td width="50%"><a href="figures/06_rq2_ai_hours_and_productivity_distributions.png"><img src="https://github.com/hamzza07x/AI-Usage-Impact-on-Students-and-Professionals-Forensic-Data-Cleaning-EDA-and-Visualization/blob/main/figures/figures/06_rq2_ai_hours_and_productivity_distributions.png" alt="RQ2 distributions"></a><br><sub><b>RQ2</b> AI hours and productivity</sub></td>
<td width="50%"><a href="figures/07_rq3_students_vs_professionals_satisfaction_and_cost.png"><img src="https://github.com/hamzza07x/AI-Usage-Impact-on-Students-and-Professionals-Forensic-Data-Cleaning-EDA-and-Visualization/blob/main/figures/figures/07_rq3_students_vs_professionals_satisfaction_and_cost.png" alt="RQ3 students vs professionals"></a><br><sub><b>RQ3</b> students vs professionals</sub></td>
</tr>
<tr>
<td width="50%"><a href="figures/08_rq4_time_saved_and_usage_consistency.png"><img src="https://github.com/hamzza07x/AI-Usage-Impact-on-Students-and-Professionals-Forensic-Data-Cleaning-EDA-and-Visualization/blob/main/figures/figures/08_rq4_time_saved_and_usage_consistency.png" alt="RQ4 time saved"></a><br><sub><b>RQ4</b> time saved and consistency</sub></td>
<td width="50%"><a href="figures/10_rq5_pairwise_scatter_by_user_type.png"><img src="https://github.com/hamzza07x/AI-Usage-Impact-on-Students-and-Professionals-Forensic-Data-Cleaning-EDA-and-Visualization/blob/main/figures/figures/09_rq5_correlation_heatmaps_by_group_and_batch.png" alt="RQ5 pairwise scatter"></a><br><sub><b>RQ5</b> pairwise relationships</sub></td>
</tr>
</table>

<details><summary>Scaling and transformation figures</summary>

<img src="https://github.com/hamzza07x/AI-Usage-Impact-on-Students-and-Professionals-Forensic-Data-Cleaning-EDA-and-Visualization/blob/main/figures/figures/01_scaling_comparison_original_minmax_zscore.png" alt="Min-Max vs Z-score" width="90%">
<img src="https://github.com/hamzza07x/AI-Usage-Impact-on-Students-and-Professionals-Forensic-Data-Cleaning-EDA-and-Visualization/blob/main/figures/figures/02_transformations_cost_and_income.png" alt="Transformations of cost and income" width="90%">
<img src="https://github.com/hamzza07x/AI-Usage-Impact-on-Students-and-Professionals-Forensic-Data-Cleaning-EDA-and-Visualization/blob/main/figures/figures/03_transformations_other_skewed_columns.png" alt="Transformations of other skewed columns" width="90%">

</details>

## Repository structure
```text
ai-usage-impact-analysis/
├── README.md
├── requirements.txt
├── ai_usage_impact_analysis.ipynb           # full analysis: cleaning, scaling, EDA, charts (executed)
├── reports/
│   ├── ai_usage_impact_analysis_notebook.pdf    # printable copy of the notebook
│   └── ai_usage_findings_and_limitations.docx   # written findings, decisions, limitations
├── figures/                                  # the 10 result charts (PNG, 200 dpi)
├── docs/
│   └── github_cover.png                      # banner / social preview
└── data/                                     # put the CSV here (not included)
```

## How to run
```bash
git clone https://github.com/hamzza07x/ai-usage-impact-analysis.git
cd ai-usage-impact-analysis
python -m venv .venv
source .venv/bin/activate            # Windows: .venv\Scripts\activate
pip install -r requirements.txt

# add AI_Usage_and_Impact_on_Students_and_Professionals.csv to the data/ folder
jupyter lab ai_usage_impact_analysis.ipynb      # then: Run All
```
The notebook finds the CSV next to itself or in `data/`, and writes `ai_usage_cleaned.csv` and `ai_usage_cleaned_transformed.csv` next to it. It runs on pandas 2.x and 3.x.

> **Data note.** The CSV came with a university course and is not redistributed here. Bring your own copy; the notebook stops with a clear message if it cannot find the file.

## Limitations
* **Generated records.** About 700 of 1,000 records look machine-generated, so conclusions about *real* behaviour should rest on the first 300 records.
* **Missing data.** 19% to 31% of the key numeric answers are unusable; only 377 of 988 records are complete.
* **Self-reported scores.** Productivity, satisfaction and time saved are opinions, rounded and prone to common-method bias; none of the correlations proves that AI *causes* the gains.
* **Representativeness.** No sampling frame, only AI users, half of the respondents with a known age are 18-24, three countries supplying 42% of known answers.

## Next steps
* Does **paying** for an AI tool go with higher satisfaction and more time saved per hour of use, after controlling for usage, tool, purpose and user type? (robust regression plus ordinal logistic regression, repeated on the first 300 records only)
* Multiple imputation as a sensitivity analysis, to compare with the available-case results.
* Automatic detection of generated records (distinct-value counts, repeated-extreme tests) as a reusable data-quality check.

## Author
**Muhammad Hamza** ([@hamzza07x](https://github.com/hamzza07x)) is a Computer Science student who works with Python, data cleaning and automation.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-hamzza07x-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/hamzza07x/)
[![Email](https://img.shields.io/badge/Email-hamzza07xpro%40gmail.com-D14836?logo=gmail&logoColor=white)](mailto:hamzza07xpro@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-hamzza07x-181717?logo=github&logoColor=white)](https://github.com/hamzza07x)

If this was useful, a star on the repo is appreciated.
