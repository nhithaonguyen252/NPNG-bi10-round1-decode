# NPNG-bi10-round1-decode

Team submission for **Business Intelligence Season 10 (Round 1)** — deck *"No pain no gain"* (`BI10-ROUND1-DECODE`, September 2026)[cite: 8, 9, 30].

- **Team:** Nguyễn Trần Thảo Nhi (Team Leader), Nguyễn Tuấn Kiệt, Trần Nguyễn Thu Hà, Trương Vũ Phúc[cite: 9]
- **Domain:** Consumer Finance / Proactive Financial Wellbeing & Customer Segmentation
- **Policy Note:** This project is **not** a credit-risk scoring exercise. `financial_health_score` is treated strictly as a wellbeing indicator and is never used to approve, deny, reduce, or cancel credit access.

## Dataset & Methodology

Analysis was conducted in **Python** (`pandas`, `seaborn`, `scikit-learn` on Google Colab) using two linked synthetic 2025 datasets joined on `consumer_id`:

- **`consumer_transactions_2025`**: 1,852,394 transaction-level records across 999 customers, 693 merchants, and 34 provinces/cities (no duplicate `transaction_id`, no missing critical fields).
- **`consumer_financial_health_engagement_2025`**: 10,992 consumer-month records covering health scores, engagement scores, and ratio-based indicators.
- **Grain & Aggregation**: Tasks 1–3 operate at the consumer-month level (10,992 rows); Tasks 4–5 aggregate to the customer level (999 unique customers) using ratio-based comparisons rather than raw VND salaries due to synthetic inflation.

---

## Key Findings

1. **Spending & Channel Dynamics**
   Annual spending reached **VND 3.24T**, rising **+179.89%** from February to December (peak **VND 488.0B** in December), driven mainly by transaction volume (**+187.33%**). Offline POS still accounts for **58.54%** of spend vs. **41.47%** via digital channels.

2. **Financial Health & Risk Drivers**
   - **72.46%** of consumer-months are Stable (60–79), **22.35%** At-Risk (40–59), **4.32%** Healthy (≥ 80), and **0.86%** severely stressed (< 40).
   - Strongest negative drivers are spend-to-income ratio ($r = -0.90$) and credit utilization ($r = -0.86$), while essential spend ratio acts as a buffer ($r = +0.48$).
   - Stressed users (< 40) put **71.6%** into discretionary categories vs. **40.5%** for Healthy users.

3. **High-Activity "Danger Zone"**
   Identified **59 customers (5.91%)** with health < 40 and engagement ≥ 75, averaging **131 transactions/month** and **199% spend-to-income** — calling for non-punitive restructuring/nudges rather than abrupt card cuts.

4. **Engagement & Under-Engaged Cohort**
   Recency is the sharpest churn/disengagement signal (Disengaged: **19.7 inactive days** vs. ~0 days for engaged cohorts). Using a relative bottom-20% cutoff among Healthy users surfaces **75 customers (7.51%)** for retention nudges.

---

## Customer Segmentation (K-Means)

After dropping near-duplicate features (`category_diversity` with $r = 0.94$ vs. engagement; `spend_to_income_ratio` with $r = -0.88$ vs. health) and evaluating $k = 3\text{–}8$, **$k = 4$** achieved the highest silhouette score (**0.312**) with 100% coverage across all 999 customers:

| Segment | Customers | Share | Profile / Notes |
| :--- | :---: | :---: | :--- |
| **Healthy & Highly Engaged** | 494 | 49.4% | Strong baseline health & activity; wealth/investment cross-sell fit |
| **Stretched but Highly Engaged** | 416 | 41.6% | High spend-to-income pressure; holds 54 of 59 Danger Zone users |
| **Emerging Digital** | 84 | 8.4% | Shorter tenure, online-skewed; lower engagement reflects history |
| **New & Early-Dormant** | 5 | 0.5% | Very recent / inactive; monitor for early churn |

---

## Recommended Interventions

Six non-punitive actions were sized by customer reach (62–250 customers) and validated against independent evidence metrics to avoid circularity:

- **250 reach (25.0%):** Financial-planning reminders, budgeting tools, spend alerts
- **123 reach (12.3%):** Financial education
- **75 reach (7.5%):** Digital-channel nudges
- **62 reach (6.2%):** Product suggestions

---

## Limitations & Future Work

- **Tenure & Missingness:** 9.1% of customers have < 12 months of history (provisional), and 8.1% lacked a December record (recency median-imputed).
- **Next Steps:** Add bootstrap stability checks for K-Means, track month-by-month regime shifts, feed target cohorts into a time-split `next_month_low_health_flag` model, and recalibrate thresholds on production data.
  
## Repository Structure

```text
├── README.md
├── BI10.ipynb
├── No pain no gain_BI10_R01.pdf
├── charts/
└── tables/


