# Market Basket Analysis: Purchase Frequency and Basket Size

Analysis of grocery-shopping behaviour in Python. Item-level purchase records are turned into basket-level and customer-level metrics, and the results are used to recommend changes to **store layout** and **inventory planning**.

- **Dataset:** [Groceries Dataset](https://www.kaggle.com/datasets/heeraldedhia/groceries-dataset) (38,765 purchased items, 3,898 customers, 167 products, 2014-2015). See [`data/README.md`](data/README.md).
- **Stack:** pandas, matplotlib, seaborn, SciPy
- **Level:** intermediate

## Key results

| Question | Answer |
|---|---|
| How big is a typical basket? | **2.59** items on average, median **2**; 67.4% of baskets have exactly 2 items |
| How often do customers shop? | Median **4** shopping days in 24 months, median gap of 95 days; 72.3% are *Occasional* |
| What sells most? | `whole milk` (2,502 purchases, in **15.8%** of baskets); the top 20 products make 52.6% of purchases |
| Does the weekday matter? | **No.** Thursday is busiest (+5.9% vs Monday) but the difference is within chance (p = 0.70) |
| Did anything change over time? | 2015 has **12.5% fewer baskets** but **27.9% larger** baskets than 2014, in all 12 months |
| What is bought together? | Frequent pairs reflect popularity only: all top-10 pairs have lift below 1 |

## Main charts

Click a chart to open the full-size PNG. The full gallery with explanations of every chart is in [`charts/README.md`](charts/README.md).

| | |
|---|---|
| **[1. Basket-size histogram](charts/01_basket_size_histogram.png)**<br>[![Basket-size histogram](charts/01_basket_size_histogram.png)](charts/01_basket_size_histogram.png) | **[2. Customers by frequency segment](charts/02_customer_frequency_segments.png)**<br>[![Customers by frequency segment](charts/02_customer_frequency_segments.png)](charts/02_customer_frequency_segments.png) |
| **[3. Top 20 most purchased products](charts/03_top20_products.png)**<br>[![Top 20 products](charts/03_top20_products.png)](charts/03_top20_products.png) | **[4. Average basket size by weekday](charts/04_avg_basket_size_by_weekday.png)**<br>[![Average basket size by weekday](charts/04_avg_basket_size_by_weekday.png)](charts/04_avg_basket_size_by_weekday.png) |

Additional charts:

- [5. Baskets per month, 2014 vs 2015](charts/05_monthly_baskets_by_year.png)
- [6. Top 10 product pairs](charts/06_top10_product_pairs.png)
- [7. Monthly shopping frequency of the top 10 customers](charts/07_top10_customers_monthly_heatmap.png)

## Repository structure

```
market-basket-analysis/
├── README.md                  <- this file
├── note.md                    <- methodology, insights and recommendations
├── requirements.txt           <- Python dependencies
├── .gitignore
├── data/
│   ├── Groceries_dataset.csv  <- raw data (38,765 rows)
│   └── README.md              <- dataset description and data-quality notes
├── notebooks/
│   ├── market_analysis.ipynb  <- full analysis (executed, with outputs)
│   └── libraries.py           <- shared imports and chart colours
├── charts/
│   ├── README.md              <- explanation of every chart
│   └── 01_... to 07_...png    <- the 7 exported charts
└── docs/
    └── requirements.md        <- original project description
```

## Quick start

```bash
git clone https://github.com/edaletsadigov/market-basket-analysis.git
cd market-basket-analysis

python -m venv .venv
# Windows: .venv\Scripts\activate      macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt

jupyter notebook notebooks/market_analysis.ipynb
```

Run the notebook from the `notebooks/` folder: it imports `libraries.py` from the same folder and reads the data from `../data/`. Tested with Python 3.12, pandas 3.0, matplotlib 3.11, seaborn 0.13 and SciPy 1.18.

## Libraries

All imports live in [`notebooks/libraries.py`](notebooks/libraries.py) and are loaded in the notebook with `from libraries import *`.

| Library | Import | Role in this project |
|---|---|---|
| **pandas** | `import pandas as pd` | Core library: loading the CSV, date handling, `groupby` aggregations, baskets, segments, pivot tables |
| **matplotlib** | `import matplotlib.pyplot as plt` | Figure creation, titles, axis labels, `plt.show()` for all 7 charts |
| **seaborn** | `import seaborn as sns` | Statistical charts (`histplot`, `barplot`, `lineplot`, `heatmap`) and the shared `whitegrid` theme |
| **SciPy** | `from scipy import stats as st` | Statistical tests: `chisquare`, `chi2_contingency`, `kruskal`, `mannwhitneyu`, `spearmanr` |
| **collections** | `from collections import Counter` | Counting how often each pair of products appears in the same basket |
| **itertools** | `from itertools import combinations` | Generating all product pairs inside a basket |
| **NumPy** | `import numpy as np` | Imported for convenience; **not used by the current notebook cells** (pandas handles all calculations) |
| **Plotly Express** | `import plotly.express as px` | Imported for convenience; **not used by the current notebook cells** (all charts are static matplotlib/seaborn PNGs). Available for interactive versions of the charts |

`libraries.py` also defines two chart colours: `BLUE = "#2E86AB"` and `ORANGE = "#F26419"`.

## Methodology in short

1. **Load and prepare:** convert `Date` to `datetime` (`%d-%m-%Y`), check missing values and duplicates, normalise product names. The raw `df` is kept; baskets live in a separate `baskets` table.
2. **Baskets:** one basket = a unique `Member_number` + `Date`; `basket_size` counts rows, `unique_items` counts distinct products.
3. **Frequency:** unique shopping days per customer, split into One visit (1), Occasional (2-5), Regular (6-10), Frequent (11+).
4. **Popularity:** purchase counts, share of purchases, and *basket penetration* (share of baskets that contain the product).
5. **Patterns:** weekday and year/month comparisons, tested with chi-square, Kruskal-Wallis and Mann-Whitney (alpha = 0.05).
6. **Bonus:** product pairs with support and lift, top 10 customers, monthly frequency heatmap.

Full details, insights and recommendations: [`note.md`](note.md).

## Store-management insights

1. **Protect the anchor products.** `whole milk`, `other vegetables`, `rolls/buns`, `soda` and `yogurt` appear in most small baskets and need the highest availability.
2. **Serve small baskets fast.** 85.4% of baskets have 3 items or fewer, which supports an express or self-checkout lane.
3. **Plan flat across the week.** No weekday effect was found in traffic, basket size or product mix.
4. **Review the long tail.** 89 of 167 products sold fewer than 100 times in two years and make only 8.8% of purchases.
5. **Cross-merchandise by lift, not by counts.** Test the highest-lift pairs in a small experiment before changing the layout.

## Limitations

- The file has no price, quantity, store or time-of-day columns, so revenue, margin and peak hours cannot be measured.
- Three figures in the project description (9,835 baskets, 3.95 average basket, 14 maximum) do not match this file (14,963 baskets, 2.59, 11). See [`data/README.md`](data/README.md).
- The 2014 to 2015 shift has an unknown cause (behaviour or recording), which affects every pooled metric.
- All relationships are associations. Layout effects must be confirmed with a controlled in-store test.

## Author

**Ədalət Sadıqov**, data analyst. GitHub and LinkedIn: [edaletsadigov](https://github.com/edaletsadigov)
