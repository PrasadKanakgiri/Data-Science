# SQL Notes – OLTP vs OLAP

## 1. What is OLTP?

**OLTP (Online Transaction Processing)** is used to manage day-to-day transactions in an application.

It handles operations like:

- INSERT
- UPDATE
- DELETE
- SELECT

### Example: Banking application

When you transfer ₹5,000 to someone:

1. ₹5,000 is deducted from your account.
2. ₹5,000 is added to the receiver's account.
3. The transaction is recorded.

These are OLTP operations.

**Other examples:**

- Booking movie tickets.
- Making online payments.
- Placing orders on Amazon.
- ATM withdrawals.

**Remember:** OLTP is used for daily transactions.

---

## 2. What is OLAP?

**OLAP (Online Analytical Processing)** is used to analyze large amounts of data and generate reports to support business decisions.

It helps answer questions like:

- What were the total sales this year?
- Which product generated the highest profit?
- Which month had the highest revenue?
- Which city has the most customers?

### Example: E-commerce application

A company wants to analyze its sales data.

```sql
SELECT SUM(amount) AS total_sales
FROM orders;
```

This calculates total sales.

Another example:

```sql
SELECT product, SUM(amount) AS total_sales
FROM orders
GROUP BY product
ORDER BY total_sales DESC;
```

This identifies which products generate the most sales.

**Remember:** OLAP is used for data analysis and reporting.

---

## 3. OLTP vs OLAP

| Feature | OLTP | OLAP |
|---|---|---|
| Full form | Online Transaction Processing | Online Analytical Processing |
| Purpose | Daily transactions | Data analysis |
| Operations | INSERT, UPDATE, DELETE, SELECT | Mostly SELECT |
| Data | Current operational data | Historical and aggregated data |
| Queries | Usually simple and fast | Often complex and analytical |
| Users | Customers, employees | Analysts, managers |
| Database design | Usually normalized | Often denormalized |
| Example | Online payment | Annual sales report |

---

## 4. Real-world example

Imagine Amazon.

### OLTP – Customer places an order

- Customer selects a product.
- Order is created.
- Payment is processed.
- Product inventory is updated.

### OLAP – Amazon analyzes its sales

- Total sales in a month.
- Most popular products.
- Highest-selling cities.
- Yearly revenue growth.

---

## 5. Quick Revision

| OLTP | OLAP |
|---|---|
| Transaction processing | Analytical processing |
| Used for daily operations | Used for business decisions |
| Handles individual transactions | Analyzes large amounts of data |
| Example: Buying a product | Example: Finding the best-selling product |

### Easy trick to remember

- **OLTP = Doing the work** (placing orders, making payments).
- **OLAP = Studying the work** (analyzing orders, calculating revenue).

**In simple words:** OLTP records what is happening in a business, while OLAP helps understand what has happened and make better decisions.