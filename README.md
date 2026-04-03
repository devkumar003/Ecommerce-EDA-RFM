# E-commerce Customer Behavior Analysis & Segmentation Using RFM

## Project Overview
This project analyzes online retail transactional data to uncover customer purchasing patterns, top-selling products, and customer segments using **RFM (Recency, Frequency, Monetary) analysis**. Insights help drive marketing campaigns and improve customer retention.

---

## Dataset
**Source:** [Kaggle – Online Retail Dataset](https://www.kaggle.com/datasets/carrie1/ecommerce-data)  
**Columns:** InvoiceNo, StockCode, Description, Quantity, InvoiceDate, UnitPrice, CustomerID, Country

---

## Project Workflow

### 1. Data Understanding
- Explored dataset structure, missing values, and anomalies

### 2. Data Cleaning
- Removed missing CustomerID
- Dropped duplicates
- Filtered negative/zero Quantity and UnitPrice
- Converted `InvoiceDate` to datetime
- Created `TotalPrice = Quantity × UnitPrice`

### 3. Exploratory Data Analysis (EDA)
- Top 10 products by quantity & revenue
- Revenue by country
- Monthly sales trend
- Top customers
- Quantity vs TotalPrice scatterplot
- Top 10 Countries by Number of Customers
- Correlation heatmap

**Insights:**  
- Revenue concentrated in a few products and customers  
- Seasonal sales trends observed  
- High-value customers identified  

### 4. RFM Analysis
- Calculated Recency, Frequency, and Monetary values per customer
- Assigned R, F, M quartile scores
- Created combined RFM score
- Segmented customers: Best Customers, Loyal, Frequent, Big Spenders, Others

**Insights:**  
- Best customers contribute most to revenue  
- Loyal customers buy regularly  
- Big spenders are rare but highly valuable

---

## Tools & Technologies
- Python (Pandas, NumPy, Matplotlib, Seaborn)  
- Jupyter Notebook  
- Optional: Power BI for interactive dashboards  

---

## How to Run
1. Clone the repository:
   ```bash
   git clone <your-repo-link>

2. Install dependencies:
    pip install -r requirements.txt

3. Open notebooks/Ecommerce_EDA_RFM ipynb and run all cells.


Author

Devkumar Rajole
Aspiring Data Analyst | Python & Power BI Enthusiast