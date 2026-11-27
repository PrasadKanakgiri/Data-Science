# SQL Notes – Subqueries, Independent & Dependent Queries

## 1. What is a Subquery?

A **subquery** is a query written inside another SQL query.

- **Inner query:** The query inside the brackets.
- **Outer query:** The main query that uses the result of the inner query.

**Example:**
```sql
SELECT *
FROM movies
WHERE score > (
    SELECT AVG(score)
    FROM movies
);
```

**How it works:**

1. Inner query calculates the average score of all movies.
2. Outer query selects movies whose score is greater than that average.

## 2. Independent Subquery

An **independent subquery** does not depend on the outer query.

It can execute on its own because it doesn't use any column from the outer query.

**Example:**
```sql
SELECT *
FROM movies
WHERE score > (
    SELECT AVG(score)
    FROM movies
);
```

Here, the inner query is:

```sql
SELECT AVG(score)
FROM movies;
```

- Calculates the average score independently.
- Does not need any information from the outer query.
- Its result is used by the outer query.

**Independent subquery:** The inner query can run separately.

## 3. Dependent Subquery (Correlated Subquery)

A **dependent subquery** depends on the outer query.

It uses a value from the outer query, so it cannot execute independently in its current form.

**Example: Find the highest-scoring movie in each genre.**

```sql
SELECT m.genre, m.name, m.score
FROM movies m
WHERE m.score = (
    SELECT MAX(score)
    FROM movies
    WHERE genre = m.genre
);
```

**How it works:**

Suppose the outer query is checking a movie from the Action genre.

1. Outer query gets `m.genre = 'Action'`.
2. Inner query finds the maximum score among Action movies.
3. Outer query checks whether the current movie's score matches that maximum.
4. The same process happens for other genres.

Notice this condition:

```sql
WHERE genre = m.genre
```

`m.genre` comes