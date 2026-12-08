# Buyers vs Non-Buyers: A Power BI Analysis of an Online Retailer Store

## The problem
An online retailer turns only about 15.6% of visits into purchases, so roughly 5 in 6 visits end without a sale. I looked at how buying and non-buying visits differ, so the team can decide where to focus fixes and marketing spend.

## The data
The Online Shoppers Purchasing Intention dataset from the UCI Machine Learning Repository. Each row is one visit, with browsing behavior, visitor type, month, traffic source and whether the visit ended in a purchase. It covers 10 months. January and April are not in it.

## Data cleaning

1. Loaded the CSV and made the first row the column headers.
2. Set the right data type for each column.
3. Fixed the month names with a conditional column, so "Feb" became "February", and deleted the old month column.
4. Reordered the columns and checked the data types again.
5. Removed 125 duplicate rows, which left 12,205 visits.
6.  Added a second conditional column with the month number, so months sort in calendar order and not alphabetically.
7. Created two new columns, Day Type (Weekday or Weekend) and Outcome (Buyer or Non-buyer). The original Weekend and Revenue columns only held True or False, which doesn't read well on a chart.
8. Set the data types one last time.

## What I did

- Built the report in Power BI.
-  Wrote DAX measures for conversion rate, buyers, non-buyers and share of non-buyers.
-  Used medians instead of averages for browsing behavior, because a few very long visits pull the averages up.
-  Built five pages: conversion and timing, visitor type, browsing behavior, traffic and special days, and a summary.

   ## The report

### Page 1: Conversion and timing
![Page 1: Conversion and timing](Screenshots/page-1-conversion-&-timing.png)

### Page 2: Visitor type
![Page 2: Visitor type](Screenshots/page-2-visitor-type.png)

### Page 3: Browsing behaviour
![Page 3: Browsing behaviour](Screenshots/page-3-browsing-behaviour.png)

### Page 4: Traffic and special days
![Page 4: Traffic and special days](Screenshots/page-4-traffic-&-special-days.png)

### Page 5: Summary
![Page 5: Summary](Screenshots/page-5-summary.png)

## What I found

-  About 15.63% of visits end in a purchase. Conversion climbs through the year and peaks in November (25.5%). Weekends are slightly better than weekdays (17.5% vs 15.1%).
-  New visitors convert at 24.9% and returning visitors at 14.1%. But returning visitors are most of the traffic, so they make up 87% of the visits that end without a sale.
-  A typical buyer views 29 product pages and spends about 18 minutes on them. A typical non-buyer views 16 pages and spends about 9 minutes. Most buyer visits never bounce at all.
-  Traffic source 2 brings the most visits and converts well (21.66%). Sources 3, 1 and 13 bring lots of visits, but only 5.91% to 10.97% buy.
-  Visits close to a special day convert worse (3.40% to 8.29%) than normal days (16.71%).

## What I'd suggest

-  Look at the returning visitor experience first, because that's where most of the lost sales are.
-  Review what's being spent on traffic sources 3, 1 and 13.
-  Keep source 2 working and make the most of November.

## Limits

-  Traffic sources are ID numbers, so I can't say which channels they are.
- Visits are not unique people, so one person can show up more than once.
- The data shows patterns, not causes. Buyers browse more, but that doesn't prove browsing more makes someone buy.
-  Some groups are small (February, the special day groups), so I wouldn't read much into the differences between them.

## Data: Online Shoppers Purchasing Intention Dataset, UCI Machine Learning Repository.
