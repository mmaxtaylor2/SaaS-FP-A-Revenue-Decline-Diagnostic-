# SaaS Growth Diagnostic: Methodology

The full write-up behind the [README](README.md): framework, assumptions, outputs and screenshots.

## Business Question 

Why does growth keep slowing even though the company adds the same number of customers every month, and which levers matter most for restoring growth?

This project examines whether revenue deterioration is driven by customer churn dynamics, insufficient new customer acquisition, or internal cost structure decisions — and how FP&A teams should diagnose and respond.

## Why This Matters 

In SaaS businesses, revenue slowdowns are often misattributed to short-term market conditions rather than underlying customer behavior. FP&A teams are responsible for moving beyond surface-level variances and identifying the **true drivers of performance deterioration**.

This analysis mirrors real-world FP&A responsibilities such as:

Monthly actuals vs. budget variance analysis
Executive and board-level performance reviews
Re-forecasting and resource allocation decisions

The objective is not simply to forecast revenue, but to explain **why performance is deviating from plan and what actions leadership should take as a result.**

## Analytical Framework 

The model is constructed as an end-to-end, driver-based SaaS FP&A system designed to replicate how finance teams analyze operating performance:

Customer cohort modeling (new adds, churned customers, net change)
Monthly MRR build and ARR roll-forward driven by customer behavior
Revenue mix analysis (subscription vs. services)
Gross margin modeling and operating expense structure
EBITDA and cash flow impact
Six-chart executive dashboard highlighting key performance drivers

All outputs are linked dynamically to underlying operating assumptions to ensure transparency and traceability.

## Key Assumptions

Customer growth and churn are modeled as primary revenue drivers
Subscription revenue represents the core economic engine of the business
Operating expenses are partially fixed, creating operating leverage risk as revenue slows

Assumptions are designed to reflect realistic SaaS economics rather than best-case outcomes.

## Key Findings 

Growth slows because **churn grows with the customer base while new adds stay flat at 300 a month**. Churn rises from 250 customers in month 1 to 293 by month 37
Net adds shrink from 70 a month to about 30, so MRR growth slows from 0.67% a month to 0.26%
At 2.5% monthly churn and 0.2% reactivation, the base levels off around 13,000 customers. Growth past that point has to come from lower churn, more new customers or higher prices
Operating expenses step up with the hiring plan faster than revenue grows, so losses widen over the forecast

These results suggest the slowdown is structural and customer-driven, not temporary.

## Decision Implications 

Retention-focused initiatives deliver higher ROI than incremental customer acquisition spend
Operating expense growth must be re-phased to align with net revenue realities
Leadership should prioritize churn reduction before pursuing aggressive growth targets
Forecasts and budgets should be rebuilt around customer behavior rather than top-line assumptions

This project demonstrates how FP&A teams translate operating data into **decision-relevant insight**, rather than static financial reporting.

---

## Appendix: Model Screenshots 

*Screenshots reflect the executive review and decision-support layers of the model.  
The full underlying model is available via the view-only Google Sheet link above.*

## Core Model Drivers

### Assumptions
![SaaS Assumptions](assets/SaaS%20Assumptions.png)

### Customer & ARR Build
![SaaS Customer ARR Build](assets/SaaS%20Customer%20ARR%20Build.png)

### Operating Margin (P&L)
![SaaS Operating Model P&L](assets/SaaS%20Operating%20Model%20(P&L).png)

### Scenario Analysis
![SaaS Scenario Analysis](assets/SaaS%20Scenario%20Analysis%20.png)
