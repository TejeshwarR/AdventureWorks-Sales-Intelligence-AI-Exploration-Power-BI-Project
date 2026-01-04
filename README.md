# 🚀 AdventureWorks Sales Intelligence & AI Exploration – Power BI Project

## 📌 Project Overview
This project is an **advanced Power BI Sales Intelligence dashboard** built on the **AdventureWorks dataset**, designed both for **business analysis** and as a **hands-on learning project** to explore advanced Power BI capabilities.

In addition to core analysis of **sales, profit, orders, and returns**, this project focuses heavily on:

- AI-powered visuals in Power BI *(Key Influencers, Q&A, Decomposition Tree)*
- Advanced navigation techniques *(multi-page navigation, drill-through, buttons, synced slicers)*
- Dynamic analysis using **parameter tables** and **metric selectors**

This makes the project both **business-relevant** and **skill-focused**, demonstrating modern, enterprise-grade Power BI proficiency.

---

## 📊 Dashboard Pages & Features

### 1️⃣ Executive Dashboard
<img width="1283" height="722" alt="image" src="https://github.com/user-attachments/assets/44acce6c-e393-4a5c-9223-c77210fd8811" />

- KPIs: **Revenue, Profit, Orders, Return Rate**
- Revenue trend over time
- Orders by category
- Top products with return percentage

### 2️⃣ Map View
<img width="1287" height="723" alt="image" src="https://github.com/user-attachments/assets/806a877e-d21a-46e7-bdd8-c1508ce1736d" />

- Global revenue distribution
- Region-level filtering *(Europe, North America, Pacific)*

### 3️⃣ Product Detail
<img width="1302" height="726" alt="image" src="https://github.com/user-attachments/assets/0ab3e17e-3940-4b7c-bae3-e7b146facb98" />

- Product-level performance
- What-if **price adjustment** impact on profit
- Metric selector *(Orders, Revenue, Profit, Returns)*

### 4️⃣ Customer Detail
<img width="1337" height="783" alt="image" src="https://github.com/user-attachments/assets/97991f43-297b-4a3e-ab07-e124b3c035ca" />

- Unique customers
- Revenue per customer trend
- Top 100 customers by revenue
- Customer segmentation by **income and occupation**

### 5️⃣ AI & Advanced Analytics Pages

#### 🔹 Q&A Visual 
<img width="1336" height="783" alt="image" src="https://github.com/user-attachments/assets/b6194b37-ecd2-417e-8110-0fa1247cf4bf" />

- Natural language queries (e.g., *“Revenue by category”*)
- Demonstrates conversational analytics

#### 🔹 Decomposition Tree
<img width="1287" height="781" alt="image" src="https://github.com/user-attachments/assets/e2639a85-7a06-4228-8a52-0f8232ffc028" />

- Breaks down **Return Rate** by product, category, and subcategory

#### 🔹 Key Influencers
<img width="1370" height="796" alt="image" src="https://github.com/user-attachments/assets/372b6c61-b068-4fac-9e55-0cabe2e4412f" />

- Identifies factors influencing:
  - Home ownership likelihood
  - Average retail price changes

---

## 🎯 Business & Learning Goals

### Business Goals
- Analyze **revenue, profit, orders, and return rate**
- Identify **top products, categories, and regions**
- Understand **customer contribution and behavior**
- Track performance **against targets**

### Learning Goals *(Key Highlight)*
- Explore **AI visuals** in Power BI for automated insights
- Implement **enterprise dashboard navigation patterns**
- Use **What-if parameters** for price adjustment simulations
- Build a **scalable star-schema semantic model**

---

## 🗄️ Data Source & Model

### 🔹 Dataset
- AdventureWorks sales dataset *(industry-standard sample data)*
- Structured into **multiple fact and dimension tables**

### 🔹 Data Model (Star Schema)
<img width="1267" height="710" alt="image" src="https://github.com/user-attachments/assets/cbc2e9a3-8a53-4079-8058-7b7f2b911aa5" />


#### Fact Tables
- **Sales Data** – order quantity, revenue, profit, order dates
- **Returns Data** – returned quantities and dates

#### Dimension Tables
- **Calendar Lookup** – date, month, week attributes
- **Product Lookup** – product name, price, cost, color
- **Product Categories / Subcategories** – hierarchical structure
- **Customer Lookup** – customer demographics
- **Territory Lookup** – region and geography

#### Supporting Tables
- **Measure Table** – centralized DAX measures
- **Product Metric Selection** – dynamic metric switching
- **Customer Metric Selection** – customer-focused analysis
- **Price Adjustment Percentage** – what-if parameter for price simulation

#### Model Benefits
- Clear filter propagation  
- Optimized performance  
- Full support for **AI visuals and advanced DAX**

---

## 🔄 Methodology
1. Designed a clean **star-schema data model**
2. Created reusable **DAX measures** in a dedicated Measure Table
3. Implemented **AI visuals** for automated insight discovery
4. Built **multi-page navigation** using buttons and drill-through
5. Validated metrics and business logic

---

## 📈 Key Business Insights
- Revenue shows a strong **upward trend post-2021**
- **Accessories** drive the highest order volume
- Return rate remains low *(~2.2%)* but varies by product
- A small set of customers contributes **disproportionately to revenue**

---

## ⭐ Key Learning Highlights *(Important)*
- Hands-on experience with **Power BI AI visuals**
- Strong understanding of **real-world dashboard navigation patterns**
- Learned how to guide users through complex reports using **buttons and drill-through**
- Practical exposure to **what-if analysis** using parameters

---

## 🧠 Business Recommendations
1. Focus on **high-order categories** like Accessories
2. Monitor products with **higher return contribution**
3. Use **price simulations** to evaluate margin impact
4. Leverage customer segmentation for **targeted strategies**

---

## 🚀 Next Steps
- Add **predictive forecasting visuals**
- Enhance AI insights with **custom measures**
- Connect to a **live database** for real-time reporting

---

## 📘 DAX Measures Documentation (Summary)
Detailed DAX documentation is included, covering:

- Revenue, Profit, Orders, Returns
- Return Rate & Margin calculations
- Time intelligence *(MTD, MoM)*
- What-if price adjustment measures
- Dynamic metric selection logic




---

## 👤 Author
**Tejeshwar R**  
Data Analyst | Power BI | SQL | Excel | Python  | Statistics

