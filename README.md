# BlinkIT Grocery Sales Analysis

**Student:** Smaran Jaianand | **Project:** SapphireIQ | **Tools:** Python, Pandas, NumPy, Matplotlib, Seaborn, Jupyter Notebook

## Overview

This notebook compares sales by product and outlet. It also checks how ratings, item weight and visibility relate to sales.

## Dataset

The original workbook has **8,523 rows and 12 columns**, covering **1,559 item IDs**, **16 product types** and **10 outlets**. Each row is a product record at an outlet, not a transaction or a unit sold. The file includes the outlet's opening year, but no sales date, so it cannot show a monthly sales trend.

## Data cleaning

- Checked for missing values and duplicate rows. There were **1,463 missing weights** and no exact duplicate rows. Missing weights were left blank and excluded only from the weight comparison.
- Combined `LF`, `low fat` and `Low Fat` under **Low Fat**, and `reg` and `Regular` under **Regular**. The row count and total sales stayed the same.
- Used the interquartile range to flag unusual values for review. Kept those values and the zero visibility readings because the source does not explain them. The original file in `data/` is unchanged.

## Metrics

| KPI | Calculation |
| --- | --- |
| Total sales | Sum of the Sales column for the selected records |
| Average sales per record | Total sales divided by the number of selected records |
| Product records | Number of rows matching the filters |
| Average rating | Sum of ratings divided by the number of rated records |
| Group sales | Sum of sales by item type, outlet, size, location tier or other group |

## Charts

![BlinkIT sales dashboard](screenshots/dashboard.png)

[PDF preview](screenshots/dashboard.pdf) · [Python notebook](notebooks/blinkit_sales_analysis.ipynb)

## Findings

1. Total sales were **1,201,681.49** in the dataset's units, or **140.99 per record**. The average rating was **3.97 out of 5**.
2. **Fruits and Vegetables (178,124.08)** and **Snack Foods (175,433.92)** had the highest category sales. **FDU12** had the highest sales among item IDs at **2,371.01** across nine records.
3. **Tier 3** led total sales at **472,133.03**, but the three tiers averaged about **141 per record**. Tier 3 had more records, not higher sales per record.
4. **Supermarket Type1** made up about **65.5%** of total sales. **OUT035** led individual outlets at **133,103.91**, across 930 records.
5. Visibility, weight and rating each had a weak linear link to sales in this data. Their correlations were about **−0.001**, **0.027** and **0.011**, respectively. That does not prove they have no effect.

## Recommendations

1. Start the stock review with Fruits and Vegetables and Snack Foods. Check units sold, waste and stockouts before placing larger orders.
2. Compare similar outlets before shifting stock between tiers. The tier totals include different numbers of records, so compare sales per record alongside total sales.
3. Check why weights are missing and what zero visibility means before using either field for shelf or product decisions.

## Run the notebook

Download or clone the repository. Open a terminal in the project folder and run:

```sh
python -m pip install -r requirements.txt
jupyter notebook
```

Open [the notebook](notebooks/blinkit_sales_analysis.ipynb) and select **Run All**. Keep the original Excel data in the `data/` folder. The analysis and charts run in Python; Excel is only used for the source data.

## Limitations

The source does not specify currency, quantity, cost, stockouts, or sales dates. Sales totals do not measure profit or unit demand. The observed links do not show cause and effect.
