# SQL Functions

SQL functions are built-in operations that perform calculations, manipulate text, or process values and return a result.

Functions can be used inside `SELECT` statements.

## 1. ABS() – Absolute Value

`ABS()` returns the positive value of a number, removing its negative sign.

**Syntax:**
```sql
ABS(number)
```

**Example:**
```sql
SELECT ABS(-25) AS Result;
```

**Output:**

| Result |
|---:|
| 25 |

Another example:
```sql
SELECT Name, ABS(Fare - 100) AS Fare_Difference
FROM train;
```

**Remember:** ABS() always returns a non-negative value.

---

## 2. ROUND() – Round a Number

`ROUND()` rounds a number to the specified number of decimal places.

**Syntax:**
```sql
ROUND(number, decimal_places)
```

**Example:**
```sql
SELECT ROUND(25.678, 2) AS Result;
```

**Output:**

| Result |
|---:|
| 25.68 |

More examples:
```sql
SELECT ROUND(25.678, 1);  -- 25.7
SELECT ROUND(25.678, 0);  -- 26
SELECT ROUND(25.678);     -- 26
```

**Remember:** The second argument specifies how many decimal places to keep.

---

## 3. CEIL() – Round Up

`CEIL()` (also written as `CEILING()`) returns the smallest integer greater than or equal to the given number.

**Syntax:**
```sql
CEIL(number)
```

**Example:**
```sql
SELECT CEIL(25.2) AS Result;
```

**Output:**

| Result |
|---:|
| 26 |

More examples:
```sql
SELECT CEIL(25.1);  -- 26
SELECT CEIL(25.9);  -- 26
SELECT CEIL(25.0);  -- 25
```

**Remember:** CEIL() rounds towards positive infinity.

---

## 4. FLOOR() – Round Down

`FLOOR()` returns the largest integer less than or equal to the given number.

**Syntax:**
```sql
FLOOR(number)
```

**Example:**
```sql
SELECT FLOOR(25.9) AS Result;
```

**Output:**

| Result |
|---:|
| 25 |

More examples:
```sql
SELECT FLOOR(25.1);  -- 25
SELECT FLOOR(25.9);  -- 25
SELECT FLOOR(25.0);  -- 25
```

**Remember:** FLOOR() rounds towards negative infinity.

### ROUND vs CEIL vs FLOOR

| Function | Example | Result |
|---|---:|---:|
| `ROUND()` | 25.6 | 26 |
| `CEIL()` | 25.1 | 26 |
| `FLOOR()` | 25.9 | 25 |

---

## 5. UPPER() – Convert to Uppercase

`UPPER()` converts all characters in a string into uppercase.

**Syntax:**
```sql
UPPER(string)
```

**Example:**
```sql
SELECT UPPER('titanic') AS Result;
```

**Output:**

| Result |
|---|
| TITANIC |

Using a table:
```sql
SELECT UPPER(Name) AS Passenger_Name
FROM train;
```

Converts passenger names into uppercase.

---

## 6. LOWER() – Convert to Lowercase

`LOWER()` converts all characters in a string into lowercase.

**Syntax:**
```sql
LOWER(string)
```

**Example:**
```sql
SELECT LOWER('TITANIC') AS Result;
```

**Output:**

| Result |
|---|
| titanic |

Using a table:
```sql
SELECT LOWER(Name) AS Passenger_Name
FROM train;
```

Converts passenger names into lowercase.

### UPPER vs LOWER

| UPPER() | LOWER() |
|---|---|
| Converts to uppercase | Converts to lowercase |
| `'hello'` → `HELLO` | `'HELLO'` → `hello` |

---

## 7. CONCAT() – Combine Strings

`CONCAT()` combines two or more strings into a single string.

**Syntax:**
```sql
CONCAT(string1, string2, ...)
```

**Example:**
```sql
SELECT CONCAT('Hello', ' ', 'World') AS Result;
```

**Output:**

| Result |
|---|
| Hello World |

Using a table:
```sql
SELECT CONCAT(Name, ' - ', Sex) AS Passenger_Details
FROM train;
```

Combines passenger name and sex into one column.

Another example:
```sql
SELECT CONCAT('Passenger ID: ', PassengerId) AS Details
FROM train;
```

**Remember:** CONCAT() combines values without automatically adding spaces. Add spaces manually when needed.

---

## 8. LENGTH() – Find String Length

`LENGTH()` returns the length of a string in bytes in MySQL.

**Syntax:**
```sql
LENGTH(string)
```

**Example:**
```sql
SELECT LENGTH('Titanic') AS Result;
```

**Output:**

| Result |
|---:|
| 7 |

Using a table:
```sql
SELECT Name, LENGTH(Name) AS Name_Length
FROM train;
```

Returns the byte length of each passenger's name.

**Important:** In MySQL:

- `LENGTH()` returns the number of bytes.
- `CHAR_LENGTH()` returns the number of characters.

For ordinary English text, these usually give the same result.

---

## 9. SUBSTR() – Extract Part of a String

`SUBSTR()` extracts a portion of a string based on its starting position and the number of characters to extract.

**Syntax:**
```sql
SUBSTR(string, start, length)
```

Where:

- `string` – The original text.
- `start` – Position from which extraction begins.
- `length` – Number of characters to extract.

**Example:**
```sql
SELECT SUBSTR('Titanic', 1, 3) AS Result;
```

**Output:**

| Result |
|---|
| Tit |

Explanation:

- Original string: `Titanic`
- Start position: `1`
- Number of characters: `3`
- Result: `Tit`

More examples:
```sql
SELECT SUBSTR('Titanic', 1, 4);  -- Tita
SELECT SUBSTR('Titanic', 3, 3);  -- tan
SELECT SUBSTR('Titanic', 4, 2);  -- an
```

Using a table:
```sql
SELECT Name, SUBSTR(Name, 1, 5) AS Short_Name
FROM train;
```

Extracts the first five characters of each passenger's name.

**Important:**

- MySQL string positions start at `1`, not `0`.
- Negative starting positions count from the end of the string.
- The third argument is the number of characters, not the ending position.

Example:
```sql
SELECT SUBSTR('Titanic', -3, 3);
```

Output: `nic`

---

## Quick SQL Functions Revision Sheet

| Function | Purpose | Example |
|---|---|---|
| `ABS()` | Returns absolute value | `ABS(-25)` → 25 |
| `ROUND()` | Rounds a number | `ROUND(25.678, 2)` → 25.68 |
| `CEIL()` | Rounds up | `CEIL(25.2)` → 26 |
| `FLOOR()` | Rounds down | `FLOOR(25.9)` → 25 |
| `UPPER()` | Converts to uppercase | `UPPER('hello')` → HELLO |
| `LOWER()` | Converts to lowercase | `LOWER('HELLO')` → hello |
| `CONCAT()` | Combines strings | `CONCAT('Hello','World')` |
| `LENGTH()` | Returns length in bytes | `LENGTH('Titanic')` → 7 |
| `SUBSTR()` | Extracts part of a string | `SUBSTR('Titanic',1,3)` → Tit |

**Note:** All examples use MySQL syntax.