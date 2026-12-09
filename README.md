# Amazon E-Commerce Marketplace Analysis

A Power BI portfolio project exploring order activity, customer behavior, product performance, and profitability in a UK marketplace dataset.

## Project Overview

This project analyzes marketplace transactions from January through October 2026. The Power BI report contains three interactive pages:

- **Overview** — revenue and profit trends, order status, category profitability, top products, and headline KPIs.
- **Order Analysis** — product demand, orders by category, and order mix by shipping and payment method.
- **Customer Analysis** — customer registrations, UK regions, repeat order activity, and Prime membership.

The goal is to understand what is happening across sales, customers, and orders, then identify practical follow-up actions. The dataset description notes a mid-July Prime Day sales spike.

## Dataset

Source: [Amazon E-Commerce Marketplace Dataset on Kaggle](https://www.kaggle.com/datasets/tundesundayadebayo/amazon-e-commerce-marketplace-dataset)

The dataset contains four CSV files:

| File | Contents |
|---|---|
| orders.csv | 4,352 order-item rows with dates, customer and product keys, quantities, discounts, shipping and payment details, status, revenue, cost, profit, and customer ratings |
| products.csv | 20 products across six categories, with prices, unit costs, catalog ratings, and historical review counts |
| customers.csv | 800 customer profiles with UK region, Prime membership, and account creation date |
| data_dictionary.csv | Field definitions and data types |

**Data grain:** each row in orders.csv represents an item within an order, not a complete order. The table contains 3,200 distinct order IDs.

### Metric Definitions

- **Total Revenue:** sum of revenue for Delivered items. The source revenue field includes shipping fees.
- **Net Profit:** sum of estimated net profit for Delivered items. The dataset describes this as after product cost and fulfillment overhead.
- **Delivered Orders:** distinct order IDs with Delivered items; 2,964 in the full dataset.
- **AOV:** Delivered Revenue divided by Delivered Orders; £61.73 in the full dataset.
- **Customers with Orders:** distinct customer IDs present in the transaction table; 785 customers.
- **July discount average:** arithmetic mean of the recorded discount percentage across Delivered order-item rows, not weighted by item value.

Financial measures use Delivered items because Returned and Cancelled rows still contain positive revenue and profit in the source data. Returned and Cancelled records are analyzed separately as order-status outcomes rather than deducted from revenue.

## Dashboard Pages

### 1. Overview

The Overview page presents headline KPIs and monthly revenue and profit trends, plus order status, net profit by category, and the five products with the highest delivered net profit. The Prime membership filter supports cohort exploration.

Key takeaways:

- Home & Kitchen and Electronics generated the highest delivered net profit, at **£30.1K each**. Together they contributed about **59.7%** of delivered net profit.
- July shows a sharp increase in revenue, profit, orders, and units.
- The page distinguishes the full registered customer base (800) from customers appearing in orders (785).

### 2. Order Analysis

This page examines product demand, the number of orders containing products in each category, and order mix by shipping and payment methods. Month and Prime membership filters support period and cohort exploration.

The product ranking distinguishes two views of demand:

- **Units sold** sums the item quantities.
- **Order count** counts distinct orders containing a product.

### 3. Customer Analysis

This page explores customer registrations, UK regional distribution, customers with the most distinct orders, and the Prime/non-Prime split.

- The customer table has **494 Prime members** and **306 non-Prime members**.
- **785 of 800** customers appear in the transaction table.
- Registrations by account-created year are 211 (2023), 212 (2024), 210 (2025), and 167 (2026 through September 12).

The lower 2026 annual total does not indicate a registration decline: 2026 is incomplete. A like-for-like comparison through September 12 shows **167 registrations in 2026 versus 137 in 2025**, an increase of **21.9%**. Therefore, the available data does not show an actual decline through September 12.

If a decline appears after the year is complete, possible explanations to investigate include reduced marketing or customer-acquisition activity, a change in the mix of acquisition channels, seasonal patterns or stronger competition, and friction in the registration process or changes in how registrations are captured. These are hypotheses, not findings: this dataset contains no campaign, channel, website-traffic, competitor, or registration-funnel data to confirm them.

## Key Finding: Mid-July Promotion Spike

The comparison below uses equal five-day windows on the same weekdays: July 6–10 (before), July 13–17 (observed event window), and July 20–24 (after). Revenue and profit include Delivered items only.

| Five-day window | Mean discount | Delivered orders | Units | Revenue | Net profit | Profit margin |
|---|---:|---:|---:|---:|---:|---:|
| July 6–10 | 1.07% | 41 | 60 | £2,217.02 | £1,225.02 | 55.2% |
| **July 13–17** | **20.69%** | **280** | **422** | **£13,957.50** | **£6,363.00** | **45.6%** |
| July 20–24 | 2.54% | 42 | 65 | £3,140.61 | £1,749.11 | 55.7% |

During July 13–17, units were about **7.0 times** and revenue about **6.3 times** the July 6–10 comparison window. Net profit was about **5.2 times** higher, although profit margin was about **9.7 percentage points lower**. The pattern is consistent with a promotion-driven volume spike: higher discounts coincided with many more orders and units while reducing margin.

This is an observed association, not proof that discounts alone caused the increase. The dataset does not include site visits, impressions, promotion exposure, inventory availability, or campaign spend. The dataset description identifies a mid-July Prime Day sales spike, which is consistent with the observed pattern.

## Data Limitations and Interpretation

- The orders table is at item level. Some orders contain items with different statuses: **211 distinct orders** have more than one item status. Therefore, counting distinct orders separately within Delivered, Returned, and Cancelled can make status categories overlap. A status mix should use item counts or a clearly defined order-level status rule; its percentages should not be presented as mutually exclusive order shares without that rule.
- The customer registration data ends on **September 12, 2026**, while transaction dates continue through October. The 2026 registration total is a partial-year figure.
- There is no site traffic or product impression data, so conversion rate and causal promotional lift cannot be calculated.
- The dataset does not provide refund amounts, return dates, delivery dates, or return reasons.

## Recommendations

1. Evaluate promotions using units, revenue, net profit, and margin together; do not judge a discount only by sales volume.
2. Compare customer registrations over equal date windows and keep partial-year labels visible.
3. Prioritize product and category follow-up using delivered profit, sales volume, and return rates together.
4. Track sessions, impressions, promotion exposure, campaign cost, inventory, refund amounts, return dates, delivery dates, and return reasons to improve future causal and operational analysis.
5. Define order-status measures at the correct grain so a single order with multiple item statuses is not misrepresented as one exclusive status.

## Project Files

- **data/** — the four source CSV files.
- **dashboard/** — the Power BI report and three page screenshots.

### Dashboard Screenshots

#### Overview
![Overview dashboard](dashboard/Overview.png)

#### Order Analysis
![Order Analysis dashboard](dashboard/Order%20Analysis.png)

#### Customer Analysis
![Customer Analysis dashboard](dashboard/Customer%20Analysis.png)

## Tools

- Microsoft Power BI
- DAX
- CSV dataset
