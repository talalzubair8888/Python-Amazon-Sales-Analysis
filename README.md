# Python-Amazon-Sales-Analysis
This project details the end-to-end exploratory data analysis (EDA) of an Amazon e-commerce sales report (`Amazon Sale Report.csv`) using Python, Pandas, NumPy, Matplotlib, and Seaborn. Starting from **128,976 raw order records** across **21 columns** (March 31, 2022 – June 29, 2022), the dataset was cleaned, standardized, and analyzed to uncover product category demand, garment size preferences, courier fulfillment performance, B2B vs. B2C customer segmentation, and top-performing regional markets. The analysis equips e-commerce operations, inventory planners, and growth teams with actionable insights to optimize stock allocation and fulfillment workflows.

Insights and recommendations are provided on the following key areas:

* Category 1: Product Category & Garment Size Demand
* Category 2: Order Fulfillment & Courier Status Breakdown
* Category 3: Customer Segmentation (B2B vs. B2C Retail)
* Category 4: Regional & Geographic Sales Distribution

The dataset was cleaned and analyzed in Jupyter Notebook (`notebooks/Amazon_Sales_Analysis.ipynb`) using Python (`Pandas`, `NumPy`, `Matplotlib`, and `Seaborn`) to produce statistical summaries and data visualizations.

## Dataset Description
The analysis centers on the `Amazon Sale Report.csv` dataset (`128,976` initial records and `21` attributes), which was preprocessed down to **37,514 complete, non-null records** across **19 analytical columns** after dropping empty fields (`New`, `PendingS`), removing rows with missing values (`7,800` missing `Amount`/`currency`, `35` missing shipping address details, `89,713` missing `fulfilled-by`), and casting `Date` to `datetime64` and `ship-postal-code` to `int32`.

### Key Fields & Attributes
* **Order & Timeline Details:** `Order ID` (`34,664` unique orders in the cleaned subset), `Date` (`2022-03-31` to `2022-06-29`), `Status` (`Shipped`, `Shipped - Delivered to Buyer`, `Cancelled`, etc.), and `Courier Status` (`Shipped`, `On the Way`, `Unshipped`, `Cancelled`).
* **Product & Inventory Attributes:** `Category` (`T-shirt`, `Shirt`, `Blazzer`, `Trousers`, `Perfume`, `Socks`, `Shoes`, `Wallet`, `Watch`), `Size` (`XS` through `6XL` and `Free`), and `Qty` (`0` to `5` units per line item).
* **Financial & Channel Metrics:** `Amount` (`INR`, ranging from `₹0` to `₹5,495` with a mean of `₹646.55`), `Sales Channel` (`Amazon.in`), `Fulfilment` (`Amazon` vs. `Merchant`), `ship-service-level` (`Expedited` vs. `Standard`), `fulfilled-by` (`Easy Ship`), and `B2B` (`True` vs. `False`).
* **Geographic Attributes:** `ship-city` (`4,698` unique cities), `ship-state` (`58` unique state entries), `ship-postal-code`, and `ship-country` (`IN`).

### Summary Statistics (Cleaned Subset: `37,514` Records)
* **Order Amount (`INR`):** Mean **`₹646.55`**, Median (50%) **`₹629.00`**, Interquartile Range **`₹458.00 – ₹771.00`**, Max **`₹5,495.00`**.
* **Order Quantity (`Qty`):** Mean **`0.87` units/order**, Median **`1.0` unit**, Max **`5.0` units**.
* **Top Categories & Regions:** `T-shirt` (`14,062` cleaned records), `M` size (`6,892` cleaned records; `5,978` total units), `Bengaluru` (`2,839` orders), and `Maharashtra` (`6,236` orders).

![Product Category Distribution](visuals/01_category_distribution.png)

## Executive Summary

### Overview of Findings
Exploratory analysis across the Amazon sales dataset revealed strong concentration in casual apparel, individual retail consumers, and major metropolitan states:

* **T-Shirts & Shirts Dominate Product Demand:** Across the full dataset, **T-shirts (~50,000+ orders)** and **Shirts (~49,800 orders)** overwhelmingly lead unit volume, followed by **Blazzers (~15,500)** and **Trousers (~10,600)**, while accessories (`Perfume`, `Wallet`, `Socks`, `Shoes`, `Watch`) account for a minor share.
* **Medium (`M`) and Large (`L`) Are the Top-Selling Sizes:** Size **`M`** leads all apparel sizes with **5,978 units** sold in the cleaned dataset (and **20,000+ units** across the full dataset), closely followed by **`L` (`5,875` units)**, **`XL` (`5,543` units)**, and **`XXL` (`4,518` units)**.
* **99.3% B2C Retail Customer Base:** Business-to-Consumer (**B2C / `B2B = False`**) shoppers represent **99.3%** of all transactions, while **B2B** buyers make up just **0.7%**.
* **Amazon Fulfillment Powers Nearly 70% of Orders:** **Amazon (`69.6%`)** fulfills the vast majority of orders compared to **Merchant (`30.4%`)** fulfillment, with most courier shipments successfully reaching `Shipped` (`~78,000`) or `Shipped - Delivered to Buyer` (`~29,000`) status.
* **Maharashtra & Karnataka Lead Regional Sales:** **Maharashtra** (`~22,200+` total orders; `6,236` in the cleaned subset) and **Karnataka** (`~17,300+` total orders) generate the highest regional order volume, followed by **Tamil Nadu**, **Telangana**, and **Uttar Pradesh**.

### Insights Deep Dive

**Category 1: Product Category & Garment Size Demand**
* **Core Apparel Concentration:** Casual upper-wear (`T-shirt` and `Shirt`) accounts for over **75%** of total catalog demand, whereas non-sized accessories (`Perfume`, `Wallet`, `Watch`, `Shoes`) represent `Free` size items with minimal order volume.
* **Size-Category Availability Mapping:** Scatter plot mapping of `Category` vs. `Size` confirms full size runs (`S` to `6XL`) for `T-shirt` and `Shirt`, core sizes (`S` to `3XL`) for `Blazzer`, `Trousers`, and `Socks`, and `Free` sizing exclusively for `Perfume`, `Shoes`, `Wallet`, and `Watch`.

![Size Order Frequency Histogram](visuals/10_size_histogram.png)
![Garment Size by Total Quantity](visuals/07_size_by_quantity.png)
![Category vs Size Scatter Plot](visuals/04_category_vs_size_scatter.png)

**Category 2: Order Fulfillment & Courier Status Breakdown**
* **High Shipping Completion:** Grouped count analysis of `Courier Status` by `Status` shows that the overwhelming majority of orders fall under `Shipped` (`31,859` in the cleaned subset; `28,741` confirmed `Shipped - Delivered to Buyer`).
* **Cancellation Leakage:** `Cancelled` orders appear across `On the Way` (`~6,800`), `Cancelled` (`~6,000`), and `Unshipped` (`~5,800`) courier states, highlighting pre-delivery drop-offs that directly impact realized revenue.

![Courier Status Breakdown](visuals/09_courier_status_wide.png)

**Category 3: Customer Segmentation (B2B vs. B2C Retail)**
* **Retail-First Marketplace:** With **99.3%** non-B2B transactions, pricing, promotional bundles, and sizing inventory are heavily driven by individual end-consumers rather than wholesale corporate buyers.
* **Fulfillment Split:** **Amazon (`69.6%`)** handles more than double the order volume of **Merchant (`30.4%`)** channels, reflecting strong reliance on Amazon's logistics network for expedited and standard delivery.

![B2B vs B2C Customer Split](visuals/02_b2b_pie_counts.png)
![Fulfilment Channel Split](visuals/03_fulfilment_donut.png)

**Category 4: Regional & Geographic Sales Distribution**
* **Top 10 States Drive National Volume:** **Maharashtra**, **Karnataka**, **Tamil Nadu**, **Telangana**, **Uttar Pradesh**, **Delhi**, **Kerala**, **West Bengal**, **Andhra Pradesh**, and **Gujarat** account for the vast majority of shipments, led at the city level by **Bengaluru** (`2,839` cleaned orders).
* **State Name Standardization Opportunity:** Inspection of all `58` unique `ship-state` entries revealed duplicate casing/spelling variants (e.g., `DELHI` vs. `Delhi`, `Odisha` vs. `orissa`, `RAJASTHAN` vs. `rajsthan`), presenting an immediate data-hygiene improvement for future reporting pipelines.

![All States Distribution](visuals/05_all_states_distribution.png)
![Top 10 States Distribution](visuals/06_top_10_states.png)

### Recommendations

Based on these insights, the following recommendations are put forth:

* **Prioritize `M`, `L`, and `XL` Inventory for T-Shirts & Shirts:** Allocate primary warehouse safety stock to sizes **`M` (`5,978` units)**, **`L` (`5,875` units)**, and **`XL` (`5,543` units)** across `T-shirt` and `Shirt` SKUs to prevent stockouts on highest-velocity items.
* **Regional Warehouse Pre-Positioning:** Pre-stock top-selling apparel SKUs in fulfillment centers serving **Maharashtra**, **Karnataka**, **Tamil Nadu**, **Telangana**, and **Uttar Pradesh** (especially **Bengaluru** and **Mumbai**) to shorten delivery times and lower `On the Way` cancellations.
* **Standardize Geographic Text Fields in ETL Pipelines:** Apply `.str.upper().str.strip()` and fuzzy state-name mapping on `ship-state` and `ship-city` during ingestion to merge duplicate labels (such as `Delhi`/`DELHI` and `Orissa`/`ODISHA`) for accurate regional aggregation.
* **Targeted B2C Multi-Unit Bundling:** Since **99.3%** of buyers are retail consumers averaging **`0.87` units/order** (`₹646.55` mean spend), introduce "Buy 2, Save 10%" T-shirt/shirt combo offers to lift average order quantity above `1.0`.

### Assumptions

* Data accuracy and currency consistency (`INR`) from `Amazon Sale Report.csv` are assumed post-cleaning.
* Dropping rows with missing `fulfilled-by` and `Amount` values reduced the working DataFrame from `128,976` to `37,514` rows (which filtered the cleaned subset exclusively to `Merchant` / `Easy Ship` orders), whereas full-dataset plots (`128,976` rows) reflect both `Amazon` (`69.6%`) and `Merchant` (`30.4%`) fulfillment.
* The analysis covers historical order records from **March 31, 2022 to June 29, 2022** without external marketing spend, return-reason, or profit-margin data.
