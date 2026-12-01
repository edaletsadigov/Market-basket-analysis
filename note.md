# Analysis Notes: Purchase Frequency and Basket Size

Companion to [`notebooks/market_analysis.ipynb`](notebooks/market_analysis.ipynb). Charts are explained in [`charts/README.md`](charts/README.md).

## Methodology

- **Data:** `Groceries_dataset.csv`, 38,765 purchased items, 3,898 customers, 167 products, 2014-01-01 to 2015-12-30. No missing values.
- **Cleaning:** `Date` converted with `%d-%m-%Y`; 4 product names (823 rows) normalised with `strip()` + `lower()` (no product split or merged); 759 duplicated rows kept because there is no quantity column and they most likely represent several units in one basket.
- **Basket:** a unique `Member_number` + `Date`, which gives 14,963 baskets. `basket_size` counts rows; `unique_items` counts distinct products (mean 2.54 vs 2.59, so the duplicates do not change the picture).
- **Segments:** unique shopping days per customer: One visit (1), Occasional (2-5), Regular (6-10), Frequent (11+).
- **Tests (alpha = 0.05):** chi-square for traffic and product mix by weekday, Kruskal-Wallis and Mann-Whitney for skewed basket size, Spearman for frequency vs basket size. Group statistics are reported next to every p-value.
- **Lift:** share of baskets with both products divided by (share with A x share with B).

## Key findings

1. 14,963 baskets; mean **2.59** items, median **2**; **67.4%** have exactly 2 items, 5.3% have 5 or more.
2. Median customer: **4** shopping days in 24 months, **95** days between visits. Occasional 72.3%, Regular 18.6%, One visit 9.0%, Frequent 0.1% (5 customers).
3. `whole milk` is in **15.8%** of baskets. The top 20 products make 52.6% of purchases; 51 products make 80%; 89 of 167 products make only 8.8%.
4. No weekday effect: baskets per weekday p = 0.703, basket size p = 0.720, product mix p = 0.295.
5. 2015 vs 2014: baskets **-12.5%**, average basket size **+27.9%** (2.29 to 2.93), lower basket count in all 12 months.
6. All top-10 pairs by count have lift below 1; only 16 of 204 pairs with 30+ baskets exceed 1.
7. The 10 most frequent customers visited in only 35.4% of months.

## Store-management insights

**1. A handful of anchor products drive traffic**
- *Fact:* `whole milk` (15.8% of baskets), `other vegetables` (12.2%), `rolls/buns` (11.0%), `soda` (9.7%), `yogurt` (8.6%).
- *Action:* keep these five at the highest availability level and test placing them in different parts of the store, measuring items per basket in test vs control stores.
- *Confidence:* Medium. The layout effect is untested.

**2. Two-item baskets call for a fast checkout**
- *Fact:* 67.4% of baskets have 2 items; 85.4% have 3 or fewer.
- *Action:* express or self-checkout lane for up to 3 items; small impulse items near it (`shopping bags` are in 4.8% of baskets, `newspapers` in 3.9%).
- *Confidence:* High for the facts, Medium for the benefit (waiting times are not in the data).

**3. Plan staffing and replenishment flat across the week**
- *Fact:* weekday shares range only from 13.8% to 14.6%.
- *Action:* do not build weekday-specific replenishment or promotions from this data.
- *Confidence:* Medium. Time-of-day or store-level data could still show peaks.

**4. The long tail is a range-review candidate**
- *Fact:* 89 products (53% of the range) sold under 100 times in two years; the 10 slowest sold 1 to 8 times.
- *Action:* review them for range reduction, lower stock or order-on-demand, starting with those under 10 purchases.
- *Confidence:* Low to Medium. Margin and shelf cost are missing.

**5. Cross-merchandising should follow lift, not counts**
- *Fact:* top-10 pairs have lift 0.76 to 0.94; `curd` + `sausage` (1.45, 44 baskets) and `brown bread` + `canned beer` (1.36, 36 baskets) are strongest.
- *Action:* test the two highest-lift pairs with a small display experiment and compare basket attachment rate.
- *Confidence:* Low to Medium. Pairs were screened without multiple-comparison correction.

## Recommendations

- **Layout:** protect availability of the five anchor products; add an express checkout; test (do not assume) cross-merchandising for high-lift pairs.
- **Inventory:** forecast from 2015 levels, not the two-year average; review the 89 slow products; use a flat weekly replenishment plan.
- **Data:** ask the data owner why baskets fell and basket size rose in 2015; request price, quantity and time-of-day in future extracts.

## Limitations

- No price, quantity, store or time-of-day columns.
- A basket is member + date: same-day trips merge and purchases without a member number are absent.
- Three figures in the project description do not match this file, and the file has no one-item baskets, so it may have been filtered.
- The 2014 to 2015 shift has an unknown cause.
- Only 24 months and about 4 visits per member limit conclusions about loyalty and seasonality.
- All relationships are associations, not causes.
