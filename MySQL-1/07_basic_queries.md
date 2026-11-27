# SQL Notes – Basic Queries, Filtering & Data Manipulation

## 1. Retrieve Data – SELECT

`SELECT` is used to retrieve data from a database table.

**Syntax:**
```sql
SELECT column_name
FROM table_name;
```

**Example:**
```sql
SELECT Name
FROM train;
```

Retrieves only the `Name` column from the `train` table.

**To retrieve all columns:**
```sql
SELECT *
FROM train;
```

`*` means all columns.

---

## 2. Filter Columns

Column filtering means selecting only the columns you need instead of retrieving the entire table.

**Example:**
```sql
SELECT Name, Sex, Age
FROM train;
```

This displays only three columns:
- Name
- Sex
- Age

You can select one or multiple columns by separating them with commas.

---

## 3. Alias – AS

An alias gives a temporary alternative name to a column or table in query results.

**Syntax:**
```sql
SELECT column_name AS alias_name
FROM table_name;
```

**Example:**
```sql
SELECT Name AS Passenger_Name,
       Age AS Passenger_Age
FROM train;
```

**Output:**

| Passenger_Name | Passenger_Age |
|---|---:|
| Braund, Mr. Owen Harris | 22 |
| Cumings, Mrs. John Bradley | 38 |

**Important:** An alias does not permanently rename the original column.

---

## 4. Expressions in SQL

An expression is a combination of columns, operators, constants, and functions that produces a value.

You can perform mathematical calculations directly inside `SELECT`.

**Example:**
```sql
SELECT Name, Fare, Fare * 2 AS Double_Fare
FROM train;
```

Here:
- `Fare` is the original column.
- `*` is the multiplication operator.
- `2` is a constant.
- `Double_Fare` is the alias.

**Other examples:**

```sql
SELECT Name, Fare + 100 AS New_Fare
FROM train;
```

```sql
SELECT Name, Age + 5 AS Age_After_5_Years
FROM train;
```

These calculations do not modify the original table.

---

## 5. Constants in SQL

A constant is a fixed value that you provide directly in a query.

It does not come from the table.

**Example:**
```sql
SELECT Name, 100000 AS Compensation
FROM train;
```

Every returned passenger gets a displayed value of `100000` in the `Compensation` column.

**Other examples:**

```sql
SELECT Name, 'Titanic' AS Ship_Name
FROM train;
```

```sql
SELECT Name, 10 AS Bonus
FROM train;
```

**Remember:** Constants are displayed in query results. They are not permanently stored unless you add a column and use `UPDATE` or `INSERT`.

---

## 6. DISTINCT – Remove Duplicate Values

`DISTINCT` returns only unique values, eliminating duplicates from the result.

### A. DISTINCT on a Single Column

```sql
SELECT DISTINCT Sex
FROM train;
```

**Output:**

| Sex |
|---|
| male |
| female |

Even if hundreds of passengers are male or female, each value appears only once.

### B. DISTINCT on Multiple Columns

```sql
SELECT DISTINCT Sex, Pclass
FROM train;
```

This returns unique combinations of `Sex` and `Pclass`.

**Example output:**

| Sex | Pclass |
|---|---:|
| male | 1 |
| male | 2 |
| male | 3 |
| female | 1 |
| female | 2 |
| female | 3 |

**Important:** When using DISTINCT with multiple columns, SQL checks the combination of all selected columns, not each column independently.

---

## 7. Comparison Operators

Comparison operators compare two values and return TRUE or FALSE.

| Operator | Meaning | Example |
|---|---|---|
| `=` | Equal to | `Survived = 1` |
| `!=` | Not equal to | `Sex != 'male'` |
| `<>` | Not equal to | `Sex <> 'male'` |
| `>` | Greater than | `Age > 30` |
| `<` | Less than | `Age < 30` |
| `>=` | Greater than or equal to | `Fare >= 50` |
| `<=` | Less than or equal to | `Age <= 18` |

**Examples:**

```sql
SELECT *
FROM train
WHERE Age > 30;
```

Returns passengers older than 30.

```sql
SELECT *
FROM train
WHERE Survived = 1;
```

Returns passengers who survived.

---

## 8. AND / OR Operators

These operators combine multiple conditions inside a `WHERE` clause.

### A. AND

`AND` returns records only when **all conditions are TRUE**.

**Example:**
```sql
SELECT *
FROM train
WHERE Sex = 'female'
AND Survived = 1;
```

Meaning:
- Passenger must be female.
- Passenger must have survived.

Both conditions must be satisfied.

### B. OR

`OR` returns records when **at least one condition is TRUE**.

**Example:**
```sql
SELECT *
FROM train
WHERE Sex = 'female'
OR Survived = 1;
```

Meaning:
- Passenger is female, OR
- Passenger survived.

If either condition is true, the record is returned.

### AND vs OR

| AND | OR |
|---|---|
| All conditions must be true | At least one condition must be true |
| Usually returns fewer records | Usually returns more records |

### Combining AND and OR

```sql
SELECT *
FROM train
WHERE Sex = 'female'
AND (Pclass = 1 OR Pclass = 2);
```

Returns female passengers travelling in either first or second class.

Parentheses help control the order in which conditions are evaluated.

---

## 9. BETWEEN Operator

`BETWEEN` is used to retrieve records within a specified range.

It includes both the starting and ending values.

**Syntax:**
```sql
SELECT *
FROM table_name
WHERE column_name BETWEEN value1 AND value2;
```

**Example:**
```sql
SELECT *
FROM train
WHERE Age BETWEEN 20 AND 40;
```

Returns passengers aged from 20 to 40, including 20 and 40.

**Equivalent query:**
```sql
SELECT *
FROM train
WHERE Age >= 20 AND Age <= 40;
```

**Important:** `BETWEEN` is inclusive of both endpoints.

---

## 10. IN and NOT IN Operators

These operators help you check whether a column matches values from a given list.

### A. IN

`IN` checks whether a value matches any value in a specified list.

**Example:**
```sql
SELECT *
FROM train
WHERE Pclass IN (1, 2);
```

Returns passengers travelling in first or second class.

**Equivalent query:**
```sql
SELECT *
FROM train
WHERE Pclass = 1 OR Pclass = 2;
```

### B. NOT IN

`NOT IN` excludes the specified values.

**Example:**
```sql
SELECT *
FROM train
WHERE Pclass NOT IN (1, 2);
```

Returns passengers who are not travelling in first or second class.

In this example, it returns third-class passengers.

### IN vs NOT IN

| IN | NOT IN |
|---|---|
| Includes specified values | Excludes specified values |
| `Pclass IN (1,2)` | `Pclass NOT IN (1,2)` |

---

## 11. Wildcards in SQL

Wildcards are special characters used with the `LIKE` operator to search for patterns in text.

MySQL supports two commonly used wildcards:

### A. Percentage Sign – `%`

Represents zero, one, or multiple characters.

**Examples:**

| Pattern | Meaning |
|---|---|
| `'A%'` | Starts with A |
| `'%a'` | Ends with a |
| `'%ar%'` | Contains ar |
| `'A%a'` | Starts with A and ends with a |

### B. Underscore – `_`

Represents exactly one character.

**Examples:**

| Pattern | Meaning |
|---|---|
| `'A_'` | Starts with A, followed by one character |
| `'A__'` | Starts with A, followed by two characters |
| `'_a'` | Any one character followed by a |
| `'A_____'` | Starts with A, followed by exactly five characters |

### Understanding A_____

This is an important example.

```sql
SELECT *
FROM train
WHERE Name LIKE 'A_____';
```

It searches for names containing exactly six characters:
- First character must be `A`.
- Remaining five characters can be anything.

**Examples:**
- `Andrew` – matches (6 characters).
- `Albert` – matches (6 characters).
- `Aaron` – does not match (5 characters).

**Remember:**
- `%` = Any number of characters.
- `_` = Exactly one character.

---

## 12. LIKE Operator

`LIKE` is used to search for a particular pattern in a column.

It is especially useful when you don't know the complete text you are searching for.

**Examples:**

**Find passengers whose names start with B:**
```sql
SELECT *
FROM train
WHERE Name LIKE 'B%';
```

**Find passengers whose names end with a:**
```sql
SELECT *
FROM train
WHERE Name LIKE '%a';
```

**Find passengers whose names contain Mr.:**
```sql
SELECT *
FROM train
WHERE Name LIKE '%Mr.%';
```

**Find passengers whose names have the letter `a` as the second character:**
```sql
SELECT *
FROM train
WHERE Name LIKE '_a%';
```

---

## 13. Difference Between LIKE and =

Both operators are used to compare values, but their purposes are different.

| `=` | `LIKE` |
|---|---|
| Exact matching | Pattern matching |
| Does not use wildcards | Supports `%` and `_` |
| Used for exact values | Used for partial or pattern searches |

### Using `=`

```sql
SELECT *
FROM train
WHERE Sex = 'male';
```

Finds records where Sex is exactly `male`.

### Using LIKE

```sql
SELECT *
FROM train
WHERE Name LIKE 'Bra%';
```

Finds names starting with `Bra`, such as Braund, Mr. Owen Harris.

You can also use LIKE without wildcards:

```sql
SELECT *
FROM train
WHERE Sex LIKE 'male';
```

This behaves like an exact text match in this example.

**Easy way to remember:**
- Use `=` when you know the exact value.
- Use `LIKE` when you want to search using a pattern.

---

## 14. Order of SQL Query Execution – FJWGHSDO

This is one of the most important SQL concepts.

When you write a SQL query, MySQL does not necessarily execute it in the same order in which you write it.

The logical execution order is:

### F J W G H S D O

| Letter | Clause | Purpose |
|---|---|---|
| F | FROM | Identifies the table from which data is retrieved |
| J | JOIN | Combines data from multiple tables |
| W | WHERE | Filters individual rows based on conditions |
| G | GROUP BY | Groups rows based on common values |
| H | HAVING | Filters grouped results |
| S | SELECT | Selects the columns and expressions to return |
| D | DISTINCT | Removes duplicate result rows |
| O | ORDER BY | Sorts the final results |

### Example

```sql
SELECT DISTINCT Sex
FROM train
WHERE Survived = 1
ORDER BY Sex;
```

**Logical execution:**

1. FROM – Access the `train` table.
2. WHERE – Filter passengers who survived.
3. SELECT – Retrieve the Sex column.
4. DISTINCT – Remove duplicate values.
5. ORDER BY – Sort the results.

**Important:** `FJWGHSDO` is a simplified logical execution sequence. Some database operations, such as limiting results with `LIMIT`, happen afterward. The actual database optimizer may physically execute operations differently.

---

## 15. UPDATE Statement

`UPDATE` is used to modify existing records in a table.

It permanently changes the data stored in the database.

**Syntax:**
```sql
UPDATE table_name
SET column_name = value
WHERE condition;
```

### Example 1: Update One Passenger's Compensation

```sql
UPDATE train
SET Compensation = 100000
WHERE PassengerId = 1;
```

Updates the compensation of the passenger whose PassengerId is 1.

### Example 2: Update Multiple Records

```sql
UPDATE train
SET Compensation = 100000
WHERE Survived = 0;
```

Assigns 100000 compensation to all passengers who did not survive.

### Example 3: Update Multiple Columns

```sql
UPDATE train
SET Compensation = 100000,
    Sex = 'female'
WHERE PassengerId = 1;
```

Updates both columns for the matching passenger.

**Important: Always use WHERE carefully.**

```sql
UPDATE train
SET Compensation = 100000;
```

Without `WHERE`, every row in the table gets updated.

---

## 16. DELETE Statement

`DELETE` is used to permanently remove records from a table.

**Syntax:**
```sql
DELETE FROM table_name
WHERE condition;
```

### Example 1: Delete One Record

```sql
DELETE FROM train
WHERE PassengerId = 1;
```

Deletes the passenger whose PassengerId is 1.

### Example 2: Delete Multiple Records

```sql
DELETE FROM train
WHERE Survived = 0;
```

Deletes all passengers who did not survive.

### Example 3: Delete All Records

```sql
DELETE FROM train;
```

Deletes every row from the table but keeps the table structure and columns.

### UPDATE vs DELETE

| UPDATE | DELETE |
|---|---|
| Modifies existing data | Removes existing records |
| Uses `SET` | Does not use `SET` |
| Can update one or multiple columns | Removes complete rows |
| Table structure remains | Table structure remains |

**Important:** Always check your condition using `SELECT` before executing an UPDATE or DELETE.

For example:

```sql
SELECT *
FROM train
WHERE PassengerId = 1;
```

Check the record first, then update or delete it.

---

# Quick SQL Revision Sheet

Use this section for quick revision before interviews or practice.

| Topic | SQL Syntax |
|---|---|
| Retrieve all columns | `SELECT * FROM train;` |
| Retrieve specific columns | `SELECT Name, Age FROM train;` |
| Alias | `SELECT Name AS Passenger_Name FROM train;` |
| Expression | `SELECT Fare * 2 FROM train;` |
| Constant | `SELECT 100000 AS Compensation FROM train;` |
| DISTINCT | `SELECT DISTINCT Sex FROM train;` |
| AND | `WHERE Sex='male' AND Survived=1` |
| OR | `WHERE Sex='male' OR Survived=1` |
| BETWEEN | `WHERE Age BETWEEN 20 AND 40` |
| IN | `WHERE Pclass IN (1,2)` |
| NOT IN | `WHERE Pclass NOT IN (1,2)` |
| LIKE | `WHERE Name LIKE 'A%'` |
| UPDATE | `UPDATE train SET Age=25 WHERE PassengerId=1;` |
| DELETE | `DELETE FROM train WHERE PassengerId=1;` |

---

**End of SQL Notes – Basic Queries, Filtering & Data Manipulation**