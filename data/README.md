# OM 621 | Transportation data

In Assignment 2, I used the transportation records to calculate invoice delays and compare transportation costs over time. In Assignment 3, I also had access to information about the manufacturing sites and divisions. I used those two additional files to display the names associated with the codes from Assignment 2.

| Assignment | File | What it contains |
| --- | --- | --- |
| 2 | [tr_data_22_24.csv](tr_data_22_24.csv) | The 208,799 transportation records I used in Python |
| 3 | [tr_data_22_24.csv](assignment_3/tr_data_22_24.csv) | The invoice data I loaded into Power BI |
| 3 | [site_data.csv](assignment_3/site_data.csv) | Manufacturing site codes, cities, countries, and shipping information |
| 3 | [division_data.csv](assignment_3/division_data.csv) | The code and name for each of the 12 divisions |

## Assignment 2 — Calculating invoice delays and monthly costs

Each row represents a transportation record. I used `shipping_date` and `invoice_date` to calculate the delay. I then grouped the invoice amounts in `usda_invoice_amount` by the month the shipment took place. The amounts are in US dollars.

The two copies of `tr_data_22_24.csv` in my submitted assignments have the same contents. I kept them in separate folders since one was part of my Python assignment and the other was part of my Power BI assignment. Combining the two would count each record twice.

## Assignment 3 — Connecting the three tables in Power BI

I used the `site` and `division` columns in the transportation data to connect each record to its manufacturing site and division.

| Column in the transportation data | Matching column | Example |
| --- | --- | --- |
| `site` | `manufacturing_site` in the site file | `US77` is Louisville. |
| `division` | `division_code` in the division file | `0790` is Imaging. |

The same code can appear on several transportation records. Each code appears once in its corresponding site or division table. Keeping the division codes as text also preserves the first zero in a code such as `0790`.

There were 22,956 transportation records without a division code. These records still had invoice amounts, so I included them in the overall transportation cost.

[Back to my OM 621 assignments](../README.md)
