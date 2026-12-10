# Holiday Shopping Analysis

When did the Christmas shopping rush peak at a UK online gift retailer, and how much did customers spend per order? I used pandas and NumPy to turn individual invoice lines into orders, then used Plotly to compare weekly order counts and basket values.

The Online Retail II dataset contains 1,067,371 invoice lines from December 2009 to December 2011. Only 2010 covers all eight weeks leading up to Christmas. [Dataset on Kaggle](https://www.kaggle.com/datasets/mashlyn/online-retail-ii-uci) · [Original UCI dataset](https://doi.org/10.24432/C5CG6D)

## Main finding

**The retailer’s busiest week ended on Black Friday.** From November 20–26, 2010, it received 686 orders, about 3.8 times the 181 orders placed during December 18–24. Yet Black Friday week had the **lowest average order value** of the eight weeks studied: £440.93, compared with £511.97 in the final week. The data records what customers paid, but it does not identify promotions, so the effect of discounts remains unknown.

## The four weeks before Christmas

| Measure | Oct 30–Nov 26, 2010 | Nov 27–Dec 24, 2010 |
| --- | ---: | ---: |
| Paid merchandise orders | 2,484 | 1,868 |
| Average order value | £524.17 | £504.21 |
| Median order value | £300.30 | £263.76 |
| Share of orders under £100 | 12.8% | 18.0% |

Compared with the preceding four weeks, order count fell **24.8%** and average order value fell **3.8%**. Smaller baskets also became more common: by the final four weeks, nearly one in five orders was under £100.

## What the other years show

In 2009, orders fell from 649 during December 1–7 to 439 during December 15–21. In 2011, the file ends on December 9. Between November 17–23 and December 1–7 that year, orders fell from 708 to 652 while the average basket rose from £465.22 to £521.00.

## How orders were counted

I counted each invoice with at least one paid merchandise item once and calculated its value by summing quantity × unit price across eligible lines. I removed overlapping invoices from the two annual exports and excluded cancellations, fees and gift vouchers. I kept usable lines with missing customer IDs because the invoice number still identifies the order. The figures measure gross merchandise purchases before later returns.
