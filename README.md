# 🚖 Uber Ride Analysis  

This project analyzes **Uber ride bookings** data for NCR (Delhi region) using **Tableau** and **Power BI**. The goal is to uncover insights on ride trends, booking values, cancellations, and customer/driver ratings.  

---

## 📂 Project Files  
- `ncr_ride_bookings.csv` → Raw dataset used for analysis  
- `uber details.twbx` → Tableau workbook with dashboards  
- `Uber.pbix` → Power BI file with dashboards  
- `Dashboard 1.png`, `Dashboard 2.png`, `Dashboard 3.png` → Exported dashboards (Tableau/Power BI)  

---

## 📑 Dataset Source  
The dataset used in this project was downloaded from **[Kaggle](https://www.kaggle.com/)**.  

---

## 📊 Dashboards  

### **1. Dashboard 1 – Booking & Revenue Overview**
- **Total Booking Value by Month** → Monthly trend of booking values  
- **Booking Value by Vehicle Type** → Contribution of Autos, Bikes, eBikes, Sedans, etc.  
- **Average Ride Distance by Vehicle Type** → Comparison of distance covered across vehicle categories  
- **Revenue Loss due to Cancellations** → Loss breakdown by payment method  

---

### **2. Dashboard 2 – Cancellations & Ratings**
- **Driver Cancellations by Reason** → Reasons for driver-side cancellations  
- **Incomplete Ride Reasons** → Breakdown by customer demand, vehicle breakdown, and others  
- **Average Ratings (Driver vs Customer)** → Ratings comparison by vehicle type  
- **Distribution of Ratings** → Distribution of customer & driver ratings  

---

### **3. Dashboard 3 – Ride Trends & Locations**
- **Daily Ride Trend** → Number of rides per day over time  
- **Rides by Vehicle Type** → Share of rides for Autos, Bikes, eBikes, Sedans, etc.  
- **Top Pickup & Drop Locations** → Most frequent pickup and drop points  
- **Customer Cancellations by Reason** → Reasons for customer-side cancellations  

---

## 🔑 Key Insights  
- **Autos** have the highest booking value among all vehicle types.  
- **Customer cancellations** are mostly unexplained (Null values dominate).  
- **Driver cancellations** are often due to customer-related issues and car/personal reasons.  
- **eBikes** have the lowest booking value but are growing in usage.  
- **UPI** is a major contributor to revenue loss from cancellations.  
- Ratings are generally high (4.0–4.5), but some dips exist in specific bins.  

---

## 🛠 Tools Used  
- **Tableau** → Dashboard visualization (`uber details.twbx`)  
- **Power BI** → Interactive reports (`Uber.pbix`)  
- **Excel/CSV** → Data storage (`ncr_ride_bookings.csv`)  

---

## 📌 How to Use  
1. Clone this repository:  
   ```bash
   git clone https://github.com/yourusername/Uber-Ride-Analysis.git
   ```
2. Open:
   - Tableau file (`uber details.twbx`) in **Tableau Desktop**  
   - Power BI file (`Uber.pbix`) in **Power BI Desktop**  
3. Explore dashboards and insights  

---

## 📷 Sample Dashboards  
![Dashboard 1](Dashboard%201.png)  
![Dashboard 2](Dashboard%202.png)  
![Dashboard 3](Dashboard%203.png)  

---

✍️ **Author**: *Your Name*  
📅 **Year**: 2025  
