# Olist Regional Sales Dashboard

A Power BI project built on the Olist Brazilian e-commerce data. This document records the problem, the data, the model, the measures, the dashboard pages, the checks that prove the numbers, and what the data shows.

## Contents

1. [Overview](#1-overview)
2. [Purpose](#2-purpose)
3. [Data and quality](#3-data-and-quality)
4. [The model](#4-the-model)
5. [Measures](#5-measures)
6. [Validation](#6-validation)
7. [What the data shows](#7-what-the-data-shows)
8. [Assumptions and glossary](#8-assumptions-and-glossary)

## 1. Overview

| Item | Detail |
|---|---|
| Dataset | Olist Brazilian e-commerce public data: about 100,000 orders from Sep 2016 to Oct 2018 |
| Tools | Power BI Desktop: Power Query (M) for cleaning, DAX for measures |
| Model | 8 tables (2 facts, 4 dimensions, 1 hidden lookup, 1 measures table), 5 relationships, 48 measures |
| Report | Home, four analysis pages (Executive Summary, Product Performance, Geography, Delivery & Experience) and Documentation |
| Verification | Revenue of R$13,591,643.70 and 99,441 orders reconcile exactly to the source files |

## 2. Purpose

Olist is a Brazilian marketplace where small sellers sell online and Olist's logistics partners deliver. Orders have grown, but leadership suspects the growth hides late deliveries, high freight and low reviews in some regions. The data sat in separate tables, so nobody could see how sales, delivery and customer experience connect. The dashboard answers five questions.

| Question | Page |
|---|---|
| Is revenue growing, and is the growth healthy? | Executive Summary |
| Which categories drive sales, and which disappoint? | Product Performance |
| Where do deliveries, freight and reviews go wrong? | Geography |
| How late are we, and what does it cost in reviews? | Delivery & Experience |
| How many customers come back? | Executive Summary, Product Performance |

## 3. Data and quality

The model uses nine source files: orders, order items, reviews, sellers, payments, customers, products, the category translation and geolocation (used only to place customers on a map).

> [!IMPORTANT]
> Each order gets its own customer_id: 99,441 of them but only 96,096 real people (customer_unique_id). Counting customers with customer_id makes every repeat buyer look new.

| Problem found | Size | Treatment |
|---|---|---|
| Delivered orders with no delivery date; other date inconsistencies | 8; 6; 166; 23 | Flagged and kept; excluded from delivery KPIs |
| Edge months almost empty (Sep to Dec 2016, Sep to Oct 2018) | e.g. Dec 2016: 1 order | Excluded from trend and year-over-year views |
| Orders with more than one review | 547 | Keep the latest per order |
| Products with no category | 610 | Labelled Unknown |
| Categories missing from the translation file | 2 | Added by hand |
| Geolocation duplicates and points outside Brazil | 261,831 and 42 | Removed; one median point per zip prefix |

## 4. The model

| Table | One row per | Rows |
|---|---|---|
| Fact_Orders | Order, with delivery metrics, review score and customer | 99,441 |
| Fact_OrderItems | Order item (main sales fact) | 112,650 |
| Dim_Customer | Real customer with latest location | 96,096 |
| Dim_Product | Product with category | 32,951 |
| Dim_State | State, with its region | 27 |
| Dim_Date | Calendar day, 2016 to 2018 | 1,096 |
| Dim_Geography (hidden) | Zip prefix with coordinates | 19,010 |

Relationships (many-to-one, single direction): Fact_Orders to Dim_Date and Dim_Customer; Fact_OrderItems to Fact_Orders and Dim_Product; Dim_Customer to Dim_State.

### Business definitions

| Metric | Definition |
|---|---|
| Revenue | Sum of item prices. Freight is excluded and tracked separately |
| Late delivery | Delivery date later than the estimated date, on valid deliveries only (status delivered with a delivery date) |
| Freight % | Freight divided by item revenue |
| Repeat customer | A real person with 2 or more valid orders (canceled and unavailable excluded) |
| Cancellation rate | Canceled orders divided by all orders |
| Review score | One review per order: the most recent |

### Two decisions that shape the numbers

- Dates, not timestamps, decide lateness. The estimate is always midnight while delivery has a time, so a delivery at 3 pm on the promised day would count as late. Dates give 6.77% late; timestamps would give 8.11%.
- Item View measures for categories. A category filters order items, never orders, so a plain order measure repeats one figure on every bar (the plain 1-star % showed 11.5% for every category). The "(Item View)" measures count distinct orders through items and respond to categories.

## 5. Measures

All 48 measures sit in the _Measures table, in display folders (Sales, Delivery, Experience, Customers, Freight, Quality). Use is read from the dashboard screenshots of 27 November 2026; a measure may also feed a tooltip or filter that a screenshot cannot show.

### 5.1 Measures on the dashboard (20)

| Folder | Measure | Definition |
|---|---|---|
| Sales | Total Revenue | Sum of item prices. Freight is excluded. The headline revenue figure. |
| Sales | Total Orders | Distinct orders placed, any status, including orders with no items. |
| Sales | Items Sold | Number of order items (rows in Fact_OrderItems). |
| Sales | Avg Order Value | Revenue divided by orders with sales: what a typical order is worth. |
| Sales | Avg Item Price | Revenue divided by items sold: the typical price of one item. |
| Sales | Revenue PY | Revenue for the same period one year earlier, counting only Jan 2017 to Aug 2018. Blank when there is no reliable prior period (for example 2016). |
| Sales | Cumulative Revenue % (Category) | Pareto line: running share of revenue when categories are sorted from highest to lowest. |
| Sales | Top 10 Category Share % | Share of revenue earned by the 10 highest-revenue categories in the current selection. |
| Delivery | Late Orders | Valid deliveries that arrived after the estimated date (date-based). |
| Delivery | Late Delivery % | Late orders divided by valid deliveries. The headline delivery KPI. |
| Delivery | Avg Delivery Days | Average days from purchase to delivery. |
| Delivery | Avg Estimated Delivery Days | Average days promised from purchase to the estimated delivery date. |
| Delivery | Avg Delay (Late Orders) | Average days late, counting late orders only. |
| Delivery | Late Delivery % (Item View) | Late delivery % counted through order items, for category views. |
| Experience | Avg Review Score | Average review score, one review per order (the latest). |
| Experience | 1-Star % | 1-star reviews as a share of reviewed orders. |
| Experience | 1-Star Orders (Item View) | Distinct orders with a 1-star review counted through order items, for category views. |
| Customers | Repeat Customer % | Repeat customers divided by all customers. It describes each customer's whole history, so it shows the same value for every year. |
| Freight | Freight % of Revenue | Freight divided by item revenue: how much extra the customer pays to ship, relative to the goods. |
| Quality | Cancellation Rate | Canceled orders divided by all orders. |

### 5.2 Supporting measures (9): keep

| Measure | Needed by |
|---|---|
| Total Freight | Freight % of Revenue |
| Orders With Sales | Avg Order Value |
| Valid Deliveries | Late Delivery % |
| Late Orders (Item View) | Late Delivery % (Item View) |
| Reviewed Orders | 1-Star % |
| 1-Star Orders | 1-Star % |
| Total Customers (All Time) | Repeat Customer % |
| Repeat Customers | Repeat Customer % |
| Canceled Orders | Cancellation Rate |

## 6. Validation
| Check | Expected value |
|---|---|
| Revenue / freight | R$13,591,643.70 / R$2,251,909.54 |
| Orders / orders with items / order items | 99,441 / 98,666 / 112,650 |
| Customers / products / states | 96,096 / 32,951 / 27 |
| Valid deliveries / late orders / late % | 96,470 / 6,534 / 6.77% |
| Delay buckets (on time / 1-3 / 4-7 / 8+ days) | 89,936 / 1,870 / 1,802 / 2,862 |
| Avg delivery days / avg promised days | 12.50 / 24.37 |
| Reviewed orders / avg review | 98,673 / 4.09 |
| Repeat customers / canceled orders | 2,888 (3.01%) / 625 (0.63%) |

Revenue summed by region, by year and by category each equal R$13,591,643.70, and the plain and Item View late % both read 6.77%. The dashboard cards agree with the model once rounding is allowed for: R$ 14M is R$13.59M, 99K is 99,441, 6.8% is 6.77%.

## 7. What the data shows

Figures cover Jan 2017 to Aug 2018 unless stated.

- Growth, then a plateau. Jan to Aug 2018 revenue is R$7.39M against R$3.11M a year earlier (+137.3%). Monthly revenue then sat at R$0.84M to R$1.0M and fell to R$855k in August, 14% below May.
- Late deliveries spike and are rising. 6.77% overall, but 12.4% in Nov 2017, 14.1% in Feb 2018 and 19.0% in Mar 2018. The rate more than doubled from 3.5% (Jan to Aug 2017) to 7.7% (Jan to Aug 2018).
- Lateness costs reviews. On-time orders average 4.21 stars, late ones 2.27. In Jan to Aug 2018, orders 1 to 3 days late scored 3.31 and 8+ days late 1.66, with 71% one-star reviews. This is an association, not a proven cause.
- The Northeast and North are under-served. The Northeast is 12.8% late (Southeast 6.1%), with 21.7% freight; the North waits longest (22.5 days). Rio de Janeiro, the second-largest state (R$1.81M), is 12.2% late.
- Freight is 16.6% of revenue, and 22% to 29% in bulky categories (Electronics 29.3%, Office Furniture 25.0%, Furniture Decor 23.7%, Housewares 23.1%).
- Ten categories carry about 62% of revenue, led by Health Beauty (9.3%). Highest 1-star rates: Office Furniture 17.7% and uncategorised products 16.4%.
- Few customers return. Only 3.0% are repeat buyers; in Jan to Aug 2018 just 1.3% of customers were returning.

## 8. Assumptions and glossary

- Revenue is item price only; there is no cost data, so no profit or margin. Currency is assumed to be Brazilian reais (R$).
- Customer location is from the latest order; regional views use the customer's region.
- Repeat Customer % describes each customer's whole history, so it shows the same figure for every year.
- Item View counts can add to slightly more than the total, because an order with items in two categories appears under both.
- Use of measures in Section 5 is inferred from screenshots.

| Term | Meaning |
|---|---|
| Fact / dimension table | A fact table records events (orders, items); a dimension table describes things (customers, products, dates) |
| Measure | A formula recalculated for the filters in play, such as revenue for the selected month and region |
| Item View measure | A measure counting distinct orders through the items table so it responds to a product category |
| Valid delivery | An order with status delivered and a delivery date |
| Pareto analysis | Ranking items by contribution with a running total, to show how few drive most of the result |
