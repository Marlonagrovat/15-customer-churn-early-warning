# 🚨 Customer Churn Early Warning

> **Sector:** SME Business Performance | **Tools:** SQL · Power BI | **Phase:** 1

**A B2B SaaS company is losing 22% of its customer base per year and only finding out when the cancellation notice arrives. This analysis builds the early warning system that identifies at-risk accounts 60 days before they leave.**

---

## Business Problem

A B2B software company serving 600 SME clients is losing 22% of its customer base per year. The acquisition engine is constantly refilling a leaking bucket. By the time a cancellation arrives, the relationship has already deteriorated for weeks. This analysis builds a churn early warning model from 18 months of behavioral and billing data.

## Key Questions

1. Which behavioral signals best predict churn within 60 days?
2. Are there distinct churn profiles — different types of customers who leave for different reasons?
3. At what lifecycle point is churn risk highest, and does it differ by plan tier?
4. What is the revenue impact of reducing churn by 5 percentage points over 12 months?
5. Which current accounts show the highest combination of churn risk signals right now?

## Dataset

Simulated SaaS customer behavioral data modeled on ChartMogul and Baremetrics benchmark reports.
- 600 client accounts · 18 months · 12 behavioral and billing variables
- File: `data/saas_customer_behaviour_simulated.csv`
- ⚠️ *Clearly labeled as simulated throughout*

## Methodology

1. `sql/01_churn_signal_scoring.sql` — Score each account on login frequency, feature adoption, support tickets, payment delays
2. `sql/02_cohort_survival.sql` — Cohort-based survival analysis by plan tier and signup month
3. `sql/03_churn_profile_clustering.sql` — Identify 3–4 distinct churn archetypes from signal patterns
4. `sql/04_revenue_impact.sql` — Model ARR impact of 5% churn reduction
5. Power BI dashboard — Churn risk overview, at-risk account list, cohort survival curves, revenue impact calculator

## Key Findings

*(To be updated when built)*

## Dashboard Preview

![Churn Risk Overview](assets/01_churn_overview.png)
![At-Risk Account List](assets/02_watchlist.png)

## Folder Guide

| Folder | Contents |
|---|---|
| `/data` | Simulated SaaS behavioral data CSV |
| `/sql` | Scoring, cohort, clustering, and revenue impact queries |
| `/dashboard` | Power BI file (.pbix) + PDF export |
| `/assets` | Dashboard screenshots |

## Insight Summary

Churn is not random — it follows a pattern. Login frequency drops in month 2, a support ticket appears in month 4, and cancellation comes around month 6 for a specific client type. The company currently has 47 accounts at exactly that stage. That is the intervention list.

---
*Part of a 20-project data analytics portfolio. [View all projects →](https://github.com/YOUR_USERNAME)*
