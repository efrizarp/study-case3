# 🛒 Olist E Commerce: Customer Retention Analysis

## 📌 Project Overview
This project analyzes customer retention patterns, delivery performance, and shipping cost burden using the Brazilian E Commerce Public Dataset by Olist. The objective is to understand why repeat purchases remain low and translate findings into practical business recommendations.

**Interactive Dashboard:** [View Tableau Public Story](https://public.tableau.com/app/profile/efriza.putra/viz/TableauAssignment_17979550519600/Story1)  
**Data Cleaning Notebook:** [View Google Colab Notebook](https://colab.research.google.com/drive/1IxsLhoI-YrrTekB_sCHCES-mPXPuJ7oc?usp=sharing)

---

## 📊 Dashboard Preview
![Olist Customer Retention Dashboard](dashboard/olist_dashboard_preview.png)

---

## 🎯 Key Metrics (Jan 2017 to Oct 2018)
* **Total Orders:** 97,688
* **Total Customers:** 94,437
* **Repeat Customer Rate:** 3.09% (One Time Customers: 96.91%)
* **Average Estimated Delivery:** 23.7 days
* **Average Actual Delivery:** 12.5 days
* **Freight to Price Ratio:** 22.5%

---

## 🛠️ Tools & Workflow
### 1. Data Understanding & Cleaning (Python, Google Colab)
Explored and cleaned four relational tables from the Olist dataset:
* **Orders (`df_orders`, 97,688 rows):** Verified zero duplicates and retained missing timestamps tied to non delivered statuses (`canceled`, `unavailable`, `shipped`). Standardized `product` category names from underscore format to Title Case. Engineered `actual_delivery_days`, `estimated_delivery_days`, and `is_late`.
* **Order Payments (`df_payments`, 103,056 rows):** Verified zero missing values and zero duplicates across four payment types (`Credit Card`, `Boleto`, `Voucher`, `Debit Card`). Kept the table separate to avoid revenue duplication in Tableau Relationships. Engineered `freight_ratio_pct` and `is_freight_higher`.
* **Customers (`df_customers`, 99,441 rows):** Standardized `customer_city` and `customer_state`. Retained 278 missing geolocation rows since city and state remained complete. Mapped unique order counts by `customer_unique_id` to engineer `total_orders` and `customer_type` (`One Time` vs `Repeat`).
* **Sellers (`df_sellers`, 3,088 rows):** Verified zero missing values and zero duplicates. Standardized `seller_city` and `seller_state` for consistency.

Exported all four cleaned datasets (`orders_clean.csv`, `payments_clean.csv`, `customers_clean.csv`, `sellers_clean.csv`) for visualization.

### 2. Data Visualization & Storytelling (Tableau Public)
Built an interactive dashboard featuring KPI cards, filters (`Customer State`, `Customer Type`, `Order Purchase Timestamp`), and four core charts compiled into a 5 slide Tableau Story:
1. **Customer Retention Proportion** (Donut Chart)
2. **Estimated Vs Actual Delivery** (Monthly Comparison Bar Chart)
3. **Top 10 Product Categories** (Order Volume & Repeat Customer Rate)
4. **Product Price Vs Freight Value** (Scatter Plot highlighting orders where freight exceeds product price)

---

## 💡 Key Insights
* **Low Repeat Purchase Rate:** Only **3.09%** of customers made more than one purchase, meaning **96.91%** of orders came from one time buyers. Improving retention is the single largest growth lever available.
* **Conservative Delivery Estimates:** Actual delivery averages **12.5 days**, which is roughly **11.2 days faster** than the average estimated delivery of **23.7 days**. While beating expectations avoids late complaints, overly pessimistic estimates at checkout can deter hesitant buyers from converting or returning.
* **Category Retention Leaders:** Top volume categories include **Cama Mesa Banho** (9,391 orders), **Beleza Saude** (8,831), and **Esporte Lazer** (7,733). Some categories demonstrate stronger repeat rates than others, making them ideal entry points for cross selling and loyalty campaigns.
* **Heavy Freight Burden on Low Priced Items:** With an overall **22.5% freight to price ratio**, many lower priced items carry shipping fees that approach or exceed the product price itself (highlighted in orange on the scatter plot), creating friction for repeat orders.

---

## 🚀 Recommendations
1. **Launch Post Purchase Retention Campaigns:** Target first time buyers from top volume categories (*Cama Mesa Banho*, *Beleza Saude*, *Esporte Lazer*) with personalized vouchers and replenishment reminders after delivery is completed.
2. **Tighten Estimated Delivery Buffers:** Calibrate checkout delivery estimates closer to historical actual delivery performance (~12.5 days) so customers feel confident about faster arrival times while maintaining high SLA reliability.
3. **Introduce Free Shipping Thresholds & Bundling:** Encourage larger basket sizes and reduce the perceived burden of high freight ratios on lower priced goods through minimum spend free shipping promos or product bundles.

---

## 📂 Repository Structure
```text
study-case3/
├── data/
│   ├── orders_clean.csv
│   ├── payments_clean.csv
│   ├── customers_clean.csv
│   └── sellers_clean.csv
├── notebooks/
│   └── Case_Study_Brazilian_e_Commerce.ipynb
├── dashboard/
│   └── olist_dashboard_preview.png
└── README.md
```

---
## 🤝 Let's Connect
Thank you for reading this case study! I am always open to discussing data analytics, business insights, or potential collaboration opportunities. Feel free to reach out through any of the channels below:

* **Email:** efrizarachima@gmail.com
* **LinkedIn:** [Efriza Rachima Putra](https://www.linkedin.com/in/efrizarp)
* **Tableau Public:** [Efriza Putra](https://public.tableau.com/app/profile/efriza.putra/vizzes)
* **GitHub:** [efrizarp](https://github.com/efrizarp)
