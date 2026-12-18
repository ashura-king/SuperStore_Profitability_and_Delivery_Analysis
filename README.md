 Superstore Profitability and Delivery Analysis

Analysis of 8,399 retail order records (simulated Superstore dataset) using **Python only** — pandas for cleaning and analysis, Matplotlib for visualization, and SciPy for statistical testing.

## Business Questions

1. Which product categories and sub-categories actually make money, and which lose it?
2. How do discounts affect profit margin?
3. Are orders shipped faster for higher-priority customers?
4. Which shipping modes are cost-effective, and which erode margin?
5. How do sales and profit change year over year?

## Tools

- **Python**
- **pandas** — cleaning, feature engineering, groupby analysis
- **NumPy**
- **Matplotlib** — all charts (bar, box plot, line)
- **SciPy** — Kruskal-Wallis and Mann-Whitney U tests
- **Jupyter Notebook**

## Dataset

- **File:** `superstoreSales.csv`
- **Rows:** 8,399 order records · **Columns:** 21
- Fictional/simulated retail order data covering sales, profit, discount, shipping cost, order priority, ship mode, customer location, product hierarchy, and dates.

## Data Cleaning & Validation

- Parsed `Order Date` and `Ship Date` to datetime and stripped column whitespace.
- Checked duplicates (none found) and filled 63 missing `Product Base Margin` values with the median.
- Validated that there were no ship dates before order dates, no non-positive sales or quantities, and no discounts outside 0–1.

## Feature Engineering

- `Delivery Days` = Ship Date − Order Date
- `Margin %` = Profit ÷ Sales × 100
- `Ship Cost % Sales` = Shipping Cost ÷ Sales × 100
- `Loss Order` = flag for Profit < 0
- `Year` from Order Date
- `Target Days` by priority: Critical 2, High 3, Medium 5, Low 7, Not Specified 5
- `On time` and `Within 2 Days` delivery flags
- `Delay Outlier` = delivery days above the 99th percentile (17 rows flagged, max 92 days)
- Exported a cleaned dataset: `superstoreSale_clean.csv`

## Analysis & Key Findings

### 1. Profitability by Category

| Category | Sales | Profit | Loss Rate | Margin % |
|---|---:|---:|---:|---:|
| Technology | $5,984,248 | $886,314 | 40% | 14.8% |
| Office Supplies | $3,752,762 | $518,021 | 50% | 13.8% |
| Furniture | $5,178,591 | $117,433 | 50% | 2.3% |

- **Technology** is the most profitable category; **Furniture** is the weakest with a 2.3% margin.
- **51% of order lines lose money.**
- Worst sub-category: **Tables** (−$99,062), followed by Bookcases (−$33,582).
- Best sub-category: **Telephones and Communication** ($316,952).
- Worst individual product: Okidata Pacemark 4410N Wide Format Dot Matrix Printer (−$43,949); best: Global Troy Executive Leather Low-Back Tilter ($79,285).

### 2. Discount Impact

| Discount Band | Lines | Sales | Profit | Margin % |
|---|---:|---:|---:|---:|
| 0% | 756 | $1,493,748 | $188,189 | 12.6% |
| 1–5% | 3,906 | $6,932,777 | $828,184 | 11.9% |
| 6–10% | 3,732 | $6,486,808 | $505,880 | 7.8% |
| 11–25% | 5 | $2,268 | −$484 | −21.3% |

Margin nearly halves once discounts reach 6–10%, and turns negative at 11–25%.

### 3. Delivery Performance by Order Priority

| Priority | Avg Days | Median Days | On-Time % | Within 2 Days % |
|---|---:|---:|---:|---:|
| Critical | 1.5 | 2.0 | 93.3% | 93.3% |
| High | 1.4 | 1.0 | 100.0% | 94.5% |
| Medium | 1.5 | 1.0 | 99.7% | 93.9% |
| Low | 4.2 | 4.0 | 94.3% | 34.1% |
| Not Specified | 1.5 | 1.0 | 99.8% | 94.3% |

- **Low priority** orders average 4.2 days vs 1.5 days for all other priorities.
- **Critical is not statistically faster than Medium** (Mann-Whitney p = 0.23); overall differences across priorities are significant (Kruskal-Wallis p ≈ 1e−300), driven by Low priority.

### 4. Shipping Mode Cost & Margin

| Ship Mode | Orders | Avg Days | Avg Ship Cost | Profit | Margin % |
|---|---:|---:|---:|---:|---:|
| Delivery Truck | 1,146 | 2.04 | $45.35 | $269,645 | 4.3% |
| Express Air | 983 | 2.00 | $7.99 | $147,430 | 12.5% |
| Regular Air | 6,270 | 2.04 | $7.66 | $1,104,693 | 14.7% |

**Delivery Truck** costs ~$45/order vs ~$8 for Regular Air, yet delivers in the same time — and at a much lower margin.

## Visualizations (Matplotlib)

1. Profit by category · Bottom 5 / Top 5 products by profit · Margin % by discount band
2. Delivery days by priority (box plot) · % shipped within 2 days · Avg shipping cost by ship mode
3. Sales and profit by year (line chart)

## Recommendations

- Focus stock and marketing on **Technology**; review pricing on **Furniture**.
- Re-price or drop the bottom-loss products (Tables, Bookcases, dot-matrix printers) — they erase profit from top sellers.
- **Cap discounts**: margin falls sharply after 5% and turns negative above 10%.
- Set realistic delivery targets per priority — Critical, High, and Medium already ship equally fast; Low is the real outlier.
- Move eligible orders off **Delivery Truck** to cut shipping costs and lift margin.

## Limitations

- The dataset is simulated/fictional, so findings describe the dataset rather than a real business.
- On-time delivery targets are assumptions set per priority, not contractual SLAs.

## How to Run

```bash
pip install pandas numpy matplotlib scipy jupyter
jupyter notebook Superstore_Profitability_and_Delivery_Analysis.ipynb
Place superstoreSales.csv in the same folder as the notebook before running.

