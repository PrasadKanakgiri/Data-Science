# SQL Constraints in MySQL

**Constraints** are rules applied to table columns to control what data can be inserted or stored in a table.

In simple words, constraints help ensure that the data in a database is **valid, accurate, and consistent**.

Let's understand each constraint using MySQL queries and a Student database.

---

## 1. UNIQUE

The `UNIQUE` constraint ensures that duplicate values are not allowed in a column.

For example, two students should not have the same email address.

```sql
CREATE TABLE Student (
    Student_ID INT,
    Email VARCHAR(100) UNIQUE
);
```

### Valid Data

| Student_ID | Email |
|---|---|
| 101 | rahul@gmail.com |
| 102 | ajay@gmail.com |

### Invalid Data — Duplicate Email

```sql
INSERT INTO Student VALUES (103, 'rahul@gmail.com');
```

This will give an error because the email already exists.

**Remember:** `UNIQUE` prevents duplicate values. In MySQL, a UNIQUE column can also contain multiple `NULL` values.

---

## 2. NOT NULL

The `NOT NULL` constraint ensures that a column cannot have a `NULL` value.

### Example

```sql
CREATE TABLE Student (
    Student_ID INT,
    Name VARCHAR(50) NOT NULL
);
```

### Valid

```sql
INSERT INTO Student VALUES (101, 'Rahul');
```

### Invalid

```sql
INSERT INTO Student (Student_ID)
VALUES (102);
```

This fails because the `Name` column is mandatory and no value was supplied.

**Remember:** `NOT NULL` means the column must have a value.

---

## 3. PRIMARY KEY

The `PRIMARY KEY` constraint uniquely identifies each row in a table.

It combines two rules:

- Values must be unique.
- Values cannot be NULL.

### Example 1: Single-Column Primary Key

```sql
CREATE TABLE Student (
    Student_ID INT PRIMARY KEY,
    Name VARCHAR(50)
);
```

| Student_ID (PK) | Name |
|---|---|
| 101 | Rahul |
| 102 | Ajay |
| 103 | Priya |

Here, `Student_ID` alone uniquely identifies every student.

### Example 2: Composite Primary Key (Multiple Columns)

Sometimes, one column alone cannot uniquely identify a record, so we use multiple columns together as one primary key.

Imagine a student can enroll in multiple courses. We create an `Enrollment` table.

| Student_ID | Course_ID | Semester |
|---|---|---|
| 101 | C01 | 1 |
| 101 | C02 | 1 |
| 102 | C01 | 1 |
| 102 | C03 | 1 |

Here:

- `Student_ID` alone is not unique because student 101 can enroll in multiple courses.
- `Course_ID` alone is not unique because multiple students can enroll in the same course.
- But `Student_ID` + `Course_ID` together uniquely identify each enrollment.

So, we use both columns together as the primary key.

```sql
CREATE TABLE Enrollment (
    Student_ID INT,
    Course_ID VARCHAR(10),
    Semester INT,
    PRIMARY KEY (Student_ID, Course_ID)
);
```

### Why is it still one primary key?

Because we are not creating two separate primary keys.

We are saying:

> The combination of Student_ID and Course_ID must be unique.

**Allowed:**

| Student_ID | Course_ID |
|---|---|
| 101 | C01 |
| 101 | C02 |

The student is the same, but the course is different. So the combination is unique.

**Not Allowed:**

| Student_ID | Course_ID |
|---|---|
| 101 | C01 |
| 101 | C01 |

The second row duplicates the same combination, so MySQL rejects it.

### Important Rules

- Must be unique.
- Cannot contain NULL values.
- Only one primary key constraint per table.
- Can consist of one or multiple columns.

**Remember:** Primary key = Selected candidate key.

A primary key consisting of multiple columns is called a **composite primary key**.

---

## 4. FOREIGN KEY

The `FOREIGN KEY` constraint connects two tables and ensures that a value in one table refers to an existing record in another table.

Suppose we have a Department table and an Employee table.

### Step 1: Create the Parent Table

```sql
CREATE TABLE Department (
    Dept_ID INT PRIMARY KEY,
    Dept_Name VARCHAR(50)
);
```

### Step 2: Insert Departments

```sql
INSERT INTO Department VALUES
(10, 'IT'),
(20, 'HR'),
(30, 'Finance');
```

### Step 3: Create the Employee Table

```sql
CREATE TABLE Employee (
    Emp_ID INT PRIMARY KEY,
    Emp_Name VARCHAR(50),
    Dept_ID INT,
    FOREIGN KEY (Dept_ID) REFERENCES Department(Dept_ID)
);
```

### Valid Insertion

```sql
INSERT INTO Employee VALUES (101, 'Rahul', 10);
```

### Invalid Insertion

```sql
INSERT INTO Employee VALUES (102, 'Ajay', 50);
```

This fails because Department 50 does not exist in the Department table.

**Remember:** A foreign key prevents invalid relationships between tables.

---

## 5. CHECK

The `CHECK` constraint ensures that a value satisfies a specified condition.

### Example: Student age must be 18 or above.

```sql
CREATE TABLE Student (
    Student_ID INT PRIMARY KEY,
    Name VARCHAR(50),
    Age INT CHECK (Age >= 18)
);
```

### Valid

```sql
INSERT INTO Student VALUES (101, 'Rahul', 21);
```

### Invalid

```sql
INSERT INTO Student VALUES (102, 'Ajay', 15);
```

This fails because the age is less than 18.

You can also use multiple conditions:

```sql
Salary DECIMAL(10,2) CHECK (Salary > 0)
```

This ensures that salary must be greater than zero.

**Remember:** `CHECK` restricts values based on a condition.

---

## 6. DEFAULT

The `DEFAULT` constraint assigns a predefined value when no value is provided for that column during insertion.

### Example

```sql
CREATE TABLE Student (
    Student_ID INT PRIMARY KEY,
    Name VARCHAR(50),
    City VARCHAR(50) DEFAULT 'Pune'
);
```

### Insert Without Specifying City

```sql
INSERT INTO Student (Student_ID, Name)
VALUES (101, 'Rahul');
```

### Result

| Student_ID | Name | City |
|---|---|---|
| 101 | Rahul | Pune |

If you explicitly provide a city, the default will not be used.

```sql
INSERT INTO Student
VALUES (102, 'Ajay', 'Mumbai');
```

### Result

| Student_ID | Name | City |
|---|---|---|
| 102 | Ajay | Mumbai |

**Remember:** `DEFAULT` supplies a value automatically when the column is omitted from the insert or the `DEFAULT` keyword is used.

---

## 7. AUTO_INCREMENT

`AUTO_INCREMENT` automatically generates a numeric value for a column whenever a new record is inserted.

Usually, it is used with a primary key.

```sql
CREATE TABLE Student (
    Student_ID INT PRIMARY KEY AUTO_INCREMENT,
    Name VARCHAR(50)
);
```

### Insert Records Without Specifying Student_ID

```sql
INSERT INTO Student (Name)
VALUES ('Rahul'), ('Ajay'), ('Priya');
```

### Result

| Student_ID | Name |
|---|---|
| 1 | Rahul |
| 2 | Ajay |
| 3 | Priya |

MySQL automatically generates the IDs.

### Set the Starting Value

```sql
CREATE TABLE Student (
    Student_ID INT PRIMARY KEY AUTO_INCREMENT,
    Name VARCHAR(50)
) AUTO_INCREMENT = 1001;
```

The first ID will be 1001, then 1002, 1003, etc.

**Remember:** `AUTO_INCREMENT` generates IDs automatically so you don't need to manually enter them.

---

## 8. Quick Revision Table

| Constraint | Purpose | Example |
|---|---|---|
| `UNIQUE` | Prevents duplicate values | Email |
| `NOT NULL` | Prevents missing values | Name |
| `PRIMARY KEY` | Uniquely identifies each row | Student_ID |
| `FOREIGN KEY` | Connects tables and validates references | Dept_ID |
| `CHECK` | Enforces a condition | Age >= 18 |
| `DEFAULT` | Supplies a default value | City = Pune |
| `AUTO_INCREMENT` | Generates IDs automatically | Student_ID = 1, 2, 3... |

---

## 9. Combined MySQL Example

Here is how multiple constraints can be used together in a real table.

### Create the Table

```sql
CREATE TABLE Student (
    Student_ID INT PRIMARY KEY AUTO_INCREMENT,
    Name VARCHAR(50) NOT NULL,
    Email VARCHAR(100) UNIQUE,
    Age INT CHECK (Age >= 18),
    City VARCHAR(50) DEFAULT 'Pune'
);
```

### Insert Some Records

```sql
INSERT INTO Student (Name, Email, Age)
VALUES
('Rahul', 'rahul@gmail.com', 21),
('Ajay', 'ajay@gmail.com', 22);
```

### View the Data

```sql
SELECT * FROM Student;
```

### Expected Result

| Student_ID | Name | Email | Age | City |
|---|---|---|---|---|
| 1 | Rahul | rahul@gmail.com | 21 | Pune |
| 2 | Ajay | ajay@gmail.com | 22 | Pune |

### Notice What MySQL Did Automatically

- `Student_ID` → generated automatically because of `AUTO_INCREMENT`.
- `Name` → required because of `NOT NULL`.
- `Email` → must be unique.
- `Age` → must be 18 or above because of `CHECK`.
- `City` → automatically set to Pune because of `DEFAULT`.

---

## Best Way to Remember

**Constraints are rules that protect the database from invalid, duplicate, missing, or inconsistent data.**

| Constraint | Easy Meaning |
|---|---|
| UNIQUE | No duplicate values |
| NOT NULL | Value is mandatory |
| PRIMARY KEY | Unique identity for each row |
| FOREIGN KEY | Connects tables correctly |
| CHECK | Value must satisfy a condition |
| DEFAULT | Automatically supplies a default value |
| AUTO_INCREMENT | Automatically generates the ID |