# BlueMart Retail Sales & Profitability Analysis (2021–2025)

An end-to-end retail exploratory data analysis (EDA) and business intelligence project evaluating **58 months** of BlueMart sales and profitability data (**Jan 2021 – Oct 2025**) across **641,798 cleaned sales records**, **50 stores**, **200 SKUs**, **3 cities**, and **5 sales channels**.

---

## Executive Summary

* **Total Revenue:** `$73.21M` (`$73,209,782.99`) across 58 months (`$1.26M` monthly average)
* **Total Profit:** `$21.10M` (`$21,097,410.56`) with an overall profit margin of **28.82%**
* **Primary Category Driver:** **Electronics** generates `$40.79M` in sales (**55.7%**) and `$11.85M` in profit (**56.2%**)
* **Top Market & Channels:** **Dubai** accounts for **56.1%** (`$41.04M`) of revenue; owned digital channels (**Website** + **MobileApp**) combine for **45.6%** (`$33.40M`), outpacing physical **Stores** (**41.3%**, `$30.23M`)
* **Profitability Watchout:** Identified **8 high-sales, low-margin SKUs** (`$1.97M` combined sales, **21.9%** average margin) led by `Grocery_Rice_1121` (**14.4%** margin)

---

## Jupyter Notebook Analysis Questions & Findings

### 1. How has monthly sales trended from January 2021 to October 2025, and what seasonal patterns exist?
* BlueMart generated **$73.21M** across 58 months (averaging **$1.26M/month**) with a clear annual rhythm rather than random drift.
* Revenue consistently peaks in **January–February** (reaching a record high of **$2.19M** in `2024-01`) and **July–August**, while dipping during **September–October** (lowest at **$722.73K** in `2023-09`).

### 2. Which product categories generate the highest sales and profit?

![Top_categories](top_categories.PNG)
* **Electronics** leads by a wide margin with **$40.79M** in sales (**55.7%**) and **$11.85M** in profit (**56.2%**).
* **Household** (**$8.19M** sales / **$2.36M** profit) and **Personal Care** (**$8.18M** sales / **$2.12M** profit) rank second and third.
* Together, the top three categories drive **78.1%** of total sales and **77.4%** of total profit, while **Snacks** (**30.1%**), **Beverages** (**29.9%**), and **Grocery** (**29.8%**) post strong margin percentages.

### 3. Which subcategories lead in sales and profit across the portfolio?

![Top Products](Top_profitable_products.PNG)

* **Batteries** (**$12.53M** sales / **$3.96M** profit, **31.6%** margin) and **Cables** (**$11.49M** sales / **$3.39M** profit, **29.5%** margin) are the top subcategories, followed by **Chargers** (**$9.23M** sales / **$2.31M** profit) and **Mobile Accessories** (**$7.54M** sales / **$2.18M** profit).
* Across the top 10 subcategories (`$54.21M` sales / `$15.57M` profit), the top four tech subcategories account for **75.2%** of sales and **76.1%** of profit.
* **Canned Goods** (**32.7%**) and **Detergent** (**32.1%**) show the highest margin percentages, whereas **Skincare** sits lower at **22.8%**.

### 4. How is sales performance distributed across cities?

![Regional Analysis](regional_analysis.PNG)

* **Dubai** is the primary market with **$41.04M** (**56.1%** of total sales), more than double **Abu Dhabi** at **$20.49M** (**28.0%**), while **Sharjah** contributes **$11.68M** (**15.9%**).
* **Dubai** and **Abu Dhabi** together generate **84.1%** of BlueMart's total sales.

### 5. How do sales channels compare (physical stores vs. direct digital vs. marketplaces)?

![Sales by Channel](Sales_by_channel.PNG)

* **Store** is the single largest channel at **$30.23M** (**41.3%**).
* Owned digital channels—**Website** (**$20.30M**, **27.7%**) and **MobileApp** (**$13.10M**, **17.9%**)—combine for **$33.40M** (**45.6%**), surpassing individual physical stores.
* Third-party marketplaces add **$9.58M** (**13.1%**), led by **Amazon.ae** (**$6.47M**, **8.8%**) and **Noon** (**$3.11M**, **4.3%**).

### 6. Which SKUs have high sales volume but relatively low profit?

![Products with high sales but low profit](high_sales_low_profit.PNG)

Eight high-volume SKUs (`$1.97M` total sales, `$423.97K` total profit, **21.9%** average margin) warrant margin review:
* `Household_Paper Products_1028`: **$321.56K** sales | **$58.35K** profit (**18.1%** margin)
* `Personal Care_Soap_1156`: **$279.94K** sales | **$53.77K** profit (**19.2%** margin)
* `Grocery_Rice_1121`: **$252.18K** sales | **$36.24K** profit (**14.4%** margin — sharpest margin drag)
* `Grocery_Pasta_1196`: **$240.53K** sales | **$56.56K** profit (**23.5%** margin)
* `Household_Cleaning Supplies_1179`: **$225.47K** sales | **$59.05K** profit (**26.2%** margin)
* `Grocery_Canned Goods_1029`: **$221.39K** sales | **$53.30K** profit (**24.1%** margin)
* `Dairy_Cream_1015`: **$216.99K** sales | **$53.02K** profit (**24.4%** margin)
* `Grocery_Spices_1128`: **$210.57K** sales | **$53.69K** profit (**25.5%** margin)

---

## Strategic Recommendations

1. **Seasonal Inventory & Promotion Planning:** Build inventory buffers ahead of **Jan–Feb** and **Jul–Aug** peak demand, and deploy targeted promotions or bundle offers during **Sep–Oct** troughs.
2. **Protect Core Category & Subcategory Stock:** Prioritize stock availability and merchandising for **Electronics**—especially **Batteries** and **Cables**—which drive over half of sales and profit.
3. **Prioritize Key Cities & Digital Growth:** Concentrate flagship stock and marketing spend in **Dubai** and **Abu Dhabi** (**84.1%** of sales) while scaling conversion on **Website** and **MobileApp**.
4. **Optimize Margin on High-Sales, Low-Profit SKUs:** Audit supplier pricing, promotional discounting, and pack economics on **Rice**, **Paper Products**, and **Soap**.

---

ide.png
└── README.md
