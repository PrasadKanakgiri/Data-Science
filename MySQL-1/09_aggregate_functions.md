# SQL Notes – Aggregate Functions

Aggregate functions in SQL perform calculations on a set of rows and return a **single result**.

They are commonly used to calculate totals, averages, minimum values, maximum values, and counts.

We will use the `movies` table for examples.

## 1. MIN() – Minimum value

`MIN()` returns the smallest value from a specified column.

**Syntax:**
```sql
SELECT MIN(column_name)
FROM table_name;
```

**Example:**
```sql
SELECT MIN(Budget)
FROM movies;
```

Returns the lowest movie budget in the table.

You can also use an alias:

```sql
SELECT MIN(Budget) AS Minimum_Budget
FROM movies;
```

## 2. MAX() – Maximum value

`MAX()` returns the largest value from a specified column.

**Example:**
```sql
SELECT MAX(Budget) AS Maximum_Budget
FROM movies;
```

Returns the highest movie budget.

Another example:

```sql
SELECT MAX(Revenue) AS Highest_Revenue
FROM movies;
```

Returns the highest revenue among all movies.

## 3. SUM() – Total value

`SUM()` calculates the total of all values in a numeric column.

**Example:**
```sql
SELECT SUM(Budget) AS Total_Budget
FROM movies;
```

Returns the combined budget of all movies.

Another example:

```sql
SELECT SUM(Revenue) AS Total_Revenue
FROM movies;
```

Returns the combined revenue of all movies.

## 4. AVG() – Average value

`AVG()` calculates the average of all non-NULL values in a numeric column.

**Formula:**

\[
Average = \frac{\text{Sum of values}}{\text{Number of non-NULL values}}
\]

**Example:**
```sql
SELECT AVG(Budget) AS Average_Budget
FROM movies;
```

Returns the average budget of all movies.

Another example:

```sql
SELECT AVG(Revenue) AS Average_Revenue
FROM movies;
```

Returns the average movie revenue.

## 5. COUNT() – Count records

`COUNT()` is used to count records or non-NULL values.

There are two commonly used approaches.

### A. COUNT(*)

Counts all rows in a table, including rows containing NULL values.

```sql
SELECT COUNT(*)
FROM movies;
```

Returns the total number of movie records.

### B. COUNT(column_name)

Counts only the rows where the specified column is NOT NULL.

```sql
SELECT COUNT(Director)
FROM movies;
```

Returns the number of movies having a director value.

**Difference:**

| COUNT(*) | COUNT(column) |
|---|---|
| Counts all rows | Counts non-NULL values |
| Includes rows containing NULL values | Excludes NULL values in that column |

## 6. COUNT(DISTINCT) – Count unique values

`COUNT(DISTINCT)` counts only unique, non-NULL values in a column.

**Example:**
```sql
SELECT COUNT(DISTINCT Director) AS Unique_Directors
FROM movies;
```

Returns the number of unique directors in the movies table.

Another example:

```sql
SELECT COUNT(DISTINCT Genre) AS Unique_Genres
FROM movies;
```

Returns the number of unique movie genres.

### DISTINCT vs COUNT(DISTINCT)

Consider this sample data:

| Movie_Name | Genre |
|---|---|
| Movie A | Action |
| Movie B | Comedy |
| Movie C | Action |
| Movie D | Drama |
| Movie E | Comedy |

Using:

```sql
SELECT DISTINCT Genre
FROM movies;
```

**Output:**

| Genre |
|---|
| Action |
| Comedy |
| Drama |

Using:

```sql
SELECT COUNT(DISTINCT Genre)
FROM movies;
```

**Output:**

| COUNT(DISTINCT Genre) |
|---|
| 3 |

The first query displays unique values, whereas the second counts them.

## 7. Quick revision table

| Function | Purpose | Example |
|---|---|---|
| `MIN()` | Smallest value | `MIN(Budget)` |
| `MAX()` | Largest value | `MAX(Budget)` |
| `SUM()` | Total value | `SUM(Revenue)` |
| `AVG()` | Average value | `AVG(Budget)` |
| `COUNT(*)` | Count all rows | `COUNT(*)` |
| `COUNT(column)` | Count non-NULL values | `COUNT(Director)` |
| `COUNT(DISTINCT)` | Count unique non-NULL values | `COUNT(DISTINCT Genre)` |

## 8. Important points to remember

1. Aggregate functions generally return a single result for the entire selected dataset.
2. `MIN()`, `MAX()`, `SUM()` and `AVG()` ignore NULL values.
3. `COUNT(*)` counts all rows, including rows containing NULL values.
4. `COUNT(column)` ignores NULL values.
5. `COUNT(DISTINCT column)` counts unique, non-NULL values.
6. `SUM()` and `AVG()` are intended for numeric values.