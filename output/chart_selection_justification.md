

## Introduction

The Retail Performance Dashboard was designed by selecting visualization types that best answer specific business questions. Each chart was chosen based on data visualization best practices to ensure clarity, accurate interpretation, and effective decision-making. The dashboard follows principles of simplicity, consistency, and executive-level reporting.

---

# 1. Sales Trend View

## Business Question
How are sales changing over time?

## Why This Chart Type?

A **Line Chart** is the most suitable visualization for time-series analysis because it clearly displays trends, seasonality, peaks, and declines across different months.

## Fields Used

- **Columns:** Order Date (Month)
- **Rows:** Sales
- **Color:** Sales and Profit
- **Filter:** Order Date, Region, Category

## Design Principles Applied

- Chronological ordering
- Simple comparison over time
- Minimal visual clutter
- Easy trend identification

## Mistakes Avoided

- Avoided bar charts, which make long-term trends harder to identify.
- Avoided unnecessary markers that could clutter the visualization.

---

# 2. Regional Performance

## Business Question

Which region contributes the highest sales?

## Why This Chart Type?

A **Horizontal Bar Chart** allows quick comparison between regions because humans naturally compare bar lengths more accurately than other visual encodings.

## Fields Used

- **Rows:** Region
- **Columns:** Sales
- **Color:** Sales
- **Label:** Sales Value
- **Filter:** Category, Customer Segment

## Design Principles Applied

- Descending sorting
- Consistent axis scale
- Clear labels
- Easy ranking

## Mistakes Avoided

- Avoided pie charts because comparing multiple regions is difficult.
- Avoided 3D effects that distort comparisons.

---

# 3. Category Profitability

## Business Question

Which product categories generate the highest profit?

## Why This Chart Type?

A **Bar Chart** effectively compares profit across categories and sub-categories while making it easy to identify the most and least profitable products.

## Fields Used

- **Rows:** Profit
- **Columns:** Sub-Category
- **Color:** Profit (Green for positive, Red for negative)
- **Filter:** Category, Region

## Design Principles Applied

- Color encoding for profitability
- Descending order
- Direct comparison
- Clear category labels

## Mistakes Avoided

- Avoided stacked charts that reduce readability.
- Avoided excessive color variation.

---

# 4. Customer Segment View

## Business Question

Which customer segment contributes the most revenue and profit?

## Why This Chart Type?

A **Clustered Bar Chart** enables side-by-side comparison of Sales and Profit for each customer segment.

## Fields Used

- **Columns:** Customer Segment
- **Rows:** Sales and Profit
- **Color:** Measure Names
- **Label:** Values
- **Filter:** Region

## Design Principles Applied

- Direct comparison
- Consistent colors
- Simple layout

## Mistakes Avoided

- Avoided pie charts because comparing two measures across multiple segments would be difficult.
- Avoided dual-axis charts that could confuse users.

---

# 5. Shipping Performance

## Business Question

How does shipping mode affect delivery performance?

## Why This Chart Type?

A **Bar Chart** provides a straightforward comparison of delivery performance across shipping modes.

## Fields Used

- **Rows:** Ship Mode
- **Columns:** Delivery Days
- **Color:** Shipping Delay Bucket
- **Filter:** Region

## Design Principles Applied

- Easy comparison
- Logical ordering
- Consistent formatting

## Mistakes Avoided

- Avoided line charts because shipping modes are categorical rather than time-based.
- Avoided unnecessary decorative elements.

---

# 6. Discount vs Profit

## Business Question

How do discounts affect profitability?

## Why This Chart Type?

A **Scatter Plot** is the best visualization for showing the relationship between two continuous variables (Discount and Profit).

## Fields Used

- **Columns:** Discount
- **Rows:** Profit
- **Detail:** Order ID
- **Color:** Category
- **Filter:** Region

## Design Principles Applied

- Relationship analysis
- Distribution visibility
- Outlier detection

## Mistakes Avoided

- Avoided bar charts because they cannot effectively show correlation.
- Avoided aggregation that hides individual order behaviour.

---

# 7. Return Analysis

## Business Question

Which product categories experience higher return rates?

## Why This Chart Type?

A **Horizontal Bar Chart** clearly compares return rates across categories and allows quick identification of problem areas.

## Fields Used

- **Rows:** Category
- **Columns:** Return Rate
- **Color:** Return Rate
- **Filter:** Region

## Design Principles Applied

- Simple comparison
- Percentage formatting
- Descending sorting

## Mistakes Avoided

- Avoided pie charts because percentages are easier to compare using bars.
- Avoided inconsistent scales.

---

# 8. KPI Cards

## Business Question

What are the most important business metrics?

## Why This Chart Type?

KPI Cards provide executives with an immediate overview of overall business performance without requiring detailed analysis.

The dashboard includes:

- Total Sales
- Total Profit
- Profit Margin
- Average Order Value
- Return Rate

## Fields Used

- Sales
- Profit
- Profit Margin
- Average Order Value
- Return Rate

## Design Principles Applied

- High visual hierarchy
- Large readable numbers
- Currency and percentage formatting
- Consistent alignment

## Mistakes Avoided

- Avoided gauges and speedometers because they consume space without adding analytical value.
- Avoided unnecessary icons and decorative graphics.

---

# Overall Dashboard Design Principles

The dashboard follows several visualization best practices:

- Appropriate chart selection for each business question
- Consistent color palette throughout the dashboard
- Minimal clutter with sufficient white space
- Clear titles and labels
- Interactive filters for Region, Category, Customer Segment, Ship Mode, and Order Date
- Executive-friendly KPI summary at the top
- Logical layout that guides users from summary metrics to detailed analysis

---

# Conclusion

Each visualization in the Retail Performance Dashboard was selected to answer a specific business question while following industry-standard Tableau visualization principles. The combination of KPI cards, line charts, bar charts, and scatter plots enables business leaders to monitor performance, identify trends, evaluate risks, and make informed decisions efficiently.