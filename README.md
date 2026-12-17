# AdventureWorks Sales and Revenue Overview

A three-page Power BI report on Microsoft's AdventureWorks sample sales data, rebuilt as a single interactive HTML page: 31,465 orders and 109.8M in sales between May 2011 and June 2014, by product, territory, channel and shipping method.

**Live version:** https://hamsa-elasaal.github.io/advsales-dashboard/

![Sales and Revenue Overview page of the Power BI report](advsales-overview.jpg)

*The first page of the original Power BI report.*

## The question

Where does this business actually make its money, and what is driving the totals? The report breaks sales down by year and month, by product category and subcategory, by product, by territory and by channel, and separates tax and freight from sales so the three are not confused.

## Try it

`index.html` is an HTML adaptation of the report's first page. Same figures, same questions, rebuilt so the filters work without Power BI installed. It is not a Power BI Service share and not a screenshot: the counters and the charts are recalculated in the browser from the same tables, so changing a filter moves every number at once.

Filters: year, product category and channel. The address bar takes them too, for example `index.html?year=2013&cat=Bikes`.

## What the numbers say

1. **109,846,381 in sales across 31,465 orders**, an average of 3,491 per order, from 19,119 customers. Tax adds 10,186,974 (9.3% of sales) and freight 3,183,430 (2.9%).
2. **Bikes are the business.** 94,651,173 of 109,846,381, or 86.2%. Components follow at 11,802,593 (10.7%), then Clothing (2,120,543) and Accessories (1,272,073). Inside Bikes, Road Bikes (43,909,438) and Mountain Bikes (36,445,444) are 73.2% of everything sold.
3. **Resellers carry 73.3%** (80,487,704) against 26.7% direct online (29,358,677). The carrier split is identical, because every reseller order ships CARGO TRANSPORT 5 and every online order ships XRQ - TRUCK GROUND. The other three shipping methods in the model are never used.
4. **Tax and freight are the trap in this dataset.** They are recorded once per order and repeated on every one of the order's lines, so summing those columns over 121,317 lines gives 251,809,269 in tax against a true 10,186,974, about 24.7 times too much. The report and the web page take them once per order.
5. **2014 is a part year.** The data stops on 30 June 2014 and that June is nearly empty (49,006 against 5,366,675 in May), so 2014's 20,057,929 covers six months against 43,622,479 in 2013. On the five months complete in both years, January to May 2014 was 20,008,923 against 13,594,753 in 2013, up 47%, while orders rose from 2,022 to 10,822, so average order value fell from 6,723 to 1,849.
6. **The top of the product list is one product line.** The five best-selling products are all Mountain-200 variants, led by Mountain-200 Black, 38 at 4,400,593.

## Data

Microsoft's AdventureWorks sample database (AdventureWorks2019), imported into a Power BI model from a local SQL Server instance. The fact table holds 121,317 order lines over 31,465 orders from 19,119 customers, joined to product, territory, customer and shipping tables and a date table.

Every company, person, address and transaction in it is fictional. It is a sample built to demonstrate a database design.

## Source and licence

The sample is published by Microsoft in [microsoft/sql-server-samples](https://github.com/microsoft/sql-server-samples/tree/master/samples/databases/adventure-works) under the MIT licence, and the licence text sits in the same repository at `license.txt`. The figures here come from that sample, not from any real business.

## Tools

Power BI Desktop for the data model, the DAX measures and the three report pages. The web adaptation is HTML, CSS and vanilla JavaScript, one file with no external requests, so it works offline and loads nothing from a third party.

## What is not in this repository

The Power BI file and its tables. The model contains 121,317 order lines, a customer table, a payment-card table with card numbers, employee contact details and the author's machine name in the query steps, so the file stays private. What is published is the adaptation, the original report image, the write-up and the method.

## What I would add next

- A proper time comparison instead of a partial year, using a complete 2013 against a complete 2012.
- Margin rather than revenue, which the sample supports through product cost.
- A cleaner set of measures. The model carries more than one measure doing a similar job, and it deserves tidying.
