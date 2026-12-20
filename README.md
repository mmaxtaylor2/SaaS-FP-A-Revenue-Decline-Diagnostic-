# SaaS Growth Diagnostic

**Skills:** Google Sheets · driver-based planning · SaaS metrics (MRR, ARR, churn, NRR) · cohort roll-forward · scenario analysis

I built a driver-based model of a SaaS company with 10,000 customers on three pricing tiers to answer one question: why does growth keep slowing even though the company adds the same number of customers every month?

**Model (Google Sheets, view only):** [open the model](https://docs.google.com/spreadsheets/d/18n6vxnIcwhgJ9zdCV0_b5v4IeoBYBlg3uhyGDpm3fnk/edit?usp=sharing)

![Churn catches up with new adds](assets/customer_growth.png)

**What I found**
- **Churn grows with the customer base, but new adds don't.** At 2.5% a month, churn goes from 250 customers in month 1 to 293 by month 37, while new adds stay flat at 300
- **Net adds shrink from 70 a month to about 30,** so MRR growth slows from 0.67% a month to 0.26%. The base grows from 10,000 to about 11,760 customers over three years
- **The base levels off around 13,000 customers.** That's where churn plus reactivations cancel out 300 new adds a month. Beyond that, more growth has to come from lower churn, more new customers or higher prices
- So the first lever to pull is retention. Every 0.5 point cut in monthly churn raises that ceiling by about 3,600 customers

**How it works:** customer movement (new, churned, reactivated) drives customers by tier, tier pricing drives MRR, and expansion and contraction get added on top. ARR, the P&L, working capital and cash flow all link back to the assumptions tab, and a scenario tab switches between base, upside and downside.

**Notes:** full framework and model screenshots: [METHODOLOGY.md](METHODOLOGY.md).

## Pipeline

```mermaid
flowchart LR
    S0["Assumptions<br/>churn, adds, pricing"]
    S1["Customer roll-forward<br/>by tier"]
    S2["MRR and ARR<br/>bridge"]
    S3["P&L, working capital<br/>and cash flow"]
    S4["Scenarios<br/>base, upside, downside"]
    S0 --> S1 --> S2 --> S3 --> S4
```
