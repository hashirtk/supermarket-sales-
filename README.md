
## Supermarket Sales Analysis
##  Dataset Description

| Column Name | Description |
|--------------|-------------|
| **Invoice ID** | Unique identifier for each transaction |
| **Branch / City** | Location of the supermarket branch |
| **Customer Type** | Membership status (Member / Normal) |
| **Gender** | Male or Female |
| **Product Line** | Category of product purchased |
| **Unit Price** | Cost per product |
| **Quantity** | Number of items purchased |
| **Tax (5%)** | VAT or GST applied |
| **Total** | Total amount after tax |
| **Date / Time** | Transaction timestamp |
| **Payment Method** | Cash / Card / E-wallet |
| **Gross Income** | Profit earned per transaction |

---

## 🧹 Data Cleaning Process

Steps taken before analysis:
1. Loaded raw CSV data into Pandas DataFrame.  
2. Checked dataset structure using `.info()` and `.describe()`.  
3. Handled missing values and removed duplicate entries.  
4. Renamed columns for uniform naming.  
5. Converted date columns into proper `datetime` format.  
6. Created `Month` and `Day` columns for time-based analysis.  
7. Aggregated data by **Region**, **Product Line**, and **Segment**.

---

## 📊 Data Analysis and Visualization (In Order of Notebook Execution)

### 1️⃣ Category-wise Sales Comparison
Compares total sales across various **product categories** using a Seaborn bar chart.  
This helps identify which product lines generate the most revenue.  

![Category Sales](images/sales_by_category.png)

### 2️⃣ Region-wise Sales Analysis
Displays total sales by **region or branch**, showing which locations perform best.  
Useful for understanding geographical trends and branch performance.  

![Region Sales](images/sales_by_region.png)

### 3️⃣ Monthly Sales Trend
A line chart showing **sales trends over different months**.  
Reveals peak months, seasonal fluctuations, and consistent growth patterns.  

![Monthly Sales Trend](images/monthly_sales.png)

### 4️⃣ Customer Segment Distribution
A pie chart representing the contribution of each **customer segment** (e.g., Consumer, Corporate, Home Office).  
Helps determine the most profitable customer groups.  

![Segment Sales Pie](images/distribution_by_customers.png)

### 5️⃣ Top 10 Products by Sales
Displays the top 10 best-selling products using a horizontal bar chart.  
This identifies high-demand items and helps guide stock and marketing strategy.  

![Top Products](images/top_10_products.png)

---

## 💡 Key Insights

- 🧭 **Regional Variation:** Certain regions dominate total sales, suggesting location-specific opportunities.  
- 📈 **Monthly Patterns:** Sales increase steadily, peaking during holidays and festival seasons.  
- 👥 **Customer Segmentation:** The “Consumer” segment contributes the majority of total sales.  
- 🛍️ **Category Impact:** Specific product categories have significantly higher demand.  
- 💰 **Top Products:** A small subset of products drive a large portion of the company’s revenue.