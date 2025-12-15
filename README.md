# CustomerShoppingBehaviorAnalytics
E-commerce customer behavior analysis using SQL, Python, and Power BI.
# 📊 Customer Behavior Dashboard  
**Power BI | SQL | Python**

## 📌 Project Overview
This project analyzes customer purchasing behavior using transactional data.  
The goal is to understand **sales patterns, customer demographics, category performance, and subscription impact** through an interactive Power BI dashboard.

The complete data pipeline includes:
- **SQL** for data extraction and transformation
- **Python** for preprocessing and feature engineering
- **Power BI** for visualization and dashboard creation

---

## 🛠️ Tools & Technologies Used

### 🔹 SQL
- Data extraction from relational database
- Filtering, grouping, and aggregations
- Creation of clean analytical tables

### 🔹 Python
- Data cleaning and preprocessing
- Handling missing values
- Feature engineering (Age Groups, Revenue calculations)
- Exporting processed data for Power BI

Libraries used:
- `pandas`
- `numpy`

### 🔹 Power BI
- Interactive dashboard design
- DAX measures for KPIs
- Slicers and filters for dynamic analysis
- Visual storytelling

---

## 📈 Dashboard KPIs

| Metric | Value |
|------|------|
| **Total Customers** | 1.248K |
| **Average Purchase Amount** | $60.25 |
| **Average Review Rating** | 3.7 |

---

## 📊 Key Visualizations

### 1️⃣ Customer Subscription Overview
- Donut chart showing subscription status
- Helps analyze customer retention and loyalty

### 2️⃣ Purchase Amount by Category
- Column chart comparing total purchase value
- Categories analyzed:
  - Clothing
  - Accessories
  - Footwear
  - Outerwear

### 3️⃣ Sales by Category
- Horizontal bar chart
- Identifies top-performing product categories

### 4️⃣ Revenue by Age Group
- Revenue contribution from:
  - Young Adult
  - Adult
  - Middle-aged
  - Senior

### 5️⃣ Sales by Age Group
- Sales volume comparison across age groups
- Highlights primary customer segments

---

## 🎛️ Dashboard Filters (Slicers)

- **Gender** (Male / Female)
- **Subscription Status**
- **Product Category**
- **Shipping Type**
  - Standard
  - Express
  - Free Shipping
  - Next Day Air
  - Store Pickup

All visuals update dynamically based on selected filters.

---

## 📂 Data Pipeline Flow

```text
Database (SQL)
      ↓
Data Cleaning & Processing (Python)
      ↓
Processed Dataset
      ↓
Power BI Dashboard
