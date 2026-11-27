# ALTER TABLE in MySQL

`ALTER TABLE` is a DDL command used to **modify the structure of an existing table without deleting the entire table.**

Using `ALTER TABLE`, we can:

1. Add columns.
2. Remove columns.
3. Modify column data types.
4. Add constraints.
5. Remove constraints.
6. Change column names.

Let's use one example throughout.

Our existing table:

```sql
CREATE TABLE student (
    student_id INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(255),
    email VARCHAR(255)
);
```

## 1. ADD COLUMN – Add a new column

Suppose you want to add an `age` column.

```sql
ALTER TABLE student
ADD COLUMN age INT;
```

Now the table has:

| student_id | name | email | age |
|---|---|---|---|
| 1 | Rahul | rahul@gmail.com | NULL |
| 2 | Ajay | ajay@gmail.com | NULL |

You can also add multiple columns:

```sql
ALTER TABLE student
ADD COLUMN city VARCHAR(100),
ADD COLUMN phone VARCHAR(15);
```

## 2. DROP COLUMN – Remove a column

Suppose you want to remove the `age` column.

```sql
ALTER TABLE student
DROP COLUMN age;
```

The age column and its stored values are removed.

**Remember:** `DROP COLUMN` removes the entire column, not just its data.

## 3. MODIFY COLUMN – Change a column's data type or properties

Suppose the `name` column is currently `VARCHAR(255)` and you want to change it to `VARCHAR(100)`.

```sql
ALTER TABLE student
MODIFY COLUMN name VARCHAR(100);
```

Another example:

```sql
ALTER TABLE student
MODIFY COLUMN age INT NOT NULL;
```

This changes the age column to `INT` and makes it mandatory.

**Remember:** `MODIFY` changes the column definition, but does not rename it.

## 4. ADD CONSTRAINT – Add a constraint

Constraints are rules applied to columns.

Let's see how to add them to an existing table.

### A. Add UNIQUE constraint

Make the email column unique:

```sql
ALTER TABLE student
ADD CONSTRAINT unique_email UNIQUE (email);
```

Now duplicate email addresses are not allowed.

### B. Add PRIMARY KEY

If the table doesn't already have a primary key:

```sql
ALTER TABLE student
ADD CONSTRAINT pk_student PRIMARY KEY (student_id);
```

This will fail if `student_id` is already the primary key, as in our original example.

### C. Add FOREIGN KEY

Suppose we create a Department table:

```sql
CREATE TABLE department (
    dept_id INT PRIMARY KEY,
    dept_name VARCHAR(100)
);
```

Add a `dept_id` column to Student:

```sql
ALTER TABLE student
ADD COLUMN dept_id INT;
```

Now add a foreign key:

```sql
ALTER TABLE student
ADD CONSTRAINT fk_department
FOREIGN KEY (dept_id)
REFERENCES department(dept_id);
```

Now student records can only refer to existing department IDs (or use `NULL` if allowed).

### D. Add CHECK constraint

Ensure student age is at least 18:

```sql
ALTER TABLE student
ADD CONSTRAINT chk_age CHECK (age >= 18);
```

### E. Add DEFAULT constraint

Set the default city to Pune:

```sql
ALTER TABLE student
ALTER COLUMN city SET DEFAULT 'Pune';
```

This is MySQL syntax for setting a column's default value.

## 5. DROP CONSTRAINT – Remove a constraint

Sometimes you want to remove an existing constraint.

### A. Remove UNIQUE constraint

```sql
ALTER TABLE student
DROP INDEX unique_email;
```

In MySQL, a `UNIQUE` constraint is implemented using a unique index, so we remove it using `DROP INDEX`.

### B. Remove FOREIGN KEY

```sql
ALTER TABLE student
DROP FOREIGN KEY fk_department;
```

### C. Remove PRIMARY KEY

```sql
ALTER TABLE student
DROP PRIMARY KEY;
```

### D. Remove CHECK constraint

```sql
ALTER TABLE student
DROP CHECK chk_age;
```

### E. Remove DEFAULT

```sql
ALTER TABLE student
ALTER COLUMN city DROP DEFAULT;
```

## 6. CHANGE COLUMN – Change a column name

Suppose you want to rename `name` to `student_name`.

```sql
ALTER TABLE student
CHANGE COLUMN name student_name VARCHAR(100);
```

Notice that we specify:

- Existing column name: `name`
- New column name: `student_name`
- Data type: `VARCHAR(100)`

**Important:** `CHANGE COLUMN` requires you to specify the column definition again.

## Quick Revision Table

| Operation | MySQL syntax |
|---|---|
| Add column | `ADD COLUMN` |
| Remove column | `DROP COLUMN` |
| Modify data type | `MODIFY COLUMN` |
| Rename column | `CHANGE COLUMN` |
| Add constraint | `ADD CONSTRAINT` |
| Remove UNIQUE | `DROP INDEX` |
| Remove FOREIGN KEY | `DROP FOREIGN KEY` |
| Remove PRIMARY KEY | `DROP PRIMARY KEY` |
| Remove CHECK | `DROP CHECK` |
| Add default | `ALTER COLUMN ... SET DEFAULT` |
| Remove default | `ALTER COLUMN ... DROP DEFAULT` |

**Important:** Before adding a `UNIQUE`, `PRIMARY KEY`, or `FOREIGN KEY` constraint, make sure the existing data satisfies that constraint. Otherwise, MySQL will reject the operation.