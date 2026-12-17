# OM 621 | Transportation Cost Estimation and Forecasting

## Executive Summary

For my three OM 621 assignments at California State University San Marcos, I looked at how a company could budget for transportation costs when it takes weeks or even months to receive an invoice. I chose Hunter Industries in San Marcos for my [Assignment 1 case](story/assignment_1.pdf) and used the course datasets for Assignments 2 and 3.

One shipment in the dataset left site US77 for Dallas on November 6, 2023. The invoice for **$104,107.73** arrived on January 5, 2024. If the Director of Supply Chain used only the invoices received by December 31 to calculate the year's transportation costs, this November shipment would be missing from the total.

I used [Python](notebook/assignment_2.ipynb) to calculate the time between the shipping and invoice dates for 208,799 transportation records. The median delay was 12 days. When I [broke down the delay by transportation mode](plots/q4_after.png), the median for Less Than Container Load was 60 days, the same as the Dallas shipment.

I then used [Power BI](pbi/transportation_costs.pbix) to compare costs and delays by site, division, and transportation mode and to forecast the next 12 months of transportation costs.

[![All modes. Historical monthly costs in blue through December 2024 and a dashed orange 2025 forecast with a shaded band.](pbi/forecast.png)](pbi/forecast.png)

*The blue line shows the monthly costs for 2022 through 2024. The dashed orange line shows the 2025 forecast for all modes combined. My [Power BI walkthrough](pbi/README.md) shows how to compare individual modes.*

Given the longer delays, I would start by checking which container shipments were still waiting on an invoice at the end of each month.

## Assignment 1 — Storytelling with data

### Who, What, and How

As a consultant working with the Director of Supply Chain at Hunter Industries, I wanted to determine how much the company had committed to paying for transportation and how much of that cost belonged to each business area.

I would first meet with the director and my manager at the consulting firm to go over the company's budgeting process. I would also ask the analysts, data engineers, and program managers how they match shipments to invoices and what they do when an invoice arrives after they have prepared the monthly report.

I would then request sample shipment and invoice records, check for missing dates and division codes, and identify any shipments I could not match to an invoice.

| Data needed | How I would use it |
| --- | --- |
| Must-have | A current list of shipments, an identifier to match each shipment to its invoice, the invoice status, shipping and invoice dates, division, transportation mode, and historical invoice amounts would allow me to identify outstanding shipments and estimate their costs by division. |
| Good-to-have | The carrier, route, shipment size and weight, and whether the shipment was internal or customer related would help me compare similar shipments. |

### My 3-Minute Story

*Question 4, pages 3 and 4 of my [original report](story/assignment_1.pdf).*

Hunter Industries relies on transportation to move products across its operations and to customers. However, transportation invoices may arrive weeks or even months after a shipment takes place. If the Director of Supply Chain looks only at invoices that have already been received, the company's reported transportation spending may understate what Hunter has committed to paying. The problem becomes more difficult because shipments can originate from different business areas and use different transportation modes. This means delayed invoices affect more than just the company's estimate of total transportation spending. They can also make it difficult to determine how much transportation cost should be allocated to each business area and how much should be budgeted for upcoming periods.

Rather than waiting for every invoice to arrive before understanding these costs, we could use Hunter's historical shipment and invoice data to estimate the transportation costs associated with shipments that have not yet been invoiced. Historical relationships between shipments, transportation modes, carriers, routes, and eventual invoice amounts could help produce those estimates. Combining estimated costs with costs from invoices that have already been received would provide the Director of Supply Chain with a more complete picture of current transportation spending. This information could then be used to forecast future transportation costs and show how those costs are distributed across Hunter's business. The goal is not to replace final invoices with estimates, but to give the director useful information during the period when those invoices are still unavailable. Instead of making budgeting and cost allocation decisions using an incomplete view of transportation spending, the Director of Supply Chain could use the estimates and forecasts to make those decisions earlier and more confidently.

Therefore, I believe we should use Hunter's shipment activity alongside historical invoice data to estimate outstanding transportation costs and forecast future spending. Doing so would allow the Director of Supply Chain to make more informed budgeting and cost-allocation decisions without having to wait weeks or months for every delayed transportation invoice to arrive.

### Storyboard

[![Six panels trace the delay, its budget impact, the missing amount, the forecast and the allocation decision.](story/storyboard.jpg)](story/storyboard.jpg)

*For Question 5, I started my storyboard with the delay between the shipment and the invoice. I then showed how that delay would affect the director's estimate of current spending, the budget for upcoming months, and the amount allocated to each business area.*

## Assignment 2 — Exploring the transportation data in Python

| File or folder | What you can open here |
| --- | --- |
| [Python notebook](notebook/assignment_2.ipynb) | My code, before and after visualizations, and commentary for each question |
| [Data](data/tr_data_22_24.csv) | The original transportation records from 2022 through 2024 |
| [Plots](plots/) | All 13 of my final visualizations |

### Question 1 — Comparing the data with what I requested in Assignment 1

The dataset included both dates, the invoice amount, the manufacturing site, the transportation mode, the division code, the region, and the destination. However, every record already had an invoice date and amount. This allowed me to calculate how long it took to receive an invoice. I would still need the current invoice status to identify which shipments had yet to be invoiced.

There were also 8,250 records without a site, 642 without a transportation mode, and 22,956 without a division. I kept these records when calculating overall spending and excluded the missing labels when comparing specific categories.

### Question 2 — Manufacturing sites and transportation modes

US77 had the most recorded transportation tasks, with 113,989. When I [separated the sites by region](plots/q2B_after.png), US77 still had the most tasks in AMER, APAC, and EMEA. [Less Than Truckload](plots/q2C_after.png) was the most frequently used mode, with 41,413 records, followed closely by Full Truckload with 41,175.

### Questions 3 and 4 — Calculating and comparing invoice delays

When I loaded the data, both dates were stored as text. I converted them to datetime values and subtracted the shipping date from the invoice date. I used the following code in Question 3 of my notebook.

```python
tr["shipping_date"] = pd.to_datetime(tr["shipping_date"])
tr["invoice_date"] = pd.to_datetime(tr["invoice_date"])
tr["delay"] = (tr["invoice_date"] - tr["shipping_date"])
```

For the Dallas shipment, the difference between November 6 and January 5 was 60 days. Across all shipments, the delays ranged from 1 to 120 days.

The [three regions](plots/q3_1B_after.png) had similar delay distributions. I saw more of a difference when I separated the data by [manufacturing site](plots/q3_1D_after.png) and transportation mode. I also found that [invoice amounts generally increased as the delay increased](plots/q3_2B_after.png), although the amounts varied considerably.

[![Less-than-container loads have the longest median delay, followed by full containers. Both parcel modes have short delays.](plots/q4_after.png)](plots/q4_after.png)

*I used a boxplot to compare the median and spread of the invoice delays for each mode. The horizontal axis shows the delay in weeks.*

The median delay was 60 days for Less Than Container Load and 31 days for Full Container Load. For both parcel modes, it was only one day. This helps explain why using the overall median of 12 days would underestimate the typical wait for either container mode.

### Question 5 — Transportation costs by shipping month

My first visualization showed each individual invoice amount by shipping date. Given the number of shipments that took place on the same day, it was difficult to see how much the company spent each month. I used `groupby()` with `pd.Grouper()` to sum the invoice amounts by shipping month. This gave me 36 rows, one for each month from January 2022 through December 2024.

[![Monthly totals rise from 2022 to 2024 with drops each December.](plots/q5_after.png)](plots/q5_after.png)

*Monthly transportation costs generally increased over the three years and dropped from November to December each year.*

I also [separated the monthly totals by transportation mode](plots/q5_modes_after.png). Spending on Less Than Container Load increased considerably over the three years, while spending on Full Container Load remained relatively stable. I wanted to see how that difference would carry over to the forecast in Power BI.

## Assignment 3 — Creating the Power BI dashboard

For the third assignment, I used [three data files](data/assignment_3/) to create my [Power BI report](pbi/transportation_costs.pbix). The site and division files allowed me to display names in place of codes. For example, [the site file](data/assignment_3/site_data.csv) identifies US77 as Louisville.

### 1. Overview

[![All years. The cost comparison by mode and region appears beside site cost and average delay cards.](pbi/overview.png)](pbi/overview.png)

Louisville had the highest total transportation cost at $1,236,465,027.18. However, it took an average of 18.98 days to receive an invoice in Louisville compared with 26.83 days in Guangzhou. Chon Buri had the longest average delay at 26.94 days.

### 2. Delay Analysis

[![All sites, divisions and years. The longest average delays are for less-than-container loads. Ten histograms appear in two columns.](pbi/delay.png)](pbi/delay.png)

I used a bar chart to show the average delay with one standard deviation on either side. The histograms show how the delays were distributed for each mode. The table below compares these averages with the medians from my Assignment 2 boxplot.

| Transportation mode | Median delay in Python (days) | Average delay in Power BI (days) |
| --- | ---: | ---: |
| Less Than Container Load | 60 | 60.48 |
| Full Container Load | 31 | 30.55 |

### 3. Forecasting by Mode

I used a 12-month seasonal cycle for the [forecast shown in the executive summary](pbi/forecast.png). The shaded area around the forecast represents the 95% confidence interval. To compare the two container modes, you can select each one separately while keeping the same site and division.

### 4. Data, Terms, and Definitions

I included the project overview, data sources, definitions, and contact information on the last page. You can access it using the information button in the upper right corner of the other three pages.

## Overall conclusion

Going back to the Dallas shipment, I included the $104,107.73 in the November 2023 total because that was when the shipment took place. In December, the director would still have needed an estimate for that shipment. Once the invoice arrived in January, the company could replace the estimate with the actual amount so it would only count the cost once.

## Opening the notebook and dashboard

1. Download the repository and keep the `data`, `notebook`, `plots`, and `pbi` folders together.
2. Open the notebook in VS Code or Jupyter with pandas and plotnine installed. Run the cells in order from the `notebook` folder. The notebook reads `../data/tr_data_22_24.csv` and saves the final visualizations in `../plots/`.
3. Open the PBIX file in Power BI Desktop on Windows. My [dashboard walkthrough](pbi/README.md) includes examples for each page. To refresh a local copy, point the three sources to the [Assignment 3 data folder](data/assignment_3/). I listed the file names and matching columns in the [data README](data/README.md).

## References

- [Assignment 1 report](story/assignment_1.pdf). Questions 4 and 5 include my 3-minute story and storyboard. The references I used for the case are on page 7.
- [Assignment 2 notebook](notebook/assignment_2.ipynb). I listed the course lectures and resources I used with the [transportation data](data/tr_data_22_24.csv) in the References section.
- [Assignment 3 Power BI report](pbi/transportation_costs.pbix). The last page identifies the data sources. The screenshots above show the report with all categories included.

Jorge Hernandez Ramirez | OM 621 | Fall 2026

[Back to my portfolio project](https://jorgehr01.github.io/om621_assignments/)
