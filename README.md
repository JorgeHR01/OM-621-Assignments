# OM 621 | Transportation Cost Estimation and Forecasting

## Executive Summary

How can a company budget for transportation when invoices arrive weeks after a shipment? I chose Hunter Industries in San Marcos for my Assignment 1 case and used the OM 621 course data for Assignments 2 and 3.

One shipment left site US77 for Dallas on November 6, 2023. The **$104,107.73** invoice arrived on January 5, 2024. A year-end report based only on invoices received by December 31 would have missed that expense.

In Question 3 of my [Python notebook](notebook/assignment_2.ipynb), the 50% row in `tr["delay"].describe()` shows a median delay of **12 days** across 208,799 records. For [Less Than Container Load](plots/q4_after.png), the median was **60 days**, the same as the Dallas shipment. I would check for outstanding invoices in that mode first at month-end.

**Power BI demo.** In the [Power BI report](pbi/transportation_costs.pbix), open **Forecasting by Mode** with all filters cleared. The solid blue line shows monthly costs by shipping date. The dashed orange line shows the 2025 forecast.

[![Monthly transportation costs from January 2022 through December 2024 in blue and the 2025 forecast in orange.](pbi/forecast.png)](pbi/forecast.png)

Switch between **Less Than Container Load** and **Full Container Load**. Spending on the first rose over the three years while spending on the second stayed fairly steady. I would review their forecasts separately before setting the budget.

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

*From Assignment 1, Question 4.*

Hunter Industries relies on transportation to move products across its operations and to customers. However, transportation invoices may arrive weeks or even months after a shipment takes place. If the Director of Supply Chain looks only at invoices that have already been received, the company's reported transportation spending may understate what Hunter has committed to paying. The problem becomes more difficult because shipments can originate from different business areas and use different transportation modes. This means delayed invoices affect more than just the company's estimate of total transportation spending. They can also make it difficult to determine how much transportation cost should be allocated to each business area and how much should be budgeted for upcoming periods.

Rather than waiting for every invoice to arrive before understanding these costs, we could use Hunter's historical shipment and invoice data to estimate the transportation costs associated with shipments that have not yet been invoiced. Historical relationships between shipments, transportation modes, carriers, routes, and eventual invoice amounts could help produce those estimates. Combining estimated costs with costs from invoices that have already been received would provide the Director of Supply Chain with a more complete picture of current transportation spending. This information could then be used to forecast future transportation costs and show how those costs are distributed across Hunter's business. The goal is not to replace final invoices with estimates, but to give the director useful information during the period when those invoices are still unavailable. Instead of making budgeting and cost allocation decisions using an incomplete view of transportation spending, the Director of Supply Chain could use the estimates and forecasts to make those decisions earlier and more confidently.

Therefore, I believe we should use Hunter's shipment activity alongside historical invoice data to estimate outstanding transportation costs and forecast future spending. Doing so would allow the Director of Supply Chain to make more informed budgeting and cost-allocation decisions without having to wait weeks or months for every delayed transportation invoice to arrive.

### Storyboard

[![Six panels trace the delay, its budget impact, the missing amount, the forecast and the allocation decision.](plots/storyboard.jpg)](plots/storyboard.jpg)

*For Question 5, I started my storyboard with the delay between the shipment and the invoice. I then showed how that delay would affect the director's estimate of current spending, the budget for upcoming months, and the amount allocated to each business area.*

## Assignment 2 — Exploring the transportation data in Python

| File or folder | What you can open here |
| --- | --- |
| [Python notebook](notebook/assignment_2.ipynb) | My code, before and after visualizations, and commentary for each question |
| [Data](data/tr_data_22_24.csv) | The original transportation records from 2022 through 2024 |
| [Plots](plots/) | My 13 final Python plots and the Assignment 1 storyboard |

### Question 1 — Comparing the data with what I requested in Assignment 1

The dataset included both dates, the invoice amount, the manufacturing site, the transportation mode, the division code, the region, and the destination. However, every record already had an invoice date and amount. This allowed me to calculate how long it took to receive an invoice. I would still need the current invoice status to identify which shipments had yet to be invoiced.

There were also 8,250 records without a site, 642 without a transportation mode, and 22,956 without a division. I included these records in the overall spending total. When I compared sites, for example, I left out the records that had no site code.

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

I connected the [transportation records](data/tr_data_22_24.csv) to the [site data](data/site_data.csv) and [division data](data/division_data.csv). I matched `site` to `manufacturing_site` and `division` to `division_code`. That allowed me to see that US77, the site with the most transportation tasks in Assignment 2, was Louisville.

The screenshots show all categories. You can select an image to enlarge it or open the [Power BI report](pbi/transportation_costs.pbix) in Power BI Desktop to try the filters.

### Overview

[![Transportation costs by mode and region beside total cost and average invoice delay for each site.](pbi/overview.png)](pbi/overview.png)

Louisville had the highest transportation cost at $1,236,465,027.18. However, its average invoice delay was 18.98 days compared with 26.83 days in Guangzhou and 26.94 days in Chon Buri.

**Try it.** Select **2024** under **Year** and hover over the blue **AMER** bar for **Less Than Container Load**. The cost for that region and mode was about **$294 million** in 2024. Clear the year selection to return to the three-year totals.

### Delay Analysis

[![Average invoice delays with one standard deviation on either side and ten histograms showing how the delays vary by mode.](pbi/delay.png)](pbi/delay.png)

The bars show the average delay in days. The error bars show one standard deviation on either side of the average. I used the histograms to see how often each delay occurred. For Less Than Container Load, invoices took anywhere from 1 to 120 days to arrive.

| Transportation mode | Median delay in Python (days) | Average delay in Power BI (days) |
| --- | ---: | ---: |
| Less Than Container Load | 60 | 60.48 |
| Full Container Load | 31 | 30.55 |

**Try it.** Select **Louisville** under **Site City** and leave all years and divisions selected. For Less Than Container Load, the average changes from **60.48 days** across all sites to **60.28 days** in Louisville. Even though Louisville averaged 18.98 days across all modes, I would still allow about two months for this type of invoice. Clear the site selection before comparing other sites.

### Forecasting by Mode

I grouped the invoice amounts by shipping month in Python and used the same monthly breakdown in Power BI. Across all modes, the total dropped from $123.28 million in November 2024 to $67.52 million in December. I saw a similar drop at the end of 2022 and 2023.

For the [forecast in the executive summary](#executive-summary), I used a 12-month seasonal cycle to forecast the next 12 months. The shaded area shows the 95% confidence interval.

**Try it.** Select a division and keep **Site City** set to **All**. Compare the two container modes one at a time. Does the division follow the same spending pattern as the company? Clear both selections to see the combined forecast again.

### Data, Terms, and Definitions

I included the project overview, sources, definitions, and contact information on the last page. In Power BI Desktop's editing view, hold **Ctrl** and click the information button in the upper right corner of any of the three report pages. Use the back button to return to the previous page.

## Overall conclusion

I included the Dallas shipment in the November 2023 total because I grouped costs by shipping date. At the end of December, the director would still have needed an estimate. When the invoice came in on January 5, the company could replace that estimate with $104,107.73 and count the shipment only once.

## Opening the notebook and dashboard

1. Download the repository and keep the `data`, `notebook`, `plots`, and `pbi` folders together.
2. Open [assignment_2.ipynb](notebook/assignment_2.ipynb) in VS Code or Jupyter with pandas and plotnine installed. Run the cells in order from the `notebook` folder. The notebook reads `../data/tr_data_22_24.csv` and saves the final visualizations in `../plots/`.
3. Open [transportation_costs.pbix](pbi/transportation_costs.pbix) in Power BI Desktop on Windows. The report includes the imported data. To refresh it, point each of the three sources to its matching CSV in [data](data/).

The transportation CSVs in my two submissions had identical contents, so I included one copy here. Assignment 3 also used the site and division tables. Keep division codes such as `0790` as text to preserve the leading zero.

## References

- **Assignment 1.** My 3-minute story and storyboard are from my original report. I used Hunter Industries' company information and OM 621 lectures on context, effective visuals, clutter, and attention.
- **Assignment 2.** My [Python notebook](notebook/assignment_2.ipynb) includes the references for the analysis and visualizations.
- **Assignment 3.** The last page of my [Power BI report](pbi/transportation_costs.pbix) identifies the data sources.

Jorge Hernandez Ramirez | OM 621 | Fall 2026

[Back to my portfolio project](https://jorgehr01.github.io/om621_assignments/)
