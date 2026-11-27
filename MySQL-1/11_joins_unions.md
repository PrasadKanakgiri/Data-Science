# SQL Notes – JOINs, UNION & UNION ALL

We will use the `users`, `membership`, and `groups` tables.

## 1. CROSS JOIN (Cartesian Product)

Returns every possible combination of rows from two tables.

**Syntax:**
```sql
SELECT *
FROM table1
CROSS JOIN table2;
```

**Example:**
```sql
SELECT u.name, g.gname
FROM users u
CROSS JOIN groups g;
```

There are 4 users and 4 groups, so \(4 \times 4 = 16\) rows.

**Output:**

| name | gname |
|---|---|
| Nitish | GROUP1 |
| Nitish | GROUP2 |
| Nitish | GROUP3 |
| Nitish | GROUP7 |
| Ankita | GROUP1 |
| Ankita | GROUP2 |
| Ankita | GROUP3 |
| Ankita | GROUP7 |
| Neha | GROUP1 |
| Neha | GROUP2 |
| Neha | GROUP3 |
| Neha | GROUP7 |
| Radhika | GROUP1 |
| Radhika | GROUP2 |
| Radhika | GROUP3 |
| Radhika | GROUP7 |

**Use:** To generate every possible combination of rows from two tables.

---

## 2. INNER JOIN

Returns only the rows that have matching values in both tables.

**Syntax:**
```sql
SELECT *
FROM table1
INNER JOIN table2
ON table1.column = table2.column;
```

**Example:**
```sql
SELECT *
FROM users u
JOIN membership m ON u.id = m.uid;
```

**Output:**

| name | mid | gid | uid |
|---|---:|---:|---:|
| Nitish | 1 | 1 | 1 |
| Nitish | 5 | 2 | 1 |
| Nitish | 7 | 3 | 1 |
| Nitish | 9 | 4 | 1 |
| Ankita | 2 | 1 | 2 |
| Neha | 3 | 1 | 3 |
| Neha | 8 | 3 | 3 |
| Radhika | 4 | 1 | 4 |
| Radhika | 6 | 2 | 4 |

**Use:** To retrieve records that have matching relationships in both tables.

---

## 3. SELF JOIN

A SELF JOIN joins a table with itself. It is used when rows in the same table are related.

**Syntax:**
```sql
SELECT *
FROM table1 A
JOIN table1 B
ON A.column = B.column;
```

**Example:** Find users and their emergency contact names.

```sql
SELECT u.name, e.name AS emergency_contact
FROM users u
JOIN users e ON u.emergency_contact = e.id;
```

**Output:**

| name | emergency_contact |
|---|---|
| Ankita | Nitish |
| Neha | Nitish |
| Radhika | Neha |

**Use:** To retrieve relationships within the same table, such as employee-manager, user-emergency contact, or parent-child relationships.

---

## 4. LEFT OUTER JOIN (LEFT JOIN)

Returns all rows from the left table and matching rows from the right table. If no match exists, the right-side columns contain `NULL`.

**Syntax:**
```sql
SELECT *
FROM table1
LEFT JOIN table2
ON table1.column = table2.column;
```

**Example:** Display all groups, including groups with no members.

```sql
SELECT *
FROM groups g
LEFT JOIN membership m ON g.gid = m.gid;
```

**Output:**

| gid (g) | gname | mid | gid (m) | uid |
|---:|---|---:|---:|---:|
| 1 | GROUP1 | 1 | 1 | 1 |
| 1 | GROUP1 | 2 | 1 | 2 |
| 1 | GROUP1 | 3 | 1 | 3 |
| 1 | GROUP1 | 4 | 1 | 4 |
| 1 | GROUP1 | 10 | 1 | 5 |
| 1 | GROUP1 | 11 | 1 | 6 |
| 2 | GROUP2 | 5 | 2 | 1 |
| 2 | GROUP2 | 6 | 2 | 4 |
| 3 | GROUP3 | 7 | 3 | 1 |
| 3 | GROUP3 | 8 | 3 | 3 |
| 7 | GROUP7 | NULL | NULL | NULL |

**Use:** To retrieve all records from the left table, including records without a matching record in the right table.

---

## 5. RIGHT OUTER JOIN (RIGHT JOIN)

Returns all rows from the right table and matching rows from the left table. If no match exists, the left-side columns contain `NULL`.

**Syntax:**
```sql
SELECT *
FROM table1
RIGHT JOIN table2
ON table1.column = table2.column;
```

**Example:** Display all membership records, even if their group doesn't exist.

```sql
SELECT *
FROM groups g
RIGHT JOIN membership m ON g.gid = m.gid;
```

**Output:**

| gid (g) | gname | mid | gid (m) | uid |
|---:|---|---:|---:|---:|
| 1 | GROUP1 | 1 | 1 | 1 |
| 1 | GROUP1 | 2 | 1 | 2 |
| 1 | GROUP1 | 3 | 1 | 3 |
| 1 | GROUP1 | 4 | 1 | 4 |
| 2 | GROUP2 | 5 | 2 | 1 |
| 2 | GROUP2 | 6 | 2 | 4 |
| 3 | GROUP3 | 7 | 3 | 1 |
| 3 | GROUP3 | 8 | 3 | 3 |
| NULL | NULL | 9 | 4 | 1 |
| 1 | GROUP1 | 10 | 1 | 5 |
| 1 | GROUP1 | 11 | 1 | 6 |

**Use:** To retrieve all records from the right table, even when there is no matching record in the left table.

---

## 6. FULL OUTER JOIN

Returns all matching and non-matching rows from both tables.

MySQL does not support `FULL OUTER JOIN` directly. We can achieve it using `LEFT JOIN`, `RIGHT JOIN` and `UNION`.

**Syntax:**
```sql
SELECT *
FROM table1
LEFT JOIN table2
ON table1.column = table2.column

UNION

SELECT *
FROM table1
RIGHT JOIN table2
ON table1.column = table2.column;
```

**Example:**
```sql
SELECT g.gid, g.gname, m.mid, m.gid, m.uid
FROM groups g
LEFT JOIN membership m ON g.gid = m.gid

UNION

SELECT g.gid, g.gname, m.mid, m.gid, m.uid
FROM groups g
RIGHT JOIN membership m ON g.gid = m.gid;
```

**Output:**

| gid (g) | gname | mid | gid (m) | uid |
|---:|---|---:|---:|---:|
| 1 | GROUP1 | 1 | 1 | 1 |
| 1 | GROUP1 | 2 | 1 | 2 |
| 1 | GROUP1 | 3 | 1 | 3 |
| 1 | GROUP1 | 4 | 1 | 4 |
| 1 | GROUP1 | 10 | 1 | 5 |
| 1 | GROUP1 | 11 | 1 | 6 |
| 2 | GROUP2 | 5 | 2 | 1 |
| 2 | GROUP2 | 6 | 2 | 4 |
| 3 | GROUP3 | 7 | 3 | 1 |
| 3 | GROUP3 | 8 | 3 | 3 |
| 7 | GROUP7 | NULL | NULL | NULL |
| NULL | NULL | 9 | 4 | 1 |

**Use:** To retrieve all records from both tables, including unmatched records from either side.

---

## 7. UNION

Combines the results of two or more `SELECT` queries and removes duplicate rows.

**Syntax:**
```sql
SELECT column1 FROM table1
UNION
SELECT column1 FROM table2;
```

**Example:** Combine user IDs and emergency contact IDs.

```sql
SELECT id AS person_id FROM users
UNION
SELECT emergency_contact FROM users;
```

**Output:**

| person_id |
|---:|
| 1 |
| 2 |
| 3 |
| 4 |
| 11 |

**Use:** To combine query results and retrieve unique records.

---

## 8. UNION ALL

Combines the results of two or more `SELECT` queries without removing duplicates.

**Syntax:**
```sql
SELECT column1 FROM table1
UNION ALL
SELECT column1 FROM table2;
```

**Example:**
```sql
SELECT id AS person_id FROM users
UNION ALL
SELECT emergency_contact FROM users;
```

**Output:**

| person_id |
|---:|
| 1 |
| 2 |
| 3 |
| 4 |
| 11 |
| 1 |
| 1 |
| 3 |

**Use:** To combine query results while retaining duplicate rows. It is generally faster than `UNION` because it does not perform duplicate elimination.

---

## 9. UNION vs UNION ALL

| UNION | UNION ALL |
|---|---|
| Removes duplicates | Keeps duplicates |
| Returns unique records | Returns all records |
| Generally slower | Generally faster |

---

## 10. JOIN vs UNION

| JOIN | UNION |
|---|---|
| Combines columns horizontally | Combines rows vertically |
| Combines related tables | Combines results of `SELECT` queries |
| Uses matching conditions with `ON` (for typical joins) | Does not require a join condition |
| Can return columns from multiple tables | `SELECT`s must have same number of columns and compatible data types |

---

## 11. Why use the dot (.) operator?

The dot specifies which table or alias a column belongs to.

**Syntax:**
```sql
table_alias.column_name
```

**Example:**
```sql
SELECT u.name, m.gid
FROM users u
JOIN membership m ON u.id = m.uid;
```

| Expression | Meaning |
|---|---|
| `u.name` | `name` column from `users` |
| `u.id` | `id` column from `users` |
| `m.uid` | `uid` column from `membership` |
| `m.gid` | `gid` column from `membership` |

Because both `groups` and `membership` have a `gid` column, writing only `gid` can cause an ambiguous-column error.

```sql
SELECT g.gid
FROM groups g
JOIN membership m ON g.gid = m.gid;
```

Here:

- `g.gid` means `gid` from `groups`.
- `m.gid` means `gid` from `membership`.

**Remember:** The dot operator identifies the table; it does not perform the JOIN.