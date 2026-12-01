# Notebook: `market_analysis.ipynb`

The full analysis of the Groceries dataset: from raw purchase rows to basket-level and customer-level metrics, charts, statistical tests and store-management insights. The notebook is committed **already executed**, so the tables and charts are visible on GitHub without running anything.

| File | Purpose |
|---|---|
| [`market_analysis.ipynb`](market_analysis.ipynb) | The analysis (about 80 cells, 7 charts) |
| [`libraries.py`](libraries.py) | Shared imports (pandas, matplotlib, seaborn, SciPy, Counter, combinations ...) and the chart colours `BLUE` / `ORANGE` |

## How to run

1. Install the dependencies from the repository root: `pip install -r requirements.txt`
2. Open the notebook **from this folder** (`notebooks/`): it imports `libraries.py` from the same folder and reads the data from `../data/Groceries_dataset.csv`.
3. Run all cells from top to bottom (**Run All**). It finishes in a few seconds.

The first code cell is `from libraries import *`. If you see `NameError: name 'st' is not defined` (or `sns`, `plt`), the notebook was not opened from `notebooks/` or `libraries.py` was edited.

## Structure

| Section | What it does | Main output |
|---|---|---|
| **Libraries** | Loads all imports from `libraries.py` | none |
| **First look of data** | Reads the CSV, shows `head()` and `describe()` | raw preview |
| **1. Data Overview and Cleaning** | Renames columns, checks types, missing values and duplicates, converts `Date`, normalises product names, builds the `baskets` table, adds date features, compares the results with the figures in the project description | `df`, `baskets` |
| **2. Basket Size** | Distribution of items per basket (mean, median, shares) | Chart 1 |
| **3. Purchase Frequency** | Unique shopping days per customer, four frequency segments, time between visits, frequency vs basket size (Spearman) | `customers`, Chart 2 |
| **4. Product Popularity** | Purchases, share, cumulative share and basket penetration per product; concentration of demand | `item_summary`, Chart 3 |
| **5. Shopping Patterns** | 5.1 weekday traffic and basket size with statistical tests; 5.2 2014 vs 2015 and monthly trend | `weekday_summary`, `year_summary`, Charts 4 and 5 |
| **6. Bonus Tasks** | 6.1 product pairs with support and lift; 6.2 top 10 customers; 6.3 monthly frequency of the top 10 | `pairs`, Charts 6 and 7 |
| **7. Final Summary** | Methodology, key findings, store-management insights, recommendations, limitations | text |

## Key tables built in the notebook

| Variable | One row is | Rows | Key columns |
|---|---|---:|---|
| `df` | one purchased item (original data) | 38,765 | `member`, `date`, `item`, `weekday` |
| `baskets` | one basket (unique `member` + `date`) | 14,963 | `basket_size`, `unique_items`, `year`, `month`, `weekday`, `days_since_prev`, `segment` |
| `customers` | one customer | 3,898 | `shopping_days`, `total_items`, `avg_basket_size`, `segment` |
| `item_summary` | one product | 167 | `purchases`, `share_%`, `cumulative_share_%`, `basket_penetration_%` |
| `pairs` | one pair of products | 6,260 | `baskets_together`, `support_%`, `lift` |

## Charts

The notebook produces 7 charts. They are exported as PNG and explained one by one in [`../charts/README.md`](../charts/README.md).

## Decisions made in the notebook

- **Basket definition:** one unique `member` + `date`, as required by the task.
- **Duplicated rows (759):** kept. There is no quantity column, so they most likely represent several units of a product in one basket. `unique_items` shows the effect (mean 2.54 vs 2.59).
- **Product names:** 4 names (823 rows) normalised with `strip()` + `lower()`; the product count stays 167.
- **`days_since_prev`:** the first visit of each customer is `NaN` by design and is kept.
- **Statistical tests (alpha = 0.05):** chi-square for traffic and product mix, Kruskal-Wallis and Mann-Whitney for skewed basket size, Spearman for frequency vs basket size. Basket size is discrete and right-skewed, so rank-based tests are used.
- **Lift:** pairs with fewer than 30 baskets are excluded from the lift ranking because lift is unstable on small counts.
- **Code style:** simple, inline pandas code (`groupby`, `agg`, `value_counts`, `pd.cut`); no custom functions, lambdas or `iterrows`. The only loop is the pair counter in Section 6.1.

## Things to know

- Three figures in the project description (9,835 baskets, 3.95 average basket, 14 maximum) do not match this file (14,963, 2.59, 11). The notebook prints the comparison in Section 1.
- 2015 has fewer but larger baskets than 2014 (Section 5.2), so pooled basket statistics mix two different periods.
- To re-export the charts, add `plt.savefig("../charts/<name>.png", dpi=200, bbox_inches="tight")` before each `plt.show()`.
