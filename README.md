# 📚 Library Management System (LMS) — Data & Analytics Project

## 📌 Project Overview
The **Library Management System (LMS)** is a web-based application designed to manage books, users, and borrowing activities within a library.  
This enhanced version extends beyond simple CRUD actions and introduces **data analysis, SQL insights, and business intelligence outputs**, making it suitable as a **Data Analyst portfolio project**.

---

## 🎯 Project Objectives
This project focuses on:

- Maintaining structured library records (Books, Users, Transactions)
- Tracking borrowing/return patterns
- Extracting business insights using SQL
- Building visual analytics for usage trends
- Supporting decision-making related to inventory & acquisition

---

## 🧩 Core Features
### **Application Features**
- Add, update, and delete books
- Register and manage users
- Record borrowing and returns
- Track inventory availability

### **Analytical Features**
- Monthly borrowing trends analysis
- Category popularity and demand analysis
- Top books & top readers identification
- Inventory utilization metrics

---

## 🧮 Business Problem
Librarians and administrators lack visibility into:

- Which categories are in highest demand?
- How borrowing trends vary over time?
- Which books require restocking?
- Which users are most active readers?

Using LMS data, we answer these questions via **SQL + BI insights**.

---

## 📊 Key KPIs (Metrics Tracked)
| KPI | Description |
|---|---|
| **Category Popularity** | Most borrowed book genres |
| **Monthly Borrow Trend** | Borrow count over time |
| **Top Borrowed Books** | Books with highest demand |
| **Top Active Readers** | Users with highest borrow frequency |
| **Inventory Utilization** | Available vs borrowed copies |

---

## 🗄️ Database Schema

The system uses three core tables:

**1. `books`**
```
book_id (PK)
title
author
category
total_copies
available_copies
```

**2. `users`**
```
user_id (PK)
name
email
department
```

**3. `transactions`**
```
txn_id (PK)
user_id (FK)
book_id (FK)
borrow_date
return_date
```

Entity-relationship diagram (ERD) is included in `data/erd.png`.

---

## 🛠️ Tech Stack

| Layer | Tools Used |
|---|---|
| Frontend | HTML, CSS, JavaScript |
| Backend | Python (Flask / Django) |
| Database | SQLite / MySQL |
| Analytics | SQL + Python (Pandas, Matplotlib/Plotly) |
| Visualization (Optional) | Power BI / Tableau |

---

## 📁 Repository Structure
```
📦 LMS
├─ 📂 data
│  ├─ schema.sql
│  ├─ sample_books.csv
│  ├─ sample_users.csv
│  ├─ sample_transactions.csv
│  └─ erd.png
├─ 📂 analytics
│  ├─ reports.sql
│  └─ charts/
├─ 📂 presentation
│  ├─ LMS_Data_Analysis.pptx
│  └─ LMS_Data_Analysis.pdf
├─ 📂 static
├─ 📂 templates
├─ app.py
└─ README.md
```

---

## 📑 SQL — Analytical Queries

### **1. Category Popularity**
```sql
SELECT category, COUNT(*) AS borrow_count
FROM transactions t
JOIN books b ON t.book_id = b.book_id
GROUP BY category
ORDER BY borrow_count DESC;
```

### **2. Monthly Borrowing Trend**
```sql
SELECT strftime('%Y-%m', borrow_date) AS month, COUNT(*) AS borrows
FROM transactions
GROUP BY month
ORDER BY month;
```

### **3. Top Borrowed Books**
```sql
SELECT b.title, COUNT(*) AS borrow_count
FROM transactions t
JOIN books b ON t.book_id = b.book_id
GROUP BY b.title
ORDER BY borrow_count DESC
LIMIT 10;
```

---

## 📈 Sample Insights (Hypothetical)
Based on a sample dataset:

- 📚 **Fiction** accounted for **42%** of total borrows — highest among all categories
- 📅 Borrowing peaks in **October-November** due to academic cycles
- 👤 Top readers borrowed **3×** more books than average users
- 🏷️ **Computer Science** & **Business** categories show inventory shortages

---

## 🏁 Application Setup (Local)
### **1. Install Requirements**
```
pip install -r requirements.txt
```

### **2. Initialize Database**
```
python setup_db.py
```

### **3. Run Application**
```
python app.py
```

Then visit:  
`http://localhost:5000`

---

## 📌 Business Value & Recommendations
Based on data insights, the library can:

✔ Increase inventory in high-demand categories  
✔ Budget acquisitions based on trends (seasonal + category)  
✔ Promote active users for reading programs  
✔ Identify underutilized books for replacement  

---

## 🚀 Future Improvements
- TF-IDF based book recommendations
- Overdue fine calculation system
- Power BI live dashboards
- Role-based authentication (Admin/User)
- Book review & rating system

---

## 📬 Contact / Usage
This repository is designed to showcase:

- Data analysis ability
- SQL querying skills
- End-to-end BI storytelling
- Web app + analytics integration

Feel free to use the analytic framework for learning or interviews.

