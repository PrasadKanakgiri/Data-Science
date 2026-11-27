# SQL Notes – Sorting, Grouping, HAVING and CASE

These SQL clauses help you organize query results, group records, filter grouped data, and create conditional output.

We will use the `movies` table for examples.

## 1. ORDER BY – Sorting records

`ORDER BY` is used to sort the query results in ascending or descending order.

**Syntax:**
```sql
SELECT column_name
FROM table_name
ORDER BY column_name ASC;
```

There are two sorting options:

- `ASC` – Ascending order (smallest to largest, A to Z). This is the default.
- `DESC` – Descending order (largest to smallest, Z to A).

**Example 1: Sort movies by budget (lowest to highest)**
```sql
SELECT Movie_Name, Budget
FROM movies
ORDER BY Budget ASC;
```

**Example 2: Sort movies by revenue (highest to lowest)**
```sql
SELECT Movie_Name, Revenue
FROM movies
ORDER BY Revenue DESC;
```

**Example 3: Sort using multiple columns**
```sql
SELECT Movie_Name, Genre, Revenue
FROM movies
ORDER BY Genre ASC, Revenue DESC;
```

First, movies are sorted by genre alphabetically. Within each genre, they are sorted by revenue from highest to lowest.

**Remember:** `ORDER BY` sorts the final result. It does not permanently rearrange the records in the table.

## 2. LIMIT – Restricting the number of results

`LIMIT` is used to specify how many rows should be returned by a query.

**Syntax:**
```sql
SELECT column_name
FROM table_name
LIMIT number;
```

**Example 1: Display only the first 5 movies**
```sql
SELECT *
FROM movies
LIMIT 5;
```

**Example 2: Find the 5 highest-revenue movies**
```sql
SELECT Movie_Name, Revenue
FROM movies
ORDER BY Revenue DESC
LIMIT 5;
```

Here:

- `ORDER BY Revenue DESC` sorts movies from highest to lowest revenue.
- `LIMIT 5` returns only the first five records.

**Example 3: LIMIT with OFFSET**
```sql
SELECT *
FROM movies
LIMIT 5 OFFSET 10;
```

This skips the first 10 rows and returns the next 5 rows.

You can also write:
```sql
SELECT *
FROM movies
LIMIT 10, 5;
```

The first number is the offset (rows to skip), and the second is the number of rows to return.

## 3. LIMIT x, y Syntax

In MySQL and MariaDB, `LIMIT x, y` is used to skip a certain number of rows and then fetch a specified number of rows.

**Syntax:**
```sql
LIMIT x, y;
```

- `x` = Number of rows to skip (offset).
- `y` = Number of rows to fetch.

**Example:**
```sql
SELECT *
FROM movies
LIMIT 5, 10;
```

**This means:**

1. Skip the first 5 rows.
2. Fetch the next 10 rows.
3. Returns rows from position 6 to position 15.

**Note:** Without an `ORDER BY` clause, the order of rows is not guaranteed. Use `ORDER BY` when you need predictable results.

## 3. GROUP BY – Grouping records

`GROUP BY` is used to group rows that have the same values in one or more columns.

It is commonly used with aggregate functions such as:

- `COUNT()` – Counts records.
- `SUM()` – Calculates the total.
- `AVG()` – Calculates the average.
- `MIN()` – Finds the minimum.
- `MAX()` – Finds the maximum.

**Syntax:**
```sql
SELECT column_name, AGGREGATE_FUNCTION(column_name)
FROM table_name
GROUP BY column_name;
```

**Example 1: Count movies in each genre**
```sql
SELECT Genre, COUNT(*) AS Total_Movies
FROM movies
GROUP BY Genre;
```

Suppose your table contains:

| Movie_Name | Genre |
|---|---|
| Movie A | Action |
| Movie B | Comedy |
| Movie C | Action |
| Movie D | Drama |
| Movie E | Comedy |

The result will be:

| Genre | Total_Movies |
|---|---:|
| Action | 2 |
| Comedy | 2 |
| Drama | 1 |

Instead of displaying every movie separately, SQL groups movies with the same genre and counts them.

**Example 2: Calculate average revenue for each genre**
```sql
SELECT Genre, AVG(Revenue) AS Average_Revenue
FROM movies
GROUP BY Genre;
```

**Example 3: Find total profit for each director**
```sql
SELECT
    Director,
    SUM(Revenue - Budget) AS Total_Profit
FROM movies
GROUP BY Director;
```

**Example 4: Group by multiple columns**
```sql
SELECT
    Lead_Star,
    Director,
    COUNT(*) AS Total_Movies
FROM movies
GROUP BY Lead_Star, Director;
```

This creates a separate group for each unique combination of actor and director.

**Remember:** `GROUP BY` produces one result row per group, not one row per original record.

## 4. HAVING – Filtering grouped records

`HAVING` is used to filter the results created by `GROUP BY`.

The important difference:

- `WHERE` filters individual rows before grouping.
- `HAVING` filters groups after grouping.

**Syntax:**
```sql
SELECT column_name, AGGREGATE_FUNCTION(column_name)
FROM table_name
GROUP BY column_name
HAVING condition;
```

**Example 1: Find genres that have more than 5 movies**
```sql
SELECT Genre, COUNT(*) AS Total_Movies
FROM movies
GROUP BY Genre
HAVING COUNT(*) > 5;
```

Only genres containing more than five movies will be displayed.

**Example 2: Find directors whose total profit is greater than ₹10 crore**
```sql
SELECT
    Director,
    SUM(Revenue - Budget) AS Total_Profit
FROM movies
GROUP BY Director
HAVING SUM(Revenue - Budget) > 100000000;
```

**Example 3: Using WHERE and HAVING together**
```sql
SELECT
    Genre,
    COUNT(*) AS Total_Movies
FROM movies
WHERE Revenue > 10000000
GROUP BY Genre
HAVING COUNT(*) >= 3;
```

Execution:

1. `WHERE Revenue > 10000000` – Selects individual movies with revenue above ₹1 crore.
2. `GROUP BY Genre` – Groups the selected movies by genre.
3. `HAVING COUNT(*) >= 3` – Displays only genres with at least three qualifying movies.

### WHERE vs HAVING

| WHERE | HAVING |
|---|---|
| Filters individual rows | Filters groups |
| Applied before `GROUP BY` | Applied after `GROUP BY` |
| Usually used with normal column conditions | Commonly used with aggregate conditions |
| Cannot directly use aggregate functions in its condition | Can use aggregate functions |

## 5. CASE – Conditional statements in SQL

`CASE` is used to apply conditional logic in SQL.

It works similarly to `IF-ELSE` statements in programming languages.

**Syntax:**
```sql
SELECT column_name,
CASE
    WHEN condition1 THEN result1
    WHEN condition2 THEN result2
    ELSE result3
END AS new_column
FROM table_name;
```

SQL checks each `WHEN` condition from top to bottom. When a condition is true, it returns the corresponding `THEN` result.

**Example 1: Categorize movies based on revenue**
```sql
SELECT
    Movie_Name,
    Revenue,
    CASE
        WHEN Revenue >= 100000000 THEN 'Blockbuster'
        WHEN Revenue >= 50000000 THEN 'Hit'
        WHEN Revenue >= 20000000 THEN 'Average'
        ELSE 'Flop'
    END AS Movie_Status
FROM movies;
```

Here:

| Revenue | Movie_Status |
|---:|---|
| 120,000,000 | Blockbuster |
| 70,000,000 | Hit |
| 30,000,000 | Average |
| 10,000,000 | Flop |

The new `Movie_Status` column is calculated in the query result. It is not permanently added to the table.

**Example 2: Categorize Titanic passengers by age**
```sql
SELECT
    Name,
    Age,
    CASE
        WHEN Age < 18 THEN 'Child'
        WHEN Age >= 18 THEN 'Adult'
        ELSE 'Age Unknown'
    END AS Age_Category
FROM train;
```

This classifies passengers as children, adults, or passengers whose age is unknown (`NULL`).

**Example 3: CASE with GROUP BY**
```sql
SELECT
    CASE
        WHEN Revenue >= 100000000 THEN 'High Revenue'
        WHEN Revenue >= 50000000 THEN 'Medium Revenue'
        ELSE 'Low Revenue'
    END AS Revenue_Category,
    COUNT(*) AS Total_Movies
FROM movies
GROUP BY Revenue_Category;
```

This groups movies into revenue categories and counts how many movies fall into each category.

## 6. Quick revision – All clauses together

Consider this query:
```sql
SELECT
    Genre,
    COUNT(*) AS Total_Movies,
    AVG(Revenue) AS Average_Revenue
FROM movies
WHERE Revenue > 10000000
GROUP BY Genre
HAVING COUNT(*) >= 3
ORDER BY Average_Revenue DESC
LIMIT 5;
```

What happens?

| Clause | Purpose |
|---|---|
| `SELECT` | Selects the columns to display |
| `FROM` | Specifies the table |
| `WHERE` | Filters individual movies |
| `GROUP BY` | Groups movies by genre |
| `HAVING` | Filters groups |
| `ORDER BY` | Sorts the result |
| `LIMIT` | Restricts the number of results |

**Logical SQL execution order:**
```text
FROM
  ↓
WHERE
  ↓
GROUP BY
  ↓
HAVING
  ↓
SELECT
  ↓
ORDER BY
  ↓
LIMIT
```

**Important note:** This is the logical processing order, not necessarily the order in which the database physically executes operations.