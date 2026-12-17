# OM 621 | Transportation Cost Estimation and Forecasting in Power BI

For Assignment 3, I created a four-page report in Power BI. One of the things I wanted to look at was whether the manufacturing site with the most transportation tasks in Assignment 2 also had the highest transportation cost and the longest invoice delay.

You can open the [Power BI report](transportation_costs.pbix) in Power BI Desktop on Windows. I included screenshots of the first three pages below. The screenshots show all sites, divisions, years, and transportation modes. You can select an image to view it at its original size.

## 1. Overview

In Assignment 2, US77 had the most recorded transportation tasks. Once I connected the site data to the transportation data, I could see that US77 was Louisville.

[![All years. The cost comparison by mode and region appears beside site cost and average delay cards.](overview.png)](overview.png)

Louisville also had the highest transportation cost at $1,236,465,027.18. However, the average invoice delay was 18.98 days in Louisville compared with 26.94 days in Chon Buri and 26.83 days in Guangzhou.

### Looking at a specific year

1. Select **2024** under **Year**.
2. In the bar chart, place your cursor over the blue **AMER** bar for **Less Than Container Load**. The total for that region and mode should be about $294 million for 2024.
3. Clear the year selection to go back to the three-year totals shown above.

## 2. Delay Analysis

I used the bar chart to compare the average delay for each mode. The error bars show one standard deviation above and below the average. I also included the histograms so I could see how often each delay occurred.

[![All sites, divisions and years. The longest average delays are for less-than-container loads. Ten histograms appear in two columns.](delay.png)](delay.png)

| Transportation mode | Average delay (days) | Standard deviation (days) | Shortest to longest delay (days) |
| --- | ---: | ---: | ---: |
| Less Than Container Load | 60.48 | 34.63 | 1–120 |
| Full Container Load | 30.55 | 17.29 | 1–60 |
| Air Parcel | 1.00 | 0.00 | 1–1 |
| Ground Parcel | 1.00 | 0.00 | 1–1 |

For Less Than Container Load, the average delay was about 60 days, but some invoices took as long as 120 days to arrive. Both parcel modes had a delay of one day. The count scales differ across the histograms, so I used the horizontal axis to compare how long the delays were.

### Comparing Louisville with all manufacturing sites

1. Choose **Louisville** under **Site City** and leave all divisions and years selected.
2. Check the bar for **Less Than Container Load**. The average for Louisville should be about 60.28 days, compared with 60.48 days for all sites.
3. Select a division or year to see how the chart and histograms change. Clear the selections when you finish.

My [Assignment 2 boxplot](../plots/q4_after.png) shows the median and spread in weeks. The Power BI bar chart shows the average in days.

## 3. Forecasting by Mode

I first grouped the invoice amounts by shipping month in Python. In Power BI, I used the same monthly breakdown to forecast the following 12 months and set the seasonality to 12 months.

[![All modes. Historical monthly costs in blue through December 2024 and a dashed orange 2025 forecast with a shaded band.](forecast.png)](forecast.png)

The solid blue line shows the monthly transportation costs from January 2022 through December 2024. The total went from approximately $123.28 million in November 2024 to $67.52 million in December. The dashed orange line shows the forecast for 2025, and the shaded area shows the 95% confidence interval.

### Comparing the two container modes

1. Leave **Site City** and **Division** set to **All**.
2. Select **Less Than Container Load**. Look at how the monthly costs changed over the three years and where the forecast begins.
3. Clear that selection and choose **Full Container Load**. Compare its historical trend and forecast with the first mode.
4. Clear the transportation mode selection to return to the combined forecast shown above.

## 4. Data, Terms, and Definitions

I included the project description, sources, definitions, and my contact information on this page. Use the information button in the upper right corner of any of the first three pages to open it. In Power BI Desktop's editing view, [hold Ctrl while clicking the button](https://learn.microsoft.com/en-us/power-bi/create-reports/desktop-buttons?tabs=powerbi-desktop). Use the back button to return to the previous page.

## Opening the files on another computer

The report includes the imported data. If you want to refresh the report, download the [three Assignment 3 CSV files](../data/assignment_3/) and update their source paths in your local copy of Power BI.

[Back to my OM 621 assignments](../README.md)
