# Intermediate SQL - Sales Analysis

## Overview
Analysis of customer behavior, retention and lifetime value for an e-commerce company to improve customer retention and maximize revenue.

## Business Questions
1. **Customer Segmentation:** Who are our most valuable customers?
2. **Cohort Analysis:** How do different customer groups generate revenue?
3. **Retention Analysis:** Which customers haven't purchased recently?

## Analysis Approach

### 1. Customer Segmentation Analysis
- Categorized customers based on total lifetime value(LTV)
- Assigned customers to High, Mid, and Low-value segments
- Calculated key metrics: total revenue

🖥️ Query: [1_customer_segmentation.sql](/1_customer_segmentation.sql)

**📈 Visualization:**

![Customer Segmentation](/images/1_customer_segmentation.png)

📊 **Key Findings:**
- High-Value customers drive ~66% of total LTV ($135.4M) despite being the smallest segment by count(only 25%).

- Mid-Value customers contribute ~32% of LTV ($66.6M), representing a strong middle tier.

- Low-Value customers account for only ~2% of LTV ($4.3M) while making up the largest share of customers.

💡 **Business Insights:**
- Protect High-Value customers: With ~66% LTV, focus on retention strategies like loyalty programs to minimize churn.

- Upsell Mid-Value customers: With ~32% LTV, targeted upselling could lift them toward High-Value status.

- Reassess Low-Value customers: Despite their volume, they add little revenue (~2%). Consider re-engagement tactics or adopt low-cost servicing to maintain profitability.

### 2. Cohort Analysis
- Tracked revenue and customer count per cohorts
- Cohorts were grouped by year of first purchase
- Analyzed customer retention at a cohort level

🖥️ Query:[2_cohort_analysis.sql](/2_cohort_analysis.sql)

**📈 Visualization:**

![Cohort Analysis](/images/2_cohort_analysis.png)

📊 **Key Findings:**
- Peak Growth Years: 2018 and 2019 saw the strongest expansion, with customer counts and revenue both peaking before dipping in 2020.

- Revenue per Customer Trend: Cohorts from 2016–2019 maintained higher average revenue per customer (~$2.8K), but newer cohorts (2020–2024) show declining spend per customer.

- Recent Downshift: While customer acquisition picked up again in 2022, per-customer revenue is dropping — signaling weaker retention or lower-value customers.

💡 **Business Insights:**
- Declining Customer Value – Average revenue per customer peaked around 2016–2019 (near $2.8k–$2.9k) but has since steadily declined, dropping below $2k by 2024. This suggests that while more customers are joining, they’re spending less individually.

- Shift in Growth Strategy – The business may have focused more on volume acquisition in later years (especially 2018–2022) at the expense of customer value. This often happens when expansion prioritizes new sign-ups without the same level of monetization or upselling.

- Retention & Monetization Challenge – The downward revenue-per-customer trend signals potential issues with long-term retention, customer engagement, or product pricing. Newer cohorts might not be adopting premium features or sticking around long enough to spend as much as earlier ones.

### 3. Retention Analysis
- Identified customers at risk of churning
- Analyzed last purchase patterns
- Calculated customer-specific metrics

🖥️ Query: [3_retention_analysis.sql](/3_retention_analysis.sql)

**📈 Visualization:**

![Retention Analysis](/images/3_retention_analysis.png)

📊 **Key Findings:**
- Consistently High Churn: Across all cohorts, churn remains around 90%, signaling a systemic issue with long-term customer retention.

- Retention rates across all cohorts are consistently low, with only around 8-10% of customers remaining active after the initial period.

- Retention Bottleneck: Even with higher acquisition in recent years (2022-2023), the inability to retain customers suggests that growth efforts risk being wasted without stronger retention strategies.

💡 **Business Insights:**
- The consistently low active customer rate shows a lack of loyalty; enhancing onboarding with incentives, loyalty perks, and personalized experiences in the first 1–2 years to boost stickiness.

- Win back high-value churned customers through targeted reactivation campaigns instead of broad, generic efforts to maximize ROI.

- Anticipate churn by tracking risk signals and proactively engaging at-risk customers before they disengage
- The stagnant performance across cohorts suggests that past efforts have had no measurable impact, so it's time to re-evaluate strategies and implement new initiatives with clear goals.

## Strategic Recommendation
Bringing together the cohort, segmentation, and retention analyses, one message stands out: growth hinges on keeping customers longer and unlocking more value from them. The most strategic move is to double down on early engagement, focused retention for high-value cohorts, and proactive churn prevention. Done right, this doesn’t just stop revenue leakage, it builds a stronger, more resilient customer base that fuels sustainable growth.

## Conlcusion
The path to growth isn’t more customers — it’s deeper, longer-lasting relationships with the right ones.

## Technical Details
- **Database:** PostgreSQL
- **Analysis Tools:** PostgreSQL
- **Visualization:** ChatGPT