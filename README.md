
# **Mobile Sales Dashboard – Power BI Project**

This project provides an end-to-end analysis of mobile sales performance using **Power BI only**.
All data cleaning, transformation, modeling, DAX calculations, and dashboard design were completed entirely inside Power BI (Power Query + Data Model + DAX + Visualizations).

---

## **Project Overview**

The aim of this project is to understand mobile phone sales performance across different brands, models, regions, and months by building a fully interactive Power BI dashboard with:

* Sales KPIs
* Monthly trends
* Brand and model comparisons
* MTD (Month-to-Date) & YoY (Same Period Last Year) calculations
* Region and store-level insights

Power BI serves as the single tool for the complete workflow.

---

## **Tools Used**

Only one tool was used in the entire project:

### ✔ **Microsoft Power BI Desktop**

* Power Query (Data Cleaning)
* Data Modeling
* DAX (Time Intelligence & KPIs)
* Dashboard Creation
* Edit Interactions
* Power BI Service Publishing (Optional)

---

# **Dataset**

### **1. Initial Dataset**

File: **Mobile Sales Data.xlsx**
Imported directly into Power BI.

Contains fields like:

* Date
* Region / City
* Store
* Brand
* Model
* Quantity
* Unit Price
* Discount
* Net Sales
* Cost
* Profit / Margin

### **2. Final Table**

File: **final.xlsx**
This table represents the cleaned and transformed version of the raw dataset, prepared entirely through Power Query.

---

# **Project Workflow (Power BI Only)**

## **1. Data Import**

* Imported the raw Excel file using **Get Data → Excel**.
* Loaded the data into Power Query for transformation.

---

## **2. Data Cleaning (Power Query)**

All cleaning performed inside Power Query:

* Removed duplicates
* Corrected data types
* Handled missing values
* Standardized brand/model names
* Removed invalid or zero-value quantities
* Created cleaned and formatted final table
* Added necessary calculated columns (Net Sales, Margin, etc.)

---

## **3. Created a Custom Calendar Table**

* Built a dedicated Calendar table using Power BI’s **New Table** option.
* Added Year, Month, Quarter, Month Name, Month Index, WeekDay, etc.
* Marked the Calendar table as the official **Date Table**.

---

## **4. Data Modeling**

Using Power BI’s **Model View**:

* Connected **Final Sales Table** to the **Calendar Table** via the Date field.
* Ensured a clean **Star Schema** with one-to-many relationships.
* Verified filter direction for accurate cross-filtering.

---

## **5. Developed All DAX Measures**

All KPIs were built using DAX, including:

### **Basic KPIs**

* Total Sales
* Total Quantity
* Total Discount
* Net Sales
* Gross Margin
* Gross Margin %
* Average Selling Price (ASP)

### **Time Intelligence Measures**

* **MTD Sales**
* **QTD Sales**
* **YTD Sales**
* **MTD Margin**, **MTD Quantity**
* **Same Period Last Year (YoY)**
* YoY Growth %

These DAX measures power all visuals in the dashboard.

---

## **6. Dashboard Design**

Created 3 fully interactive report pages:

### **Page 1 – Mobile Sales Overview**

* Total Sales, Qty, Margin KPIs
* Brand-wise and Model-wise performance
* Monthly trend line
* Region/City map visual
* Customer ratings visual
* Payment method analysis
* Slicers for Date, Brand, Model, Region

---

### **Page 2 – MTD (Month-to-Date) Report**

* MTD Sales KPIs
* MTD daily performance
* Current month brand ranking
* MTD growth comparison
* Interactive slicers for better period analysis

---

### **Page 3 – YoY (Same Period Last Year)**

* Current Year vs Last Year sales
* YoY variance & % growth
* Brand-wise YoY chart
* Region-wise YoY chart

---

## **7. Edit Interactions**

All interactions between visuals were customized:

* Some visuals filter each other
* Some visuals ignore filters
* Slicers are connected only to relevant visuals
* This ensures accurate and controlled user exploration

---

# **Key Insights (from Dashboard)**

* Samsung, Apple, and OnePlus are the top-performing brands.
* Mid-to-premium price phones generate the highest revenue.
* Cities like **Mumbai, Chennai, Delhi** drive maximum sales.
* Digital payments (UPI, Card, EMI) dominate over cash.
* Sales peak in March and July.
* YoY trends show strong growth across major brands.

---

# **How to Use**

1. Download the PBIX file
2. Open in Power BI Desktop
3. Use slicers to interact with the dashboard
4. Explore Overview, MTD, and YoY pages

---

# **Future Enhancements**

* Sales Forecast using ARIMA, SARIMA, LSTM, Prophet 

---

