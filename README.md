# SaaS Subscription & Recurring Revenue Analysis

Data cleaning, modeling, and executive dashboard project built in **Microsoft Excel** and **Power Query** from a raw dataset of **15,000 subscription records**[cite: 7].

## Executive Dashboard

[Executive Dashboard](https://github.com/DanielaVPereira/Analise-Subscricoes-Excel/blob/main/Dashboard%20Executivo.png)

## Key Performance Indicators (KPIs)

* **MRR (Monthly Recurring Revenue):** €937,572.05
* **Average Ticket (Active Customers):** €76.05
* **Churn Rate:** 15.84%[cite: 7]

## Project Workflow

1. **Data Cleaning & Transformation (Power Query):** Removed duplicate records (reducing 15,000 raw rows to 14,650 valid subscriptions), standardized text formatting, handled null values in the discount column, and converted data types[cite: 7].
2. **Data Enrichment (Excel):** Merged with a pricing lookup table via `VLOOKUP` (`PROCV`) to calculate net monthly revenue (`Valor_Final_Mensal`) and segmented customer tenure (`Fidelizado` vs. `Recente`) using logical `IF` (`SE`) formulas[cite: 7].
3. **Visualization & Dynamic Analysis:** Built pivot tables, performance charts by **Country**, **Plan**, and **Acquisition Channel**, and interactive **Slicers** for executive exploration[cite: 7].

## Key Business Insights

* **Portugal** and **Spain** account for the largest share of monthly recurring revenue[cite: 7, 8].
* The **Enterprise** plan represents nearly half of total MRR, despite having a lower subscription volume than the *Starter* plan[cite: 7, 8].
* The **Organic** channel leads recurring revenue generation, followed closely by **Google Ads**[cite: 8].
