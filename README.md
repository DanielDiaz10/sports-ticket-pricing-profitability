# Sports Ticket Pricing & Profitability Analysis

## Project Overview

This project evaluates ticket pricing and promotional package strategies using a Portland Trail Blazers academic business case.

The objective is to understand customer preferences, estimate market share, and determine whether introducing additional ticket packages could improve financial performance.

## Tools and Methods

- Microsoft Excel
- Conjoint Analysis
- Multinomial Logit Model
- Market Share Estimation
- Financial Modeling
- Scenario Analysis
- Data Visualization

## Business Questions

1. Which ticket package attributes are most important to customers?
2. What is the estimated market share of the original three ticket packages?
3. How would introducing two additional packages affect market share?
4. Would expanding the ticket offerings improve revenue and modeled contribution?

## Methodology

The analysis uses customer utility scores across four attributes: number of games, ticket price, seating location, and promotional items.

A multinomial logit model was used to estimate the market share of each ticket package based on its total utility.

Two scenarios were compared using an assumed market size of 10,000 ticket packages.

- Baseline Scenario: Three ticket packages
- Expanded Scenario: Five ticket packages

Revenue and promotional costs were calculated for both scenarios to evaluate their financial performance.

## Customer Preferences

| Attribute | Relative Importance |
|---|---:|
| Seating Location | 39.5% |
| Ticket Price | 37.6% |
| Number of Games | 11.8% |
| Promotional Item | 11.1% |

Seating location and ticket price were the most influential attributes, accounting for approximately 77% of relative customer preference importance.

## Financial Results

| Metric | Baseline | Expanded |
|---|---:|---:|
| Ticket Packages Offered | 3 | 5 |
| Expected Packages Sold | 10,000 | 10,000 |
| Revenue | $2,550,545 | $2,977,390 |
| Promotional Costs | $113,748 | $123,966 |
| Modeled Contribution | $2,436,797 | $2,853,423 |

### Key Findings

- Projected revenue increased by approximately 16.7%.
- Modeled contribution increased by approximately $416,626.
- The expanded offering generated a 17.1% improvement in modeled contribution.
- Seating location and ticket price were the primary drivers of customer preferences.

## Business Recommendation

Based on the model results, I would recommend evaluating the introduction of the two additional ticket packages.

The expanded offering provides customers with more options while increasing projected revenue and modeled contribution.

I would also recommend prioritizing seating location and pricing when developing future promotional packages, given their relative importance to customers.

## Limitations

- The analysis assumes a fixed market size of 10,000 packages.
- Customer preferences are based on the utility scores provided in the academic case.
- Market share estimates are conditional on customers selecting one of the available packages.
- Modeled contribution excludes operating expenses other than the specified promotional costs.
- Results represent projected outcomes rather than actual business performance.

## Project Files

The Excel workbook contains the original pricing model, financial calculations, scenario comparisons, and a summary worksheet with charts.

## Data Source

Academic case from Venkatesan, Farris, and Wilcox,
pages 55–76, Table 6-1: Utility Score Data.

## Academic Context

Completed as part of the Marketing Analytics coursework
for the Master of Science in Business Analytics program
at Arizona State University.

## Visualizations

### Customer Preference Importance

Seating location (39.5%) and ticket price (37.6%) were the most influential attributes in customer preferences.

![Customer Preference Importance](visualizations/customer_preferences.png)

### Financial Scenario Comparison

Expanding from three to five ticket packages increased modeled contribution by approximately $416,626 (17.1%), assuming a fixed market size of 10,000 packages.

![Financial Scenario Comparison](visualizations/financial_comparison.png)

## Excel Model

[View or download the Excel model](Sports_Ticket_Pricing_Model.xlsx)
