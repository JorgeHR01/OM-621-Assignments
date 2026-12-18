# OM 621 | Transportation Cost Estimation and Forecasting

## Executive Summary

How can a company budget for transportation when invoices arrive weeks after a shipment? I chose Hunter Industries in San Marcos for my Assignment 1 case and used the OM 621 course data for Assignments 2 and 3.

On November 6, 2023, a Less Than Container Load shipment left the Louisville manufacturing site (US77) for Dallas. The **$104,107.73** invoice arrived 60 days later, on January 5, 2024. If the company had relied solely on invoices received by December 31 to calculate its transportation costs for 2023, this shipment would have been left out of the total.

In Question 3 of my [Python notebook](notebook/assignment_2.ipynb), the 50% row in `tr["delay"].describe()` shows a median delay of **12 days** across 208,799 records. For [Less Than Container Load](plots/q4_after.png), the median was **60 days**, the same as the Dallas shipment. I would check for outstanding invoices in that mode first at month-end.

**Power BI demo.** In the [Power BI report](pbi/transportation_costs.pbix), open **Forecasting by Mode** with all filters cleared. The solid blue line shows monthly costs by shipping date. The dashed orange line shows the 2025 forecast.

[![Monthly transportation costs from January 2022 through December 2024 in blue and the 2025 forecast in orange.](pbi/forecast.png)](pbi/forecast.png)

Switch between **Less Than Container Load** and **Full Container Load**. Both transportation modes followed a similar seasonal pattern, with spending generally increasing throughout the year before dropping in December. However, annual spending on Less Than Container Load nearly doubled between 2022 and 2024, while annual spending on Full Container Load remained relatively consistent. Given this difference, I would forecast transportation costs separately for each mode when preparing the budget.

## Assignment 1 — Storytelling with data

### Who, What, and How

For Assignment 1, I took on the role of a consultant advising the Director of Supply Chain at Hunter Industries. My objective was to determine how much the company had committed to paying for transportation, including shipments that had yet to be invoiced, and how those costs should be allocated across its business divisions.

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

The dataset included the shipping date, invoice date, invoice amount, manufacturing site, transportation mode, division code, region, and destination. Since every shipment in the dataset already had an invoice date and amount, I could determine how long it took to receive each invoice and examine historical transportation costs. However, to estimate current outstanding transportation costs, I would also need an updated list of shipments and their corresponding invoice statuses. This allowed me to calculate how long it took to receive an invoice. I would still need the current invoice status to identify which shipments had yet to be invoiced.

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

The [three regions](plots/q3_1B_after.png) had similar invoice delay distributions, with a median of 12 days in each region. When I compared [manufacturing sites](plots/q3_1D_after.png), the median delay ranged from 12 to 15 days. The differences were more pronounced across transportation modes. I also found that [larger invoice amounts were generally associated with longer delays](plots/q3_2B_after.png) across all three regions. However, the variation in invoice amounts suggests that delay alone would be insufficient to estimate the cost of an individual shipment.

[![Less-than-container loads have the longest median delay, followed by full containers. Both parcel modes have short delays.](plots/q4_after.png)](plots/q4_after.png)

*I used a boxplot to compare the median and spread of the invoice delays for each mode. The horizontal axis shows the delay in weeks.*

The median delay was 60 days for Less Than Container Load and 31 days for Full Container Load. For both parcel modes, it was only one day. This helps explain why using the overall median of 12 days would underestimate the typical wait for either container mode.

### Question 5 — Transportation costs by shipping month

My first visualization showed each individual invoice amount by shipping date. Given the number of shipments that took place on the same day, it was difficult to see how much the company spent each month. I used `groupby()` with `pd.Grouper()` to sum the invoice amounts by shipping month. This gave me 36 rows, one for each month from January 2022 through December 2024.

[![Monthly totals rise from 2022 to 2024 with drops each December.](plots/q5_after.png)](plots/q5_after.png)

*Monthly transportation costs generally increased over the three years and dropped from November to December each year.*

 I also [separated the monthly totals by transportation mode](plots/q5_modes_after.png). Annual transportation costs for Less Than Container Load increased from $320.71 million in 2022 to $604.61 million in 2024. Over the same period, annual costs for Full Container Load decreased slightly from $285.32 million to $283.02 million. Although both modes followed a similar seasonal pattern, their annual spending trends differed considerably. I wanted to see how that difference would carry over to the forecast in Power BI.

## Assignment 3 — Creating the Power BI dashboard

I connected the [transportation records](data/tr_data_22_24.csv) to the [site data](data/site_data.csv) and [division data](data/division_data.csv). I matched `site` to `manufacturing_site` and `division` to `division_code`. That allowed me to see that US77, the site with the most transportation tasks in Assignment 2, was Louisville.

The screenshots show all categories. You can select an image to enlarge it or open the [Power BI report](pbi/transportation_costs.pbix) in Power BI Desktop to try the filters.

### Overview

[![Transportation costs by mode and region beside total cost and average invoice delay for each site.](pbi/overview.png)](pbi/overview.png)

Between 2022 and 2024, Louisville had the highest total transportation cost at approximately $1.24 billion. Despite accounting for the most transportation spending, Louisville had an average invoice delay of 18.98 days, compared with 26.83 days in Guangzhou and 26.94 days in Chon Buri. This showed that the manufacturing sites with the highest transportation costs did not necessarily experience the longest invoice delays.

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

**Try it.** Select **Energy A** under **Division** and leave **Site City** set to **All**. Under **Transportation Mode**, select **Less Than Container Load** and then switch to **Full Container Load**. Compare how monthly transportation costs changed from 2022 through 2024 and how Power BI forecasts spending for each mode in 2025. Clear the division and transportation mode selections to return to the company-wide forecast.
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
