# Holiday Shopping Analysis

Did a UK online gift retailer receive more orders as Christmas approached, and did customers spend more per order? I compared the final four weeks before Christmas 2010 (November 27–December 24) with the preceding four weeks (October 30–November 26). The retailer received fewer orders closer to Christmas, and a typical order was worth less.

## Data and methods

The Online Retail II dataset contains 1,067,371 invoice lines from December 2009 to December 2011. Only 2010 covers the full eight-week comparison. [Kaggle dataset](https://www.kaggle.com/datasets/mashlyn/online-retail-ii-uci) · [Original UCI dataset](https://doi.org/10.24432/C5CG6D)

- I checked the dates, missing values and repeated rows, then removed the overlap between the two annual exports. I kept invoices with missing customer IDs because the invoice number still identifies an order.
- I grouped paid product lines by invoice and summed quantity × unit price to calculate order value in pounds. The totals exclude cancellations, shipping and fees and measure merchandise purchases before later returns.
- I grouped orders by week, four-week period and order-value range. I also repeated the comparison after removing identical product lines. The average and median order values were lower before Christmas under both approaches.

## Engineered features

| Feature | What it measures |
| --- | --- |
| `line_value` | Value of one product line on an invoice: quantity × unit price. Three mugs at £2 each contribute £6. |
| `order_value` | Basket value in pounds: the sum of all retained product lines on one invoice. Each invoice counts as one order. |
| `week` | Week of the 2010 analysis, numbered 1 to 8 starting on October 30. |
| `period` | Four-week group used for comparison: *Earlier* (weeks 1–4) or *Pre-Christmas* (weeks 5–8). |
| `value_band` | Spending range for the whole order: under £100, £100 to under £250, £250 to under £500, or £500 and above. |

For the charts, `week_start` gives the first date of each analysis week. The cross-year comparison uses `year` and `week_label` to match the same seven calendar dates across years.

## Visualizations

1. **Weekly order counts.** Each bar counts invoices for one week. The colors distinguish the two four-week periods and show when ordering was busiest.
2. **Weekly average and median order values.** Two lines track spending per invoice. In the final week, the average rose while the median continued to fall.
3. **Share of orders by value band.** Side-by-side bars compare the percentage of orders in each spending range. Percentages are calculated within each period so the two groups can be compared despite their different order counts.
4. **Holiday orders across years.** Grouped bars compare order counts for November 17–23, December 1–7, and December 15–21. Only December 1–7 is covered in all three years.

## Run the notebook

Open the project notebook in Google Colab or Jupyter and run the cells from top to bottom. It uses pandas, NumPy and Plotly. KaggleHub downloads version 3 of the CSV if it is missing from the local cache.

## Findings

The retailer received **2,484 orders** in the earlier period and **1,868** in the final four weeks. Fewer orders accounted for most of the fall in merchandise sales. The median order value also fell, from **£300.30 to £263.76**, as orders under £100 became more common.

The shorter December comparison showed a similar slowdown in 2009. The 2011 records end on December 9, so they only allow a comparison earlier in the season.

**The busiest of the eight weeks ended on Black Friday.** The retailer received 686 orders during November 20–26, nearly four times the 181 recorded during December 18–24. Yet the average order was worth more in that final week. The transactions show when the shopping rush occurred, but the role of discounts remains unclear.
