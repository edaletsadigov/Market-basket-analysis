# Charts

All 7 charts produced by [`notebooks/market_analysis.ipynb`](../notebooks/market_analysis.ipynb), exported as PNG (200 dpi, white background). Every chart has a title, labelled axes and a one-sentence takeaway, which is also printed in the notebook right under the chart.

| # | Chart | File | Notebook section |
|---|---|---|---|
| 1 | [Basket-size histogram](#1-basket-size-histogram) | `01_basket_size_histogram.png` | 2. Basket Size |
| 2 | [Customers by frequency segment](#2-customers-by-frequency-segment) | `02_customer_frequency_segments.png` | 3. Purchase Frequency |
| 3 | [Top 20 most purchased products](#3-top-20-most-purchased-products) | `03_top20_products.png` | 4. Product Popularity |
| 4 | [Average basket size by weekday](#4-average-basket-size-by-weekday) | `04_avg_basket_size_by_weekday.png` | 5.1 Weekday |
| 5 | [Baskets per month, 2014 vs 2015](#5-baskets-per-month-2014-vs-2015) | `05_monthly_baskets_by_year.png` | 5.2 Year and month |
| 6 | [Top 10 product pairs](#6-top-10-product-pairs) | `06_top10_product_pairs.png` | 6.1 Products bought together |
| 7 | [Monthly shopping frequency of the top 10 customers](#7-monthly-shopping-frequency-of-the-top-10-customers) | `07_top10_customers_monthly_heatmap.png` | 6.3 Monthly frequency |

Charts 1 to 4 are the four visualisations required by the project description. Charts 5 to 7 come from the extra analysis and the bonus tasks.

---

## 1. Basket-size histogram

![Basket-size histogram](01_basket_size_histogram.png)

- **File:** [`01_basket_size_histogram.png`](01_basket_size_histogram.png)
- **What it shows:** how many baskets (unique member + date) contain 2, 3, 4 ... 11 items.
- **How to read it:** the x-axis is items per basket, the y-axis is the number of baskets. A tall bar on the left and a long thin tail on the right means most baskets are small.
- **Key numbers:** 14,963 baskets; mean **2.59** vs median **2**; **67.4%** of baskets have exactly 2 items; only **5.3%** have 5 or more; the largest basket has 11 items. There are no one-item baskets in the file.
- **So what:** the typical visit is a small top-up purchase, which supports an express checkout for baskets of up to 3 items (85.4% of all baskets).

## 2. Customers by frequency segment

![Customers by frequency segment](02_customer_frequency_segments.png)

- **File:** [`02_customer_frequency_segments.png`](02_customer_frequency_segments.png)
- **What it shows:** the number of customers in each segment, based on their unique shopping days: One visit (1), Occasional (2-5), Regular (6-10), Frequent (11+).
- **How to read it:** each bar is a count of customers; the number above the bar is the exact count.
- **Key numbers:** One visit **349** (9.0%), Occasional **2,819** (72.3%), Regular **725** (18.6%), Frequent **5** (0.1%). Total 3,898 customers. Occasional customers generate 64.4% of baskets, Regular customers 32.9%.
- **So what:** the Frequent segment is almost empty because the file covers only two years and nobody has more than 11 shopping days. Data-driven cut-offs (for example quartiles: 2, 4 and 5 days) would split customers more evenly than the cut-offs from the task description.

## 3. Top 20 most purchased products

![Top 20 most purchased products](03_top20_products.png)

- **File:** [`03_top20_products.png`](03_top20_products.png)
- **What it shows:** the 20 products with the most purchase rows, with the exact count on each bar.
- **How to read it:** products are sorted from the most purchased (top) to the least purchased (bottom).
- **Key numbers:** `whole milk` leads with **2,502** purchases and appears in **15.8%** of all baskets, followed by `other vegetables` (1,898), `rolls/buns` (1,716), `soda` (1,514) and `yogurt` (1,334). The top 20 make **52.6%** of all purchases; 51 products (31% of the range) are enough to reach 80%.
- **Detail:** places 20 and 21 are tied at 566 purchases (`pork` and `domestic eggs`), so the 20th bar depends on sort order. Non-food items `shopping bags` (rank 13) and `newspapers` (rank 17) are also in the top 20.
- **So what:** a few anchor products drive most baskets and need the highest availability.

## 4. Average basket size by weekday

![Average basket size by weekday](04_avg_basket_size_by_weekday.png)

- **File:** [`04_avg_basket_size_by_weekday.png`](04_avg_basket_size_by_weekday.png)
- **What it shows:** the average number of items per basket for each day of the week. The dashed orange line is the overall mean (2.59).
- **How to read it:** if a weekday really had larger baskets, its bar would clearly cross the dashed line.
- **Key numbers:** all seven days fall between **2.57 and 2.61** items. Thursday is the busiest day (2,188 baskets) and Monday the quietest (2,067), a gap of +5.9%, but the chi-square test (p = 0.703) and the Kruskal-Wallis test on basket size (p = 0.720) show no weekday effect. The result is the same inside 2014 and inside 2015.
- **So what:** there is no weekday pattern in this data, so weekday-specific replenishment or promotions are not supported. A flat weekly plan is the safer default.

## 5. Baskets per month, 2014 vs 2015

![Baskets per month, 2014 vs 2015](05_monthly_baskets_by_year.png)

- **File:** [`05_monthly_baskets_by_year.png`](05_monthly_baskets_by_year.png)
- **What it shows:** the number of baskets in each calendar month, one line per year (blue 2014, orange 2015). The y-axis starts at 0.
- **How to read it:** compare the same month on both lines. The orange line below the blue line means fewer baskets in 2015.
- **Key numbers:** 2015 is below 2014 in **12 of 12 months**. 2014 ranges from 608 (March) to 711 (May); 2015 ranges from 539 (December) to 640 (August). In total 7,981 baskets in 2014 vs 6,982 in 2015 (**-12.5%**), while the average basket grew from 2.29 to 2.93 items (**+27.9%**).
- **So what:** fewer but larger baskets in 2015. Either shoppers changed behaviour or the recording changed; the file cannot tell which. Forecasts should use 2015 levels and the cause should be confirmed with the data owner. Seasonality inside one year cannot be separated from this shift.

## 6. Top 10 product pairs

![Top 10 product pairs](06_top10_product_pairs.png)

- **File:** [`06_top10_product_pairs.png`](06_top10_product_pairs.png)
- **What it shows:** the 10 pairs of products that appear together in the most baskets (each product counted once per basket).
- **How to read it:** the bar is the number of baskets that contain both products.
- **Key numbers:** `other vegetables` + `whole milk` is the most common pair (**222** baskets, 1.48% of baskets), then `rolls/buns` + `whole milk` (209), `soda` + `whole milk` (174), `whole milk` + `yogurt` (167) and `other vegetables` + `rolls/buns` (158). All ten pairs consist of very popular products and **all ten have lift below 1** (0.76 to 0.94).
- **So what:** pair counts mirror product popularity, not a real tendency to be bought together. Only 16 of 204 pairs with at least 30 baskets have lift above 1 (the strongest: `curd` + `sausage`, lift 1.45, 44 baskets). Those are hypotheses for a small in-store test, not findings.

## 7. Monthly shopping frequency of the top 10 customers

![Monthly shopping frequency of the top 10 customers](07_top10_customers_monthly_heatmap.png)

- **File:** [`07_top10_customers_monthly_heatmap.png`](07_top10_customers_monthly_heatmap.png)
- **What it shows:** a heatmap of the 10 customers with the most baskets (5 customers with 11 baskets, 5 with 10). Rows are customers (member numbers), columns are the 24 months from 2014-01 to 2015-12, and the colour is the number of baskets in that month.
- **How to read it:** a darker cell means more baskets in that month; a near-white cell means no visit.
- **Key numbers:** these customers visited in only **35.4%** of customer-months and never more than **3 times in one month** (customer 1379 in July 2015).
- **So what:** even the most active customers return roughly every two months, so `Member_number` cannot be used as a stand-in for weekly household shopping.

---

**Reproduce the charts:** run `notebooks/market_analysis.ipynb` (see the [main README](../README.md#quick-start)). Add `plt.savefig("../charts/<name>.png", dpi=200, bbox_inches="tight")` before each `plt.show()` to re-export the images.

