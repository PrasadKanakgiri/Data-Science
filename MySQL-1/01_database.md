# Creating and Deleting a Database in MySQL

## 1. Creating a Database

The `CREATE DATABASE` command is used to create a new database in MySQL.

**Syntax:**

```sql
CREATE DATABASE database_name;
```

**Example:**

```sql
CREATE DATABASE College;
```

This creates a database named `College`.

### Creating a Database Using IF NOT EXISTS

The `IF NOT EXISTS` clause checks whether a database already exists before creating it.

- If the database does not exist, MySQL creates it.
- If the database already exists, MySQL does not create another one and gives a warning instead of an error.

**Syntax:**

```sql
CREATE DATABASE IF NOT EXISTS database_name;
```

**Example:**

```sql
CREATE DATABASE IF NOT EXISTS College;
```

This command creates `College` only if it does not already exist.

**Why use IF NOT EXISTS?**

It prevents an error when you run the same database creation command multiple times.

---

## 2. Viewing Existing Databases

The `SHOW DATABASES` command displays all databases available in MySQL.

**Syntax:**

```sql
SHOW DATABASES;
```

**Example output:**

| Database |
|---|
| College |
| Company |
| information_schema |
| mysql |
| performance_schema |

---

## 3. Selecting a Database

The `USE` command is used to select a database so that you can perform operations inside it.

**Syntax:**

```sql
USE database_name;
```

**Example:**

```sql
USE College;
```

Now, you can create tables and perform other operations inside the `College` database.

---

## 4. Deleting a Database

The `DROP DATABASE` command is used to permanently delete an existing database.

It deletes:
- The database itself.
- All tables inside the database.
- All records stored in those tables.

**Syntax:**

```sql
DROP DATABASE database_name;
```

**Example:**

```sql
DROP DATABASE College;
```

This permanently deletes the `College` database and everything inside it.

**Important:** Be careful when using `DROP DATABASE`, because it removes the entire database and its contents.

---

## 5. Deleting a Database Using IF EXISTS

The `IF EXISTS` clause checks whether a database exists before attempting to delete it.

- If the database exists, MySQL deletes it.
- If the database does not exist, MySQL does not throw an error; it gives a warning instead.

**Syntax:**

```sql
DROP DATABASE IF EXISTS database_name;
```

**Example:**

```sql
DROP DATABASE IF EXISTS College;
```

This deletes `College` if it exists. If it does not exist, the command completes without an error.

**Why use IF EXISTS?**

It prevents an error when you try to delete a database that does not exist.

---

## 6. Difference Between IF NOT EXISTS and IF EXISTS

| Clause | Used With | Purpose |
|---|---|---|
| `IF NOT EXISTS` | `CREATE DATABASE` | Creates the database only if it does not already exist. |
| `IF EXISTS` | `DROP DATABASE` | Deletes the database only if it already exists. |

### Examples

**Create a database safely:**

```sql
CREATE DATABASE IF NOT EXISTS College;
```

**Delete a database safely:**

```sql
DROP DATABASE IF EXISTS College;
```

---

## 7. Complete Example

```sql
-- Create a database if it does not exist
CREATE DATABASE IF NOT EXISTS College;

-- Display all databases
SHOW DATABASES;

-- Select the database
USE College;

-- Create a table inside the database
CREATE TABLE Student (
    Student_ID INT PRIMARY KEY,
    Name VARCHAR(50)
);

-- Delete the database if it exists
DROP DATABASE IF EXISTS College;
```

**Note:** The last command deletes the `College` database, including the `Student` table.

---

## Quick Revision

| Command | Purpose |
|---|---|
| `CREATE DATABASE College;` | Creates a database. |
| `CREATE DATABASE IF NOT EXISTS College;` | Creates a database only if it does not exist. |
| `SHOW DATABASES;` | Displays all databases. |
| `USE College;` | Selects a database. |
| `DROP DATABASE College;` | Deletes a database. |
| `DROP DATABASE IF EXISTS College;` | Deletes a database only if it exists. |

### Remember

- `CREATE` → Creates a database.
- `DROP` → Deletes a database.
- `IF NOT EXISTS` → Used to avoid errors while creating an already existing database.
- `IF EXISTS` → Used to avoid errors while deleting a database that does not exist.
- `USE` → Selects a database.

**Important:** `DROP DATABASE` is a DDL command because it changes the database structure and removes the database itself.