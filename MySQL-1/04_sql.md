# SQL Command Categories in DBMS

In DBMS, SQL commands are divided into different categories based on what they do.

The four important categories are:

1. **DDL** – Data Definition Language
2. **DML** – Data Manipulation Language
3. **TCL** – Transaction Control Language
4. **DCL** – Data Control Language

Let's understand each with simple examples.

---

## 1. DDL – Data Definition Language

DDL is used to **create, modify, and delete the structure of database objects**, such as tables.

In simple words: DDL defines how data is organized.

### Common DDL Commands

| Command | Purpose |
|---|---|
| CREATE | Creates a new table or database |
| ALTER | Modifies an existing table structure |
| DROP | Deletes a table or database |
| TRUNCATE | Removes all records from a table |
| RENAME | Changes the name of an object |

### Examples

**Create a Student table:**

```sql
CREATE TABLE Student (
    Student_ID INT,
    Name VARCHAR(50),
    Age INT
);
```

**Add a new column:**

```sql
ALTER TABLE Student
ADD Email VARCHAR(100);
```

**Delete the entire table:**

```sql
DROP TABLE Student;
```

**Remember:** DDL works with the structure of the database.

---

## 2. DML – Data Manipulation Language

DML is used to **insert, update, and delete data inside database tables.**

In simple words: DML works with the actual records.

### Common DML Commands

| Command | Purpose |
|---|---|
| INSERT | Adds new records |
| UPDATE | Modifies existing records |
| DELETE | Removes records |

### Examples

**Insert a student:**

```sql
INSERT INTO Student
VALUES (101, 'Rahul', 21);
```

**Update student age:**

```sql
UPDATE Student
SET Age = 22
WHERE Student_ID = 101;
```

**Delete a student:**

```sql
DELETE FROM Student
WHERE Student_ID = 101;
```

**Remember:** DML works with the data inside tables.

---

## 3. TCL – Transaction Control Language

TCL is used to **manage transactions in a database.**

### First, what is a transaction?

A transaction is a group of database operations treated as one logical unit of work.

**Example: Transferring ₹5,000 from Account A to Account B.**

Two operations are required:

1. Deduct ₹5,000 from Account A.
2. Add ₹5,000 to Account B.

Both operations should succeed. If one fails, we may need to undo the changes.

### Common TCL Commands

| Command | Purpose |
|---|---|
| COMMIT | Permanently saves transaction changes |
| ROLLBACK | Undoes uncommitted changes |
| SAVEPOINT | Creates a point to which we can roll back |

### Example

**Transfer ₹5,000 between accounts:**

```sql
UPDATE Account
SET Balance = Balance - 5000
WHERE Account_ID = 101;

UPDATE Account
SET Balance = Balance + 5000
WHERE Account_ID = 102;

COMMIT;
```

**If something goes wrong before committing:**

```sql
ROLLBACK;
```

This undoes the uncommitted transaction changes.

### SAVEPOINT Example

```sql
UPDATE Account
SET Balance = Balance - 1000
WHERE Account_ID = 101;

SAVEPOINT S1;

UPDATE Account
SET Balance = Balance + 1000
WHERE Account_ID = 102;

ROLLBACK TO S1;
```

This rolls back changes made after savepoint S1.

**Remember:** TCL controls transactions and helps maintain data reliability.

---

## 4. DCL – Data Control Language

DCL is used to **control access and permissions in a database.**

In simple words: DCL decides who can access or modify database objects.

### Common DCL Commands

| Command | Purpose |
|---|---|
| GRANT | Gives permissions |
| REVOKE | Removes permissions |

### Example

Suppose we have two database users:

- Admin
- Employee

We want to allow the Employee user to read the Student table.

**Give permission:**

```sql
GRANT SELECT
ON Student
TO Employee;
```

Now, if we want to remove that permission:

**Remove permission:**

```sql
REVOKE SELECT
ON Student
FROM Employee;
```

**Remember:** DCL controls database security and permissions.

---

## 5. Quick Comparison

| Category | Full Form | Main Purpose |
|---|---|---|
| DDL | Data Definition Language | Defines database structure |
| DML | Data Manipulation Language | Manipulates table data |
| TCL | Transaction Control Language | Controls transactions |
| DCL | Data Control Language | Controls permissions |

---

## Easy Way to Remember

### DDL

Create or change the table structure.

### DML

Insert, update or delete records.

### TCL

Save or undo transactions.

### DCL

Give or remove permissions.

---

## Important Points to Remember

1. DDL works with database structure.
2. DML works with actual table records.
3. TCL manages database transactions.
4. DCL manages database access and permissions.
5. COMMIT saves transaction changes.
6. ROLLBACK undoes uncommitted changes.
7. GRANT provides permissions, while REVOKE removes permissions.

---


# DELETE vs TRUNCATE vs DROP in DBMS

These three SQL commands are used to remove data or database objects, but they work differently.

Let's understand each with simple examples.

---

## 1. DELETE

**DELETE** is used to remove specific records or all records from a table.

### Example

```sql
DELETE FROM Student
WHERE Student_ID = 101;
```

This removes only the student whose ID is 101.

### To delete all records

```sql
DELETE FROM Student;
```

### Important Points

- Removes records.
- Table structure remains.
- Supports `WHERE` to delete specific records.
- Generally supports rollback before commit, depending on the database and transaction settings.

**Remember:** DELETE removes records, not the table structure.

---

## 2. TRUNCATE

**TRUNCATE** is used to remove all records from a table at once.

### Example

```sql
TRUNCATE TABLE Student;
```

### Important Points

- Removes all records.
- Table structure remains.
- Cannot use `WHERE`.
- Generally faster than deleting rows individually.
- Rollback behavior depends on the database system.

**Remember:** TRUNCATE empties the table but keeps its structure.

---

## 3. DROP

**DROP** is used to delete the entire table, including its structure and data.

### Example

```sql
DROP TABLE Student;
```

### Important Points

- Deletes all records.
- Deletes the table structure.
- The table no longer exists.
- Rollback behavior depends on the database system.

**Remember:** DROP removes the entire table.

---

## 4. Quick Comparison

| Feature | DELETE | TRUNCATE | DROP |
|---|---|---|---|
| Removes data | Yes | Yes | Yes |
| Removes structure | No | No | Yes |
| WHERE condition | Yes | No | No |
| Can remove specific rows | Yes | No | No |
| Table remains | Yes | Yes | No |
| Rollback possible | Generally yes | DB-dependent | DB-dependent |

---

## 5. Understand with an Example

Suppose your Student table contains:

| Student_ID | Name |
|---|---|
| 101 | Rahul |
| 102 | Ajay |
| 103 | Priya |

### DELETE

```sql
DELETE FROM Student
WHERE Student_ID = 101;
```

**Result:** Rahul's record is removed. Ajay and Priya remain.

### TRUNCATE

```sql
TRUNCATE TABLE Student;
```

**Result:** All student records are removed, but the empty Student table still exists.

### DROP

```sql
DROP TABLE Student;
```

**Result:** The entire Student table is removed. You cannot query it anymore.

---

## 6. Easy Way to Remember

### DELETE

Remove selected data.

Table remains.

### TRUNCATE

Empty the table.

Table remains, but all rows are removed.

### DROP

Delete the entire table.

Both data and structure are removed.

---

## 7. Interview Question

**Question:** If you execute `DELETE FROM Student;`, can you insert new records into the Student table afterward?

**Answer:** Yes!

Because DELETE removes the records, not the table structure.

The Student table still exists, so you can insert new records into it.

---

## Important Points to Remember

1. DELETE can remove specific rows using WHERE.
2. TRUNCATE removes all rows at once.
3. DROP removes the entire table.
4. DELETE and TRUNCATE preserve the table structure.
5. DROP removes both data and structure.
6. TRUNCATE and DROP do not support WHERE.
7. Rollback behavior for TRUNCATE and DROP depends on the database system.