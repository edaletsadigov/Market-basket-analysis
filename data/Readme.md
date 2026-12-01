# Dataset: Groceries Dataset

`Groceries_dataset.csv` is the only data file used in this project. It contains item-level grocery purchases made by loyalty-card members. Each row is **one purchased item**; there is no basket ID, price or quantity.

- **Source:** Kaggle, [Groceries Dataset](https://www.kaggle.com/datasets/heeraldedhia/groceries-dataset) (author: heeraldedhia). Check the Kaggle page for the licence and terms of use. The file is included here unchanged, only so the analysis can be reproduced.
- **File:** `Groceries_dataset.csv` (CSV, comma-separated, header row)
- **Used by:** [`notebooks/market_analysis.ipynb`](../notebooks/market_analysis.ipynb)

## Data dictionary

| Column | Type | Description | Example |
|---|---|---|---|
| `Member_number` | integer | Customer (loyalty member) identifier, range 1000 to 5000 | `1808` |
| `Date` | text, `dd-mm-yyyy` | Transaction date. Converted to `datetime` in the notebook | `21-07-2015` |
| `itemDescription` | text | Purchased product name (lower-case, one product per row) | `tropical fruit` |

## Size and coverage

| Metric | Value |
|---|---:|
| Rows (purchased items) | 38,765 |
| Columns | 3 |
| Unique customers | 3,898 |
| Unique products | 167 |
| Distinct shopping dates | 728 |
| First date | 2014-01-01 |
| Last date | 2015-12-30 |
| Baskets (unique `Member_number` + `Date`) | 14,963 |
| Average items per basket | 2.59 (median 2, maximum 11) |

## Data quality checks

| Check | Result | Decision |
|---|---|---|
| Missing values | None in any column | No action |
| Date format | All dates parse with `%d-%m-%Y` | Converted to `datetime` |
| Product names | 4 names (823 rows) differed only in capitals or trailing space, for example `UHT-milk`, `cream cheese ` | Normalised with `strip()` + `lower()`; the product count stays 167 |
| Fully duplicated rows | 759 (1.96% of rows) | Kept: there is no quantity column, so they most likely represent several units of one product in the same basket |
| Smallest basket | 2 rows | The file contains no one-item baskets, so it may have been filtered before publication |

## Things to know before using the data

- **A basket is not in the file.** It is defined in this project as one unique `Member_number` + `Date`, as the task requires. Two trips on the same day by the same member are merged, and purchases made without a member number are absent.
- **Three figures in the project description do not match this file.** The description lists 9,835 baskets, an average basket of 3.95 items and a maximum of 14. This file has 14,963 baskets, an average of 2.59 and a maximum of 11. Rows, customers and products match exactly.
- **2014 and 2015 behave differently.** 2015 has 12.5% fewer baskets but a 27.9% larger average basket than 2014. The file does not explain why, so pooled statistics should be read with care (see the notebook, Section 5.2).
- **No price, quantity, store or time-of-day columns.** Revenue, margin and peak-hour analysis are not possible with this file.
- **Customers are not weekly shoppers in this data.** The median member has 4 shopping days in 24 months, so `Member_number` looks like a partial view of real shopping behaviour.

