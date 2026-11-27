# SQL vs NoSQL

## 1. What is SQL?

**SQL (Structured Query Language)** databases store data in tables consisting of rows and columns.

They are generally called **relational databases** because tables can be related to each other.

### Example: Movies table

| id | name | year | rating |
|---:|---|---:|---:|
| 1 | Inception | 2010 | 8.8 |
| 2 | Interstellar | 2014 | 8.7 |
| 3 | Titanic | 1997 | 7.9 |

You work with data using SQL queries.

```sql
SELECT *
FROM movies
WHERE rating > 8;
```

**Popular SQL databases:**

- MySQL
- MariaDB
- PostgreSQL
- Microsoft SQL Server
- Oracle Database

---

## 2. What is NoSQL?

**NoSQL (Not Only SQL)** databases use data models other than traditional relational tables, or provide non-relational ways of storing data.

They are often designed for flexible data structures, large-scale data, or specific types of workloads.

For example, the same movie data could be stored as a document:

```json
{
  "name": "Inception",
  "year": 2010,
  "rating": 8.8,
  "actors": ["Leonardo DiCaprio", "Tom Hardy"],
  "genre": ["Sci-Fi", "Thriller"]
}
```

Unlike traditional SQL tables, document databases can store nested data and arrays directly inside a document.

**Popular NoSQL databases:**

- MongoDB (Document database)
- Redis (Key-value database)
- Cassandra (Wide-column database)
- Neo4j (Graph database)

---

## 3. SQL vs NoSQL

| Feature | SQL | NoSQL |
|---|---|---|
| Data storage | Tables (rows & columns) | Documents, key-value, graphs, etc. |
| Structure | Usually predefined schema | Often flexible schema |
| Relationships | Easily handled using joins | Depends on database; often handled differently |
| Query language | SQL | Varies by database |
| Data consistency | Strong consistency commonly supported | Varies by database |
| Scaling | Often vertical, also supports horizontal scaling | Often designed for horizontal scaling |
| Best suited for | Structured, relational data | Flexible, large-scale or specialized data |

---

## 4. Simple Example

Imagine you're building an e-commerce application.

### SQL approach (MySQL)

You store data in separate tables.

**Users**

| id | name |
|---:|---|
| 1 | Rahul |
| 2 | Amit |

**Orders**

| order_id | user_id | product |
|---:|---:|---|
| 101 | 1 | Laptop |
| 102 | 1 | Mouse |
| 103 | 2 | Keyboard |

You connect the tables using `user_id`.

```sql
SELECT u.name, o.product
FROM users u
JOIN orders o ON u.id = o.user_id;
```

Here, the `JOIN` connects users with their respective orders.

### NoSQL approach (MongoDB)

You might store a user's orders inside their document.

```json
{
  "user_id": 1,
  "name": "Rahul",
  "orders": [
    {
      "order_id": 101,
      "product": "Laptop"
    },
    {
      "order_id": 102,
      "product": "Mouse"
    }
  ]
}
```

Here, the user's information and orders can be stored together in one document.

---

## 5. When to use which?

### Use SQL when:

- Data has a clear structure.
- You have relationships between tables.
- You need complex queries and joins.
- You need reliable transactions, such as banking or payments.

### Use NoSQL when:

- Data structure changes frequently.
- You work with nested or semi-structured data.
- You need a database designed for a particular workload or large-scale distributed storage.
- Your application benefits from storing related data together.

---

### Easy way to remember

> **SQL = Structured tables + relationships**

> **NoSQL = Flexible data models + different ways of storing data**

Neither is universally better. The right choice depends on your application and the type of data you need to store.