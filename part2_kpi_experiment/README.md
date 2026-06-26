# A/B Testing Analysis for New User Onboarding Campaign

## Project Overview

This project evaluates the effectiveness of a new user onboarding campaign using A/B testing. The objective was to determine whether the new onboarding experience improves the Paid Conversion Rate compared to the existing onboarding process. The analysis includes business understanding, KPI framework design, data preparation, experiment analysis, hypothesis testing, guardrail metric evaluation and a final business recommendation.

---

# Business Context

A company introduced a new onboarding campaign with the objective of increasing the number of users who convert from free users to paid subscribers. Before deploying the new onboarding experience to all users, the company wanted to validate whether the observed improvement was statistically significant and whether it introduced any negative business impact.

The objective of this project was to analyse the experiment data and provide a data-driven recommendation on whether the new onboarding campaign should be launched.

---

# Dataset Description

The dataset contains user-level information collected from an A/B experiment.

Each record represents one user and includes information related to:

* User information
* Experiment group (Control/Treatment)
* Region
* Device Type
* Traffic Source
* Plan Type
* Landing Page Visit
* Trial Start
* Onboarding Completion
* Paid Conversion
* Revenue
* Refund Request
* Support Tickets
* Engagement Score
* Days to Convert

The dataset was cleaned and validated before analysis by checking:

* Missing values
* Duplicate User IDs
* Invalid binary values
* Revenue outliers
* Group counts
* Segment distribution across experiment groups

---

# North Star Metric Selected

The selected North Star Metric for this experiment is **Paid Conversion Rate**.

Paid Conversion Rate=Converted Users\Total Users


Paid Conversion Rate was selected because it directly measures the primary objective of the onboarding campaign, which is increasing the number of users who become paid subscribers.

Supporting metrics such as Landing Page Visit Rate, Trial Start Rate and Onboarding Completion Rate explain user behaviour during the onboarding journey, while guardrail metrics ensure that improvements in conversion do not negatively affect the overall business.

---

# KPI Tree Summary

The KPI Tree was designed around the North Star Metric (Paid Conversion Rate).

The KPI framework consists of three business drivers:

### Acquisition Effectiveness

* Landing Page Visit Rate
* Traffic Source Quality

### Onboarding Effectiveness

* Trial Start Rate
* Onboarding Completion Rate

### User Activation & Engagement

* Engagement Score
* Days to Convert

The following guardrail metrics were also included:

* Refund Rate
* Support Ticket Rate
* Average Revenue Per User (ARPU)

The KPI Tree provided a structured framework for analysing both business performance and business risk.

---

# Experiment Analysis Approach

The experiment analysis was completed in the following stages:

1. Cleaned and validated the experiment dataset.
2. Verified experiment group distribution.
3. Calculated summary metrics for the Control and Treatment groups.
4. Analysed supporting metrics including Landing Page Visit Rate, Trial Start Rate, Onboarding Completion Rate, Paid Conversion Rate, ARPU, Engagement Score and Days to Convert.
5. Performed segment-level analysis across Region, Device Type, Traffic Source and Plan Type.
6. Evaluated guardrail metrics.
7. Conducted statistical hypothesis testing using a One-Tailed Two-Proportion Z-Test.
8. Prepared a business recommendation based on both statistical evidence and business impact.

---

# Hypothesis Test Summary

A **One-Tailed Two-Proportion Z-Test** was used to determine whether the Treatment group achieved a statistically significant improvement in Paid Conversion Rate.

### Hypotheses

**Null Hypothesis (H₀):** The new onboarding campaign does not improve Paid Conversion Rate.

**Alternative Hypothesis (H₁):** The new onboarding campaign improves Paid Conversion Rate.

### Results

| Metric                    |  Result |
| ------------------------- | ------: |
| Control Conversion Rate   |   3.19% |
| Treatment Conversion Rate |   7.04% |
| Z-Statistic               | 3.26398 |
| P-value                   | 0.00055 |
| Significance Level        |    0.05 |

Since the calculated p-value is less than the significance level, the Null Hypothesis was rejected.

The analysis provides strong statistical evidence that the new onboarding campaign significantly improves the Paid Conversion Rate.

---

# Guardrail Metrics Considered

The final recommendation was not based only on the North Star Metric.

The following guardrail metrics were evaluated:

| Guardrail Metric                | Observation                                             |
| ------------------------------- | ------------------------------------------------------- |
| Refund Rate                     | Very low (3 refund requests in Treatment group)         |
| Support Ticket Rate             | Slight increase in Treatment group; requires monitoring |
| Average Engagement Score        | Improved in Treatment group                             |
| Average Days to Convert         | Reduced from 8.86 to 6.40 days                          |
| Average Revenue Per User (ARPU) | Improved in Treatment group                             |

Overall, the guardrail metrics indicated no major business risks that would prevent implementation of the new onboarding campaign.

---

# Final Recommendation

Based on the experiment results, statistical analysis and business evaluation, I recommend launching the new onboarding campaign for all users.

This recommendation is supported by the following findings:

* Paid Conversion Rate increased from **3.19%** to **7.04%**.
* The improvement was statistically significant (p-value = 0.00055).
* Supporting metrics such as Landing Page Visits, Trial Starts, Onboarding Completion, Engagement Score and ARPU also improved.
* Guardrail metrics did not indicate any major business risk.
* Most customer segments showed positive performance.

Although the Social Traffic segment showed comparatively weaker performance and Support Ticket Rate increased slightly, these risks are manageable through post-launch monitoring and do not outweigh the overall business benefits.

---

# Assumptions and Limitations

The following assumptions and limitations should be considered while interpreting the results:

* The experiment data is assumed to be accurate after the cleaning and validation process.
* User assignment to the Control and Treatment groups is assumed to be random.
* The analysis is based only on the available experiment period.
* Long-term customer retention and customer lifetime value were not included in this study.
* The Social Traffic segment showed relatively weaker performance and should continue to be monitored after deployment.
* The slight increase in Support Ticket Rate should also be monitored during the initial rollout.

---

# Screenshots Included

The repository includes the following screenshots to support the analysis:

| Screenshot                   | Description                                                    |
| ---------------------------- | -------------------------------------------------------------- |
| `kpi_tree_preview.png`       | Screenshot of KPI Tree prepared in PowerPoint                  |
| `kpi_tree.png`               | Final KPI Tree                                                 |
| `summary_metrics.png`        | Summary metrics comparing the Control and Treatment groups     |
| `hypothesis_test_output.png` | Excel output showing hypothesis test calculations and decision |

---

# Repository Structure

part2_kpi_experiment/
├── data/
│   └── campaign_experiment_data.xlsx
├── analysis/
│   ├── experiment_analysis.xlsx
│   └── hypothesis_test_notes.md
├── outputs/
│   ├── kpi_tree.png
│   ├── experiment_summary.xlsx
│   └── recommendation_memo.md
├── screenshots/
│   ├── summary_metrics.png
│   ├── hypothesis_test_output.png
│   └── kpi_tree_preview.png
└── README.md


---

# Tools Used

* Microsoft Excel 2013
* Pivot Tables
* Excel Functions
* Two-Proportion Z-Test
* Microsoft PowerPoint

---

# Conclusion

This project demonstrates a complete A/B testing workflow from business problem identification to statistical validation and business recommendation. The analysis confirmed that the new onboarding campaign significantly improves Paid Conversion Rate while maintaining acceptable guardrail metrics. Therefore, the campaign is recommended for full deployment with continued monitoring of key guardrail metrics and the Social Traffic segment.
