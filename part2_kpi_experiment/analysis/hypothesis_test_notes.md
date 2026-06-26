# Hypothesis Test Notes

# Task Objective

The objective of this hypothesis test is to determine whether the new onboarding campaign significantly improves the **Paid Conversion Rate** compared to the existing onboarding process.

The results of this analysis will help the business decide whether the new onboarding campaign should be launched for all users.

---

# 1. Metric Selected for Hypothesis Testing

**Selected Metric:** Paid Conversion Rate

## Why was Paid Conversion Rate selected?

Paid Conversion Rate was selected because it is the **North Star Metric** of this experiment. The main objective of the new onboarding campaign is to increase the number of users who become paid subscribers.

Other metrics such as Landing Page Visit Rate, Trial Start Rate and Engagement Score are supporting metrics. They help explain user behaviour but do not directly measure whether the business objective has been achieved.

Average Revenue Per User (ARPU) is an important business outcome metric, but it is influenced by several additional factors such as pricing, subscription plans and customer spending behaviour. Therefore, it is not the most appropriate metric for evaluating the success of the onboarding campaign.

For these reasons, Paid Conversion Rate was selected as the primary metric for hypothesis testing.

---

# 2. Hypotheses

## Null Hypothesis (H₀)

The new onboarding campaign does **not** improve the Paid Conversion Rate compared to the existing onboarding process.

Any observed difference between the Control and Treatment groups is assumed to be due to random variation.

---

## Alternative Hypothesis (H₁)

The new onboarding campaign **improves** the Paid Conversion Rate compared to the existing onboarding process.

The observed improvement is statistically significant and provides sufficient evidence that the Treatment group performs better than the Control group.

---

# 3. Selection of Hypothesis Test

## Selected Test

**One-Tailed Two-Proportion Z-Test**

---

## Why was a One-Tailed Test selected?

The objective of this experiment is to determine whether the new onboarding campaign **improves** the Paid Conversion Rate.

The business decision is whether the new campaign should be launched for all users. Therefore, only improvement in the Treatment group is relevant.

If the Treatment group performs worse than the Control group, the company would simply continue using the existing onboarding process.

Since the business objective is directional (improvement only), a **one-tailed test** is the most appropriate choice.

---

## Why was a Two-Tailed Test not selected?

A two-tailed test is used when the objective is to determine whether there is **any statistically significant difference** between two groups, regardless of whether the difference is positive or negative.

In this experiment, the objective is not to determine whether the Treatment group is simply different from the Control group. Instead, the objective is to determine whether the Treatment group performs **better** than the Control group.

Therefore, a one-tailed test directly answers the business question.

---

# 4. Why was a Two-Proportion Z-Test selected?

The response variable (**converted_to_paid**) contains only two possible values:

* 1 = Converted
* 0 = Not Converted

Therefore, the experiment compares the **proportion of users who converted to paid subscribers** in the Control and Treatment groups.

Since the experiment compares two independent proportions using a large sample size (690 users in the Control group and 710 users in the Treatment group), the **Two-Proportion Z-Test** is the most appropriate statistical test.

---

## Why was a Two-Sample t-Test not selected?

A Two-Sample t-Test is used to compare the **mean of a continuous numerical variable** between two groups.

Examples include:

* Average Revenue
* Average Engagement Score
* Average Days to Convert

In this experiment, the selected metric is Paid Conversion Rate, which is calculated from a binary variable (0 or 1), not a continuous numerical variable.

Therefore, a Two-Sample t-Test is not the most appropriate choice.

---

## Why was a Chi-Square Test not selected?

A Chi-Square Test is commonly used to determine whether there is an association between two categorical variables.

Examples include:

* Device Type vs Conversion
* Region vs Subscription Plan
* Traffic Source vs Refund Request

Although a Chi-Square Test could also be applied to binary categorical data, the objective of this experiment is specifically to compare the conversion proportions between two independent groups.

Since the experiment focuses on comparing two conversion rates rather than testing the association between categorical variables, the Two-Proportion Z-Test is a more direct and appropriate statistical test.

---

# 5. Significance Level

A significance level of **5% (α = 0.05)** was selected.

This means that the company is willing to accept a maximum **5% probability of rejecting the Null Hypothesis when it is actually true**.

In simple words, the company accepts only a small risk of concluding that the new onboarding campaign improves Paid Conversion Rate when the observed improvement actually occurred due to random variation.

A significance level of 5% is widely used in business experiments and A/B testing because it provides a good balance between confidence and decision-making risk.

---

## Type I Error (False Positive)

A Type I Error occurs when the Null Hypothesis is rejected even though it is actually true.

In this experiment, this would mean recommending the new onboarding campaign for all users even though it does not actually improve the Paid Conversion Rate.

---

## Type II Error (False Negative)

A Type II Error occurs when the Null Hypothesis is not rejected even though it is false.

In this experiment, this would mean concluding that the new onboarding campaign does not improve the Paid Conversion Rate even though it actually does. As a result, the company may miss an opportunity to implement a better onboarding experience.

---

# 6. Test Inputs

| Metric                         | Value |
| ------------------------------ | ----: |
| Control Users (n₁)             |   690 |
| Treatment Users (n₂)           |   710 |
| Control Conversions (x₁)       |    22 |
| Treatment Conversions (x₂)     |    50 |
| Control Conversion Rate (p₁)   | 3.19% |
| Treatment Conversion Rate (p₂) | 7.04% |

---

# 7. Test Calculations

| Metric            |  Result |
| ----------------- | ------: |
| Pooled Proportion | 5.1429% |
| Standard Error    | 1.1807% |
| Z-Statistic       | 3.26398 |
| P-value           | 0.00055 |

---

# 8. Decision Rule

If the calculated **p-value ≤ 0.05**, the Null Hypothesis will be rejected.

If the calculated **p-value > 0.05**, the Null Hypothesis will not be rejected.

---

# 9. Decision

The calculated **p-value (0.00055)** is much smaller than the selected significance level (**0.05**).

Since the p-value is less than α, the **Null Hypothesis is rejected**.

---

# 10. Business Interpretation

The hypothesis test indicates that the increase in Paid Conversion Rate observed in the Treatment group is statistically significant and is unlikely to have occurred due to random variation.

This provides sufficient statistical evidence that the new onboarding campaign performs better than the existing onboarding process in converting users into paid subscribers.

However, the final business recommendation should not be based only on statistical significance. Guardrail metrics such as Refund Rate, Support Ticket Rate, Engagement Score and Days to Convert should also be evaluated before making the final launch decision.

---

# 11. Summary

The Two-Proportion Z-Test confirmed that the Treatment group achieved a statistically significant improvement in Paid Conversion Rate compared to the Control group.

Since the p-value (0.00055) is much smaller than the significance level (0.05), the Null Hypothesis was rejected.

Based on the hypothesis test, there is strong statistical evidence that the new onboarding campaign improves user conversion. The final recommendation will also consider guardrail metrics and segment-level analysis before recommending a full rollout.
