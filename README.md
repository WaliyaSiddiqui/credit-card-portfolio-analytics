# Credit Card Revenue, Risk & Customer Analysis

I built this project to look past surface-level credit card revenue and see what is actually driving growth and where the portfolio is leaking money. 

Using **MySQL** and **Power BI**, I connected customer profiles (`cust_detail`) with weekly transaction logs (`cc_detail`) on `Client_Num` and split the reporting into three distinct views: weekly risk/momentum, transaction drivers, and customer demographics.


## How the Data Is Structured
- **`cust_detail`**: Who the cardholder is age group, gender, education, occupation, income tier, dependents, state, and Customer Satisfaction Score (`CSS`).
- **`cc_detail`**: What happens on the card each week  card category (`Blue`, `Silver`, `Gold`, `Platinum`), payment mode (`Swipe`, `Chip`, `Online`), spend, interest earned, annual fees, 30-day activation flag (`Activation_30_Days`), and delinquency flag (`Delinquent_Acc`).
- **Weekly Updates**: Structured incremental append tables (`cust_add` and `cc_add`) to handle new weekly data drops without rebuilding the model.


## What I Actually Found in the Numbers

### 1. Almost Half of Issued Cards Sit Unused (`42.54%`)
- **57.46%** of cards are activated within 30 days (`1`), while **42.54%** were not activated within the first 30 days (`0`). 
- Instead of spending more money acquiring new users, converting even a small slice of those unactivated accounts is immediate upside.

### 2. Blue Card Carries the Entire Portfolio (`~83.5%` of Revenue)
- Out of **$56.5M** in the card-category breakdown (**$57M** overall revenue KPI), **Blue Card** brings in **$47.19M** ($37.84M in spend and $6.61M in interest), dwarfing Silver ($5.66M), Gold ($2.53M), and Platinum ($1.14M).
- The portfolio is heavily volume-driven rather than luxury-driven, making Blue-to-Silver upgrade offers a clear opportunity.

### 3. Sharp Year-End Whiplash in Weekly Revenue
- Tracking Week-over-Week (`WeekoverWeek_Revenue`) revealed a **-12.8%** drop in Week 52 ($1.07M down to $933K), followed immediately by a **+28.8%** jump in Week 53 ($1.20M) showing late year settlement/spending swings that quarterly averages completely hide.

### 4. Payment Mode Changes Who the Customer Is
- Overall, **Swipe** leads volume (**72K** transactions vs. **22K** Chip and **8K** Online), and **Female** clients make up **58.17%** of the base.
- Filtering the Customer view down to **Chip** transactions shifts the profile: revenue sits at **$17M** ($2M interest), gender flips slightly to **50.75% Male / 49.25% Female**, and spending clusters around **Married** cardholders, **40–50** age groups, **Graduates**, and households with **2–3 dependents**.

### 5. Overall Delinquency (`6.06%`), Average Satisfaction (`3.12`)
- Overall account delinquency is **6.06%** (`93.94%` on time). **Self-employed** accounts make up the largest share of the base (**25.53%**) and carry **1.66%** of total delinquency, while **Businessmen** generate the highest revenue (**$18M** overall / **$7.55M** on Chip) with relatively low delinquency (**0.99%**).
- Average **CSS** sits at **3.12 / 5**, pointing to room for better onboarding and support.


## Report Pages
1. **Risk & Weekly Momentum**: Week-over-week revenue comparison (`week_num2`), weekly transaction curve, card category revenue, 30-day activation split, and delinquency by occupation.
2. **Credit Card Transaction Report**: Top KPIs (`$57M` Revenue, `$46M` Transaction Amount, `$8M` Interest, `667K` Clients), card-tier table, Q1–Q4 revenue & transaction combo trend, expense categories (`Bills` leading at `$14M`), education, occupation, and payment modes.
3. **Credit Card Customer Report**: Demographic and satisfaction breakdown (`$17M` Revenue, `185M` Income, `$2M` Interest, `3.12` CSS on the Chip view), occupation table, weekly revenue by gender, top states (`NY`, `TX`, `CA`, `FL`, `NJ`), age, education, marital status, and dependents.



## Repo Structure
- `/sql` — MySQL table setup, join logic, and incremental load checks (`cc_add`, `cust_add`)
- `/dashboard` — Power BI `https://github.com/WaliyaSiddiqui/credit-card-portfolio-analytics/blob/main/credit-card-portfolio-analytics/credit-card-portfolio-analytics%20dashboard.pdf.pbix` file
- `/images` — High-resolution exports of all three report pages
