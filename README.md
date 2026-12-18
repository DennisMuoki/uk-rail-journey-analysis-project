# UK Rail Journey Analysis Project

[![Power BI](https://img.shields.io/badge/BI%20tool-Microsoft%20Power%20BI-F2C811?logo=powerbi&logoColor=black)](https://powerbi.microsoft.com/)
[![Power Query](https://img.shields.io/badge/Preparation-Power%20Query-742774)](https://learn.microsoft.com/power-query/)
[![DAX](https://img.shields.io/badge/Calculations-DAX-0b7285)](https://learn.microsoft.com/dax/)
[![Dataset](https://img.shields.io/badge/Transactions-31%2C653-1f6feb)](#dataset)
[![Dashboard](https://img.shields.io/badge/Report-2%20interactive%20pages-6f42c1)](#dashboard)

An end-to-end Power BI project exploring **31,653 UK railway transactions** to understand ticket purchasing behaviour, revenue performance, route contribution, delay reasons, and journey reliability.

The report, titled **UK Rail Journey Insights**, combines commercial and operational views across two interactive pages: **Journey Overview** and **Route Performance**.

This repository is based on [“UK Rail Journey Insights: Analysing Journey Performance, Revenue and Reliability with Power BI”](https://medium.com/@infolinkmuoki/uk-rail-journey-insights-analysing-journey-performance-revenue-and-reliability-with-power-bi-f24fb7c2e09d), written by [Dennis Muoki](https://medium.com/@infolinkmuoki).

> **Accuracy note:** The source article publishes the Power BI workflow, screenshots, and documented results. It does not publish the original `.pbix` file, original CSV, or a separate Excel project workbook. The included Excel file is a documentation companion containing only information explicitly published in the article.

## Table of contents

- [Project overview](#project-overview)
- [Objectives](#objectives)
- [Dataset](#dataset)
- [Data cleaning](#data-cleaning)
- [Analysis](#analysis)
- [Pivot Tables](#pivot-tables)
- [Dashboard](#dashboard)
- [Key insights](#key-insights)
- [Recommendations](#recommendations)
- [Tools used](#tools-used)
- [Repository contents](#repository-contents)
- [Conclusion](#conclusion)
- [Source documentation](#source-documentation)

## [![Project overview](https://img.shields.io/badge/01-Project%20overview-1f6feb)](#project-overview)

Railway operators need to balance revenue generation with reliable service delivery. This project turns ticket transactions into a two-page report covering:

- Ticket purchasing behaviour
- Revenue and fare performance
- Route contribution
- Ticket type and class performance
- Payment method mix
- Delays and cancellations
- Completed journeys and on-time performance

The report was designed to help stakeholders understand both the commercial and operational sides of the railway business.

![UK Rail Journey Insights project summary](Images/01-project-summary.png)

*Power BI project summary from the source article.*

## [![Objectives](https://img.shields.io/badge/02-Objectives-1f6feb)](#objectives)

The analysis was guided by these questions:

- How many tickets were purchased, and how much revenue was generated?
- Which days recorded the highest ticket demand?
- Which ticket types and classes contributed most to revenue?
- Which routes generated the highest sales?
- What were the most frequently reported reasons for delays?
- What proportion of completed journeys arrived on time?

## [![Dataset](https://img.shields.io/badge/03-Dataset-1f6feb)](#dataset)

The project used a CSV file named `railway.csv` containing **31,653 ticket transactions**.

The documented fields included:

| Field | Analytical use |
|---|---|
| Transaction ID | Distinct ticket-count measure |
| Date of Journey | Date analysis and Calendar relationship |
| Departure Station | Route construction |
| Arrival Destination | Route construction |
| Journey Status | Completed, delayed, and cancelled analysis |
| Reason for Delay | Reported disruption analysis |
| Ticket Type | Advance, Off-Peak, and Anytime analysis |
| Ticket Class | Standard and First Class analysis |
| Price | Revenue and fare calculations |
| Payment Method | Payment-revenue analysis |
| Purchase Type | Interactive filtering |

![Original railway data](Images/02-source-railway-data.png)

*Original `railway.csv` data and columns from the source article.*

## [![Data cleaning](https://img.shields.io/badge/04-Data%20cleaning-1f6feb)](#data-cleaning)

Power Query was used to prepare the imported railway data before modeling.

### Data types

- Date fields were converted to date formats.
- Ticket prices were assigned numerical data types.
- Categorical fields were retained as text.

### Text standardisation

The `Reason for Delay` field was standardised to address inconsistent spelling, capitalisation, and unnecessary spaces. Text fields were trimmed to remove leading and trailing spaces.

### Column profiling

Column profiling was used to review errors, empty values, and inconsistencies. Some cancelled journeys had blank arrival information. Those blanks were retained because the journeys had not reached their intended destinations; no destinations were invented.

![Power Query cleaning](Images/03-power-query-cleaning.png)

*Power Query preparation and cleaning steps from the source article.*

## [![Analysis](https://img.shields.io/badge/05-Analysis-1f6feb)](#analysis)

### Calendar table

A Calendar table was created with DAX using `CALENDAR` and the minimum and maximum journey dates. It included:

- Month Name
- Day Name
- Day Number

Day Number allowed weekday trends to appear in chronological order rather than alphabetically. Month Name supported monthly filtering.

![Calendar table](Images/04-calendar-table.png)

*Calendar table showing month number, month name, day number, and day name.*

### Routes column

A calculated `Routes` column combined Departure Station and Arrival Destination into a directional route, such as `London Kings Cross → York`.

The dataset contained **65 unique routes**.

![Routes DAX column](Images/05-routes-dax-column.png)

*DAX formula and data view for the Routes column.*

### Data model

The `Railway` table served as the fact table. The Calendar table served as the date dimension. A one-to-many relationship connected Calendar to Railway, with Calendar on the one side and Railway on the many side.

A separate `_Measures` table stored explicit DAX measures away from the transaction table.

![Power BI data model](Images/06-power-bi-model.png)

*Power BI Model View showing Calendar, Railway, and `_Measures`.*

### DAX measures

Eight explicit measures were created:

**Commercial measures**

- Total Ticket Revenue
- Total Tickets Purchased
- Average Fare Price
- Total Routes

**Operational measures**

- On-Time Journeys
- Completed Journeys
- Cancelled Journeys
- On-Time Rate

On-Time Rate used `DIVIDE` to calculate on-time journeys as a proportion of completed journeys. Cancelled journeys were excluded from the denominator.

![DAX measures](Images/07-dax-measures.png)

*DAX measures from the source article.*

![Measures table](Images/08-measures-table.png)

*Measures table showing the eight explicit DAX measures.*

![On-time rate DAX](Images/09-on-time-rate-dax.png)

*DAX formula for the On-Time Rate measure.*

## [![Pivot Tables](https://img.shields.io/badge/06-Pivot%20Tables-1f6feb)](#pivot-tables)

This project was built in Power BI rather than Excel, so the documented analytical summary layer uses **DAX measures and Power BI visuals**, not Excel PivotTables. The equivalent reporting components are:

- Explicit DAX measures for commercial and operational KPIs
- Calendar-to-Railway relationship for time filtering
- Route-level calculated column
- Two dashboard pages with coordinated visuals
- Slicers for Ticket Class, Purchase Type, and Month
- A page navigator between Journey Overview and Route Performance

This section is included to map the requested portfolio structure to the actual documented project process without claiming that Excel PivotTables were used.

## [![Dashboard](https://img.shields.io/badge/07-Dashboard-1f6feb)](#dashboard)

The report contains two pages.

### Page one: Journey Overview

The Journey Overview page includes four KPI cards:

- Total Ticket Revenue: **£741,921**
- Total Tickets Purchased: **31,653**
- Average Fare Price: **£23.44**
- Total Routes: **65**

It also includes:

- Ticket purchases by day of week
- Ticket type distribution for Advance, Off-Peak, and Anytime
- Top five routes by ticket revenue
- Ticket purchases by reported delay reason and journey status

![Journey Overview dashboard](Images/10-journey-overview-dashboard.png)

*Full Journey Overview dashboard page from the source article.*

### Page two: Route Performance

The Route Performance page includes:

- On-Time Journeys: **27,481**
- Completed Journeys: **29,773**
- Cancelled Journeys: **1,880**
- On-Time Rate: **92.3%**
- Revenue by ticket type and class
- Revenue by payment method
- A route detail table

![Route Performance dashboard](Images/11-route-performance-dashboard.png)

*Full Route Performance dashboard page from the source article.*

### Interactive elements

Slicers were added for:

- Ticket Class
- Purchase Type
- Month

A page navigator connects Journey Overview and Route Performance.

![Dashboard slicers and navigation](Images/12-dashboard-slicers.png)

*Dashboard page navigation and slicers from the source article.*

## [![Key insights](https://img.shields.io/badge/08-Key%20insights-1f6feb)](#key-insights)

### Ticket type mix

| Ticket type | Share of purchases |
|---|---:|
| Advance | 55.48% |
| Off-Peak | 27.65% |
| Anytime | 16.87% |

Advance tickets represented more than half of recorded purchases.

![Ticket type distribution](Images/13-ticket-type-distribution.png)

*Ticket type distribution from the source article.*

### Revenue concentration by route

The top five routes generated approximately **£475,000**, representing around **64%** of total ticket revenue.

| Route | Approximate revenue |
|---|---:|
| London Kings Cross → York | £183,000 |
| Liverpool Lime Street → London Euston | £113,000 |
| London Paddington → Reading | £65,000 |
| London Euston → Manchester Piccadilly | £61,000 |
| London St Pancras → Birmingham New Street | £53,000 |

![Top routes by revenue](Images/14-top-routes-revenue.png)

*Top five routes by ticket revenue from the source article.*

### Weekly demand

Wednesday recorded the highest ticket volume at **4,962 tickets**. Friday recorded the lowest at **4,351 tickets**.

### Delay reasons

The dataset recorded **2,292 delayed journeys**.

| Reported delay reason | Delays |
|---|---:|
| Weather | 927 |
| Technical issues | 472 |
| Signal failures | 451 |
| Staff shortages | 355 |
| Traffic | 87 |

Weather was the leading reported cause and represented approximately 40% of recorded delays.

![Delay reasons](Images/15-delay-reasons.png)

*Reported delay reasons from the source article.*

### Reliability

The report recorded **27,481 on-time journeys out of 29,773 completed journeys**, producing an **on-time rate of 92.3%**. It also recorded **1,880 cancelled journeys**, approximately 5.9% of all ticket transactions.

![Reliability KPIs](Images/16-reliability-kpis.png)

*Route Performance KPI cards from the source article.*

### Ticket class and payment method

Standard Class generated approximately **£592,000**, compared with approximately **£149,000** from First Class. Standard Class contributed roughly 80% of total ticket revenue.

Advance Standard was the strongest individual ticket segment, generating approximately **£242,000**.

Credit Cards accounted for **63.28%** of ticket revenue. Contactless contributed **29.58%**, while Debit Cards accounted for **7.14%**.

![Payment method revenue](Images/17-payment-method-revenue.png)

*Revenue by payment method from the source article.*

## [![Recommendations](https://img.shields.io/badge/09-Recommendations-1f6feb)](#recommendations)

The source documentation identifies these areas for operational follow-up:

1. **Focus on high-revenue routes.** Review capacity, punctuality, and customer experience on the top five routes that contributed approximately 64% of revenue.
2. **Strengthen weather disruption planning.** Review contingency planning, disruption response, and passenger communication for weather-related delays.
3. **Investigate technical and signal issues.** Use maintenance records and route-level performance analysis to examine these delay categories.
4. **Explore targeted demand offers.** Investigate Friday and Off-Peak offers because Friday recorded the lowest ticket volume and Advance tickets dominated purchases.
5. **Improve First Class contribution.** Explore the factors influencing First Class purchases and whether targeted offers or upgrades could help.
6. **Analyse cancellations in more detail.** Break down the 1,880 cancelled journeys by route, month, and reported reason.
7. **Monitor punctuality and cancellations together.** Use both the 92.3% on-time rate and cancellation count for a fuller view of reliability.

These are areas for further investigation. Additional operational data would be needed to test causes and measure the impact of changes.

## [![Tools used](https://img.shields.io/badge/10-Tools%20used-1f6feb)](#tools-used)

- Microsoft Power BI
- Power Query
- Power BI data modeling
- DAX
- Calendar table design
- Calculated columns
- Measures table
- Interactive dashboard design
- Slicers and page navigation
- GitHub portfolio documentation

## [![Repository contents](https://img.shields.io/badge/11-Repository%20contents-1f6feb)](#repository-contents)

```text
.
├── Images/
│   ├── 01-project-summary.png
│   ├── 02-source-railway-data.png
│   ├── 03-power-query-cleaning.png
│   ├── 04-calendar-table.png
│   ├── 05-routes-dax-column.png
│   ├── 06-power-bi-model.png
│   ├── 07-dax-measures.png
│   ├── 08-measures-table.png
│   ├── 09-on-time-rate-dax.png
│   ├── 10-journey-overview-dashboard.png
│   ├── 11-route-performance-dashboard.png
│   ├── 12-dashboard-slicers.png
│   ├── 13-ticket-type-distribution.png
│   ├── 14-top-routes-revenue.png
│   ├── 15-delay-reasons.png
│   ├── 16-reliability-kpis.png
│   └── 17-payment-method-revenue.png
├── UK_Rail_Journey_Analysis_Project.xlsx
├── ATTRIBUTION.md
└── README.md
```

The Excel companion contains documentation sheets for the published KPIs, ticket-type mix, route revenue, delay reasons, reliability measures, payment mix, dataset fields, Power BI model, and source attribution. It does not recreate the unpublished CSV rows or PBIX file.

## [![Conclusion](https://img.shields.io/badge/12-Conclusion-1f6feb)](#conclusion)

UK Rail Journey Insights demonstrates how Power Query, a date dimension, route engineering, data modeling, DAX measures, and interactive report design can turn railway transactions into commercial and operational evidence.

The documented analysis shows that Advance tickets dominated purchasing, five routes contributed around 64% of revenue, weather was the leading reported delay reason, Standard Class generated most revenue, and completed journeys achieved a 92.3% on-time rate.

The project also shows why reliability needs more than one measure. On-time performance should be considered alongside completed journeys and cancellations, while route and ticket-type analysis can connect operational performance to revenue.

## [![Source documentation](https://img.shields.io/badge/Source-documentation-6f42c1)](#source-documentation)

- [Original Medium article](https://medium.com/@infolinkmuoki/uk-rail-journey-insights-analysing-journey-performance-revenue-and-reliability-with-power-bi-f24fb7c2e09d)
- [Dennis Muoki on Medium](https://medium.com/@infolinkmuoki)

The screenshots in `Images/` were downloaded from the image URLs embedded in the original article. See [`ATTRIBUTION.md`](ATTRIBUTION.md) for the exact source mapping.
