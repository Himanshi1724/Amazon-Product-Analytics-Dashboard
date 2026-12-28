# Amazon Product Analytics Dashboard \| Power BI

## Project Overview

This project is an interactive **Amazon Product Analytics Dashboard**
built using Microsoft Power BI. It explores product categories, customer
ratings, rating counts, pricing and discount patterns.

The purpose is to help users examine how products are positioned by
price and discount, how ratings differ across categories, and which
products attract more ratings.

> **Project scope:** This is a product-level analytics dashboard. It is
> not an order-level sales or revenue analysis because the report
> visuals inspected use product, price, discount and rating fields.

## Dashboard Pages

The Power BI report contains three pages.

### 1. Overview

The Overview page provides a high-level view of product ratings and
discounts.

Visuals identified in the report include: - Category-wise rating bar
chart - Category-wise rating column chart - Discount percentage versus
rating scatter chart, grouped by category - Product image slicer - KPI
cards displaying product-related metrics, including product ID, rating,
rating count, discounted price and discount percentage

### 2. Pricing and Discount

This page focuses on product pricing and discount distribution.

Visuals identified include: - Product-wise discounted price bar chart -
Category-wise comparison of actual price and discounted price - Discount
bucket donut chart - Product image slicer - KPI cards for product and
pricing/rating metrics

### 3. Product Performance

This page focuses on product ratings and rating volume.

Visuals identified include: - Product-wise rating bar chart -
Product-wise rating count bar chart - Product details table - Product
image slicer - KPI cards for product and pricing/rating metrics

## Dataset and Fields Used

The report visuals reference a table named `amazon`. The following
fields are used in the report:

  Field                   Analytical use
  ----------------------- ---------------------------------------------
  `product_id`            Product identification / product count card
  `product_name`          Product-level analysis
  `category.1`            Product category analysis
  `actual_price`          Listed/original price analysis
  `discounted_price`      Discounted price analysis
  `Discount%`             Discount analysis
  `discount_percentage`   Discount KPI
  `rating`                Product rating analysis
  `rating_count`          Rating volume / customer engagement
  `img_link`              Product image slicer
  `discount bucket`       Discount range grouping

The report also uses a product image resource (Amazon logo) for its
branding.

**Note:** The field names above are reproduced from the report
definition. Some names, such as `category.1`, may be the result of
duplicate-column naming during data preparation. Confirm the final
column names and data types in Power Query before documenting the source
dataset in more detail.

## Business Questions

The dashboard supports exploration of questions such as:

1.  How do product ratings vary across categories?
2.  Which products have higher rating counts?
3.  How do actual prices compare with discounted prices across
    categories?
4.  How are products distributed across discount buckets?
5.  Is there an observable relationship between discount percentage and
    product rating?
6.  Which products stand out by rating, rating volume or discounted
    price?

These are exploratory questions. The dashboard alone does not establish
that discounts cause higher ratings or that rating counts represent
units sold.

## Tools and Skills

-   **Microsoft Power BI Desktop** --- report development and data
    visualization
-   **Power Query** --- data preparation and transformation (confirm the
    exact transformations in the PBIX before listing them as completed)
-   **DAX** --- KPI calculations and measures (review the model to
    confirm the exact formulas)
-   **Data visualization** --- bar charts, column charts, scatter chart,
    donut chart, cards and table
-   **Business analysis** --- product ratings, pricing and discount
    analysis

## Key Dashboard Components

-   Three report pages with page navigation
-   Product image slicer
-   KPI cards
-   Category and product comparisons
-   Pricing and discount analysis
-   Product-level details table

## How to Open

1.  Download or clone this project repository.
2.  Open `amazon dashboard.pbix` using Microsoft Power BI Desktop.
3.  Allow the report to load.
4.  Use the page navigator to move between Overview, Pricing and
    Discount, and Product Performance.
5.  Use the product image slicer and other available interactions to
    explore the visuals.

## Important Limitations

-   The inspected report structure contains three pages; it is not a
    single-page dashboard.
-   The visuals inspected are based on product-level attributes. No
    order date, order ID, units sold, customer ID or transaction-level
    sales fields were identified in the report visuals.
-   Therefore, do not describe the report as measuring total sales,
    revenue, profit, conversion rate or sales growth unless those
    metrics are supported by additional fields and verified measures in
    the model.
-   Rating count is a count of ratings/reviews, not a confirmed sales
    quantity.
-   The exact source URL, row count, cleaning steps, relationship design
    and DAX formulas have not been verified from the report structure
    inspected.

## Future Improvements

-   Add a clear data-source description and dataset reference.
-   Document verified data-cleaning steps and data types.
-   Review KPI definitions and aggregation methods.
-   Add a concise explanation of key findings after validating the
    underlying data.
-   Improve accessibility with clear chart titles, units, labels and
    meaningful alt text.
-   If transaction data becomes available, create a separate
    sales-performance analysis rather than treating product ratings as
    sales.

## Project Files

  File                      Description
  ------------------------- -----------------------
  `amazon dashboard.pbix`   Power BI report file
  `README.md`               Project documentation

------------------------------------------------------------------------

**Project:** Amazon Product Analytics Dashboard\
**Platform:** Microsoft Power BI\
**Analysis focus:** Product ratings, pricing and discounts
