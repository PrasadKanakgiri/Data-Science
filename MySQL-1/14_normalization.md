# SQL Notes – Normalization

## 1. What is Normalization?

**Normalization** is the process of organizing data into multiple tables to:

- Reduce duplicate data (redundancy).
- Avoid data inconsistency.
- Make inserting, updating, and deleting data easier.
- Maintain relationships between tables.

In simple words, **normalization means organizing data properly so we don't store the same information unnecessarily.**

---

## 2. Why do we need Normalization?

Suppose we have one table storing student and course information:

| student_id | student_name | course | instructor |
|---:|---|---|---|
| 1 | Rahul | SQL | Amit |
| 1 | Rahul | Python | Neha |
| 2 | Priya | SQL | Amit |
| 2 | Priya | Python | Neha |

Notice that Rahul's name is repeated, Priya's name is repeated, and instructors are repeated.

This creates problems:

- **Update problem:** If Amit's name changes, we have to update multiple rows.
- **Insert problem:** We cannot easily add a course until a student enrolls in it.
- **Delete problem:** Deleting the last student enrolled in a course may also remove the course information.

Normalization helps solve these problems by splitting the data into related tables.

---

## 3. First Normal Form (1NF)

A table is in **1NF (First Normal Form)** when:

- Each cell contains a single value (atomic value).
- There are no multiple values stored inside one cell.
- There are no repeating groups of columns.

### Not in 1NF

| student_id | name | courses |
|---:|---|---|
| 1 | Rahul | SQL, Python |
| 2 | Priya | SQL, Java |

The `courses` column contains multiple values in a single cell.

### In 1NF

| student_id | name | course |
|---:|---|---|
| 1 | Rahul | SQL |
| 1 | Rahul | Python |
| 2 | Priya | SQL |
| 2 | Priya | Java |

Now each cell contains only one value.

**Remember:** One cell = one value.

---

## 4. Second Normal Form (2NF)

A table is in **2NF** when:

1. It is already in 1NF.
2. Every non-key column depends on the entire primary key, not just part of it.

2NF mainly matters when a table has a **composite primary key** (a primary key made of multiple columns).

### Example – Not in 2NF

Suppose our table has a composite primary key `(student_id, course_id)`.

| student_id | course_id | student_name | course_name |
|---:|---:|---|---|
| 1 | 101 | Rahul | SQL |
| 1 | 102 | Rahul | Python |
| 2 | 101 | Priya | SQL |

Here:

- `student_name` depends only on `student_id`.
- `course_name` depends only on `course_id`.
- But the primary key is `(student_id, course_id)`.

Therefore, some columns depend only on part of the primary key. This is called **partial dependency**.

### Convert into 2NF

Split the table into 3 tables.

**Students**

| student_id | student_name |
|---:|---|
| 1 | Rahul |
| 2 | Priya |

**Courses**

| course_id | course_name |
|---:|---|
| 101 | SQL |
| 102 | Python |

**Enrollments**

| student_id | course_id |
|---:|---:|
| 1 | 101 |
| 1 | 102 |
| 2 | 101 |

Now student details are stored in the Students table, course details in the Courses table, and enrollment information in the Enrollments table.

**Remember:** 2NF = 1NF + no partial dependency.

---

## 5. Third Normal Form (3NF)

A table is in **3NF** when:

1. It is already in 2NF.
2. Non-key columns depend on the key, not on other non-key columns.

### Example – Not in 3NF

| student_id | student_name | dept_id | dept_name |
|---:|---|---:|---|
| 1 | Rahul | 10 | Computer |
| 2 | Priya | 20 | IT |
| 3 | Amit | 10 | Computer |

Here:

- `student_id` → `student_name`, `dept_id`
- `dept_id` → `dept_name`

So `dept_name` depends on `dept_id`, not directly on `student_id`.

This is called **transitive dependency**.

### Convert into 3NF

Split into two tables.

**Students**

| student_id | student_name | dept_id |
|---:|---|---:|
| 1 | Rahul | 10 |
| 2 | Priya | 20 |
| 3 | Amit | 10 |

**Departments**

| dept_id | dept_name |
|---:|---|
| 10 | Computer |
| 20 | IT |

Now department names are stored only once.

**Remember:** 3NF = 2NF + no transitive dependency.

---

## 6. Quick Revision

| Normal Form | Rule |
|---|---|
| 1NF | Each cell contains a single value |
| 2NF | No partial dependency |
| 3NF | No transitive dependency |

### Easy way to remember

- **1NF:** No multiple values in a cell.
- **2NF:** Depend on the whole key.
- **3NF:** Depend on the key, not another non-key column.

Normalization helps keep a database organized, reduces unnecessary duplication, and prevents data inconsistencies.