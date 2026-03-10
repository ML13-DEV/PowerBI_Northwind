# 📊 Northwind Sales Dashboard — Power BI

**Interactive Power BI dashboard** built on the classic **Northwind** dataset to analyze sales performance, customer behavior, product performance, and employee contributions.  
This document describes the model, visuals, and insights discovered.

<img width="1487" height="801" alt="image" src="https://github.com/user-attachments/assets/08397ad2-170a-49c8-b8bf-3f1cf8be9d74" />


---

## 🔎 Project summary
- **Goal:** Turn transactional data into actionable business insights (top products, high-value customers, sales trends, employee performance).
- **Tools:** Power BI Desktop, Power Query, DAX.
- **File:** `dashboard_northwind.pbix`

---

## 🧩 Data model (star schema)
**Fact table**
- `OrderDetails` (main fact)  
  - Key fields: `OrderID`, `ProductID`, `UnitPrice`, `Quantity`, `Discount`, `LineTotal` (= UnitPrice * Quantity)

**Dimensions**
- `Orders` — `OrderID`, `CustomerID`, `EmployeeID`, `OrderDate`, `ShipCountry`, `ShipCity`, `ShipperID`
- `Products` — `ProductID`, `ProductName`, `CategoryID`, `SupplierID`
- `Customers` — `CustomerID`, `CompanyName`, `Country`, `Region`
- `Employees` — `EmployeeID`, `FirstName`, `LastName`, `Title`, `Region`
- `Categories` — `CategoryID`, `CategoryName`
- `Shippers` — `ShipperID`, `CompanyName`
- `Calendar` — `Date`, `Year`, `Quarter`, `Month`, `MonthNumber`, `Day`

**Relationships (examples)**
- `OrderDetails.ProductID` → `Products.ProductID`  
- `OrderDetails.OrderID` → `Orders.OrderID`  
- `Orders.CustomerID` → `Customers.CustomerID`  
- `Orders.EmployeeID` → `Employees.EmployeeID`  
- `Orders.OrderDate` → `Calendar.Date`

> **Why this design?** Using `OrderDetails` as the fact table supports accurate line-level aggregation (revenue, quantity, discount effects) and avoids duplication when orders contain multiple lines.

---

## 📸 Dashboard Overview

Below are some key views from the Power BI dashboard and what insights they provide.

### Executive Overview

<img width="1485" height="798" alt="image" src="https://github.com/user-attachments/assets/7ae75a29-9c4b-47ac-b3fa-9d8cd28a29ca" />

This section provides a high-level summary of the company's sales performance, including:

- Total revenue generated
- Number of orders
- Average order value
- Sales trend over time

This allows stakeholders to quickly understand the overall business performance.

---

### Categories Performance

<img width="1482" height="798" alt="image" src="https://github.com/user-attachments/assets/4504c41c-2e26-4494-8a2a-38326f00909a" />

This visualization highlights the **top-performing categories**.

Key insights:
- Identify which categories generate the most revenue
- Understand category-level sales distribution
- Detect categories that may require promotion or pricing adjustments

---

### Customer Analysis

<img width="1483" height="799" alt="image" src="https://github.com/user-attachments/assets/24b60e0d-1428-4724-bcde-aa8edf265ea1" />


This section focuses on **customer behavior and purchasing patterns**.

It helps answer questions like:
- Who are the top customers?
- Which customers generate the highest revenue?
- How concentrated the sales are among key accounts.

---

### Suppliers and Shippers

<img width="1485" height="797" alt="image" src="https://github.com/user-attachments/assets/ea2be1a2-62c7-4f46-9e81-67b3988f9861" />


This section shows the **geographical distribution of suppliers, deliveries by shippers and amount of products by supplier**.

Business value:
- Identify dependence on a supplier
- Detect proximity between providers to optimize travel
- See deliveries distribution between shippers

---

## 🎥 Dashboard Demo

Watch a short walkthrough of the dashboard and its interactive features:


https://github.com/user-attachments/assets/75ac72a9-a513-4f6a-b9e4-50ef22326350

---
## 🧑‍💻 Autor

Manuel Lombardi
Data Analyst & Software Developer

🔗 LinkedIn: https://www.linkedin.com/in/manuel-lombardi-572685341/

🐙 GitHub: https://github.com/ML13-DEV

