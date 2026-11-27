# Entity Relationship (ER) Model in DBMS

The **Entity Relationship Model (ER Model)** is a way of designing a database by identifying the data we need to store and how different pieces of data are connected.

In simple words:

**ER Model = Entities + Attributes + Relationships**

Let's understand with a college example.

---

## 1. What is an Entity?

An **entity** is a real-world object or thing about which we want to store information.

### Examples

- Student
- Teacher
- College
- Course
- Employee

For example, a Student is an entity because we want to store information about students.

![alt text](image.png)

In an ER diagram, an entity is represented by a **rectangle**.


---

## 2. What is an Attribute?

An **attribute** is a property or characteristic of an entity.

For example, a Student has:

- Student_ID
- Name
- Age
- Email
- Phone

These are attributes of the Student entity.

![alt text](image-1.png)

In an ER diagram, attributes are represented by **ovals**.

### Types of Attributes

| Attribute Type | Meaning | Example |
|---|---|---|
| Simple | Cannot be divided further | Age |
| Composite | Can be divided into smaller parts | Full Name → First Name, Last Name |
| Single-valued | Has one value | Date of Birth |
| Multi-valued | Can have multiple values | Phone Numbers |
| Derived | Calculated from another attribute | Age from Date of Birth |
| Key Attribute | Uniquely identifies an entity | Student_ID |

---

## 3. What is a Relationship?

A **relationship** describes how two or more entities are connected.

### Examples

- A Student enrolls in a Course.
- A Teacher teaches a Course.
- An Employee works in a Department.

![alt text](image-2.png)

In an ER diagram, a relationship is represented by a **diamond**.

---

## 4. Types of Relationships (Cardinality)

Cardinality describes how many records of one entity can be associated with records of another entity.

There are three common types.

### A. One-to-One (1:1)

One record in Entity A is associated with one record in Entity B.

**Example: Person and Passport**

- One person has one passport.
- One passport belongs to one person.

![alt text](image-3.png)

### B. One-to-Many (1:N)

One record in Entity A can be associated with multiple records in Entity B.

**Example: Department and Employees**

- One department has many employees.
- Each employee belongs to one department.

![alt text](image-4.png)

### C. Many-to-Many (M:N)

Multiple records in Entity A can be associated with multiple records in Entity B.

**Example: Students and Courses**

- One student can enroll in many courses.
- One course can have many students.

![alt text](image-5.png)

---

## 5. What is an ER Diagram?

An **ER Diagram (Entity Relationship Diagram)** is a visual representation of the ER Model.

It shows:

- Entities
- Attributes
- Relationships
- Cardinality (1:1, 1:N, M:N)

![alt text](image-6.png)

### Complete College Database Example

Imagine we are creating a college management system.

We identify these entities:

1. Student
2. Course
3. Teacher
4. Department

Then we define their attributes and relationships.

For example:

- Student enrolls in Course.
- Teacher teaches Course.
- Department has Teachers.

This ER diagram helps us understand the database structure before actually creating database tables.

---

## 6. Strong Entity vs Weak Entity

### Strong Entity

A **strong entity**:

- Has its own primary key.
- Can be identified independently.

Example: Student (Student_ID).

### Weak Entity

A **weak entity**:

- Cannot be uniquely identified using its own attributes alone.
- Depends on another entity for identification.

Example: A student's dependent, identified using Student_ID + Dependent_Name.

### Difference Between Strong and Weak Entity

| Strong Entity | Weak Entity |
|---|---|
| Has its own primary key | Depends on another entity for identification |
| Independent existence | Existence depends on owner entity |
| Single rectangle in ER diagram | Double rectangle in ER diagram |

---

## 7. ER Model vs Relational Model

| ER Model | Relational Model |
|---|---|
| Used for database design | Used to organize actual data |
| Uses entities | Uses tables |
| Uses attributes | Uses columns |
| Uses relationships | Uses foreign keys and related structures |
| Visual representation | Table-based representation |

**Important:** We generally design the database using an ER diagram and then convert that design into relational tables.

---

## Quick Revision

| Term | Simple Meaning |
|---|---|
| Entity | Object (Student, Teacher) |
| Attribute | Property (Name, Age) |
| Relationship | Connection between entities |
| ER Diagram | Visual representation of database design |
| Cardinality | Number of records connected |
| Strong Entity | Independent entity |
| Weak Entity | Depends on another entity |

## Important Points to Remember

1. Entity = Real-world object.
2. Attribute = Property of an entity.
3. Relationship = Connection between entities.
4. Entity is represented by a rectangle.
5. Attribute is represented by an oval.
6. Relationship is represented by a diamond.
7. Cardinality defines how entities are associated.
8. Strong entities have their own identifying key.
9. Weak entities depend on another entity for identification.
10. ER diagrams are generally created before converting the design into database tables.