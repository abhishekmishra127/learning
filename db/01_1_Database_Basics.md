
# 1.1 Database Basics
## SQL + MySQL + PostgreSQL Learning Roadmap

**Level:** Beginner  
**Goal:** Understand fundamental database concepts before learning SQL queries.

---

## 1. What is SQL?

SQL stands for Structured Query Language.

It is a standard language used to communicate with relational databases.

We use SQL to:
- Create databases and tables.
- Insert data.
- Retrieve data.
- Update existing data.
- Delete data.
- Manage database permissions.
- Define relationships between tables.

### Example

```sql
SELECT *
FROM employees;
```

This query retrieves all columns and records from the employees table.

### SQL is used in:
- MySQL
- PostgreSQL
- Microsoft SQL Server
- Oracle Database
- SQLite

### Important SQL Commands

| Command | Purpose |
|---|---|
| SELECT | Retrieve data |
| INSERT | Insert data |
| UPDATE | Modify data |
| DELETE | Delete data |
| CREATE | Create database objects |
| ALTER | Modify database objects |
| DROP | Remove database objects |

### Practice
1. Explain SQL in your own words.
2. Why do we need SQL?
3. What are the common SQL commands?
4. Is SQL a programming language or a query language?

---

## 2. What is DBMS?

DBMS stands for Database Management System.

It is software used to create, store, manage, retrieve, and modify data.

A DBMS acts as an interface between users or applications and stored data.

### Responsibilities of DBMS

- Store data.
- Retrieve data.
- Update data.
- Delete data.
- Manage users.
- Control access permissions.
- Maintain data integrity.
- Handle concurrent operations.
- Provide backup and recovery features.

### Examples

- MySQL
- PostgreSQL
- Oracle Database
- Microsoft SQL Server
- SQLite

### Why do we need DBMS?

Imagine storing 100,000 customer records in separate text files.

Managing, searching, updating, and protecting this information becomes difficult.

A DBMS provides a structured and reliable way to manage that information.

### Practice
1. Define DBMS.
2. What problems does DBMS solve?
3. What are the main responsibilities of DBMS?
4. Give five examples of DBMS software.

---

## 3. What is RDBMS?

RDBMS stands for Relational Database Management System.

It is a type of DBMS that organizes data into tables and supports relationships between those tables.

Tables contain rows and columns.

Relationships are commonly established using primary keys and foreign keys.

### Example

Consider an online shopping application.

**Customers Table**

| customer_id | name | email |
|---|---|---|
| 1 | Rahul | rahul@example.com |
| 2 | Priya | priya@example.com |
| 3 | Amit | amit@example.com |

**Orders Table**

| order_id | customer_id | amount |
|---|---|---|
| 101 | 1 | 2500 |
| 102 | 2 | 1800 |
| 103 | 1 | 3200 |

Here:
- customer_id in Customers identifies each customer.
- customer_id in Orders references the customer who placed the order.
- One customer can have multiple orders.

### DBMS vs RDBMS

| DBMS | RDBMS |
|---|---|
| General database management system | Relational database management system |
| May use different data models | Organizes data using relational tables |
| Relationships are not necessarily relational | Supports relationships between tables |
| Broad category | Specific category of DBMS |

### Important

MySQL and PostgreSQL are both RDBMS platforms.

### Practice
1. Define RDBMS.
2. What makes a database relational?
3. Explain DBMS vs RDBMS.
4. Why are MySQL and PostgreSQL called RDBMS?

---

## 4. Relational Database Concepts

A relational database stores information in tables.

Each table represents an entity or a particular type of information.

### Important Terminology

| Term | Meaning |
|---|---|
| Database | Organized collection of data |
| Table | Collection of related records |
| Row | One record in a table |
| Column | An attribute of a record |
| Primary key | Uniquely identifies a row |
| Foreign key | References a key in another table |
| Constraint | Rule applied to data |
| Relationship | Association between tables |
| Schema | Logical organization of database objects |

### Example

An employees table:

| employee_id | name | salary |
|---|---|---|
| 1 | Rahul | 50000 |
| 2 | Priya | 60000 |
| 3 | Amit | 45000 |

Understanding:
- Table: employees
- Columns: employee_id, name, salary
- Rows: three employee records
- Primary key: employee_id

### Practice
Identify the database, table, rows, columns, and primary key in an example of your own.

---

## 5. Tables, Rows, and Columns

### Table

A table stores related information in a structured format.

Example: students

### Row

A row represents one complete record.

Example:

```text
1, Rahul, rahul@example.com
```

### Column

A column represents a specific attribute.

Example:
- student_id
- student_name
- email

### Create a Table

```sql
CREATE TABLE students (
    student_id INT,
    student_name VARCHAR(100),
    email VARCHAR(150)
);
```

### Insert Records

```sql
INSERT INTO students
(student_id, student_name, email)
VALUES
(1, 'Rahul', 'rahul@example.com'),
(2, 'Priya', 'priya@example.com');
```

### Retrieve Records

```sql
SELECT *
FROM students;
```

### MySQL and PostgreSQL

The above SQL works in both databases.

### Practice
1. Create a students table.
2. Add five student records.
3. Retrieve all records.
4. Retrieve only student names.
5. Explain the difference between rows and columns.

---

## 6. Primary Keys

A primary key uniquely identifies every record in a table.

### Rules

- Must contain unique values.
- Cannot contain NULL values.
- A table has one primary key constraint.
- A primary key can consist of multiple columns.

### Example

```sql
CREATE TABLE employees (
    employee_id INT PRIMARY KEY,
    employee_name VARCHAR(100),
    salary DECIMAL(10,2)
);
```

### Insert Data

```sql
INSERT INTO employees
VALUES
(1, 'Rahul', 50000),
(2, 'Priya', 60000);
```

### Invalid Example

```sql
INSERT INTO employees
VALUES (1, 'Amit', 45000);
```

This fails because employee_id 1 already exists.

### Composite Primary Key

A primary key made from multiple columns.

```sql
CREATE TABLE student_courses (
    student_id INT,
    course_id INT,
    PRIMARY KEY (student_id, course_id)
);
```

### MySQL Auto Increment

```sql
CREATE TABLE employees (
    employee_id INT AUTO_INCREMENT PRIMARY KEY,
    employee_name VARCHAR(100)
);
```

### PostgreSQL Identity Column

```sql
CREATE TABLE employees (
    employee_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    employee_name VARCHAR(100)
);
```

### Practice
1. What is a primary key?
2. Can a primary key contain NULL?
3. Can a table have multiple primary key constraints?
4. What is a composite primary key?
5. Difference between AUTO_INCREMENT and IDENTITY.

---

## 7. Foreign Keys

A foreign key creates a relationship between two tables.

It references a primary key or another eligible unique key in the referenced table.

### Example

**Customers Table**

```sql
CREATE TABLE customers (
    customer_id INT PRIMARY KEY,
    customer_name VARCHAR(100)
);
```

**Orders Table**

```sql
CREATE TABLE orders (
    order_id INT PRIMARY KEY,
    customer_id INT,
    order_amount DECIMAL(10,2),

    FOREIGN KEY (customer_id)
    REFERENCES customers(customer_id)
);
```

### Insert Data

```sql
INSERT INTO customers
VALUES
(1, 'Rahul'),
(2, 'Priya');
```

```sql
INSERT INTO orders
VALUES
(101, 1, 2500),
(102, 2, 1800);
```

### Referential Integrity

A foreign key prevents inserting a non-NULL reference that does not exist in the referenced table.

For example, inserting customer_id 99 into orders fails if customer 99 does not exist.

### ON DELETE CASCADE

```sql
CREATE TABLE orders (
    order_id INT PRIMARY KEY,
    customer_id INT,
    FOREIGN KEY (customer_id)
    REFERENCES customers(customer_id)
    ON DELETE CASCADE
);
```

Deleting a referenced customer automatically deletes the associated orders.

### Other Referential Actions

- ON DELETE CASCADE
- ON DELETE SET NULL
- ON DELETE RESTRICT
- ON DELETE NO ACTION
- ON UPDATE CASCADE

### Practice
1. What is a foreign key?
2. What is referential integrity?
3. Difference between primary and foreign keys.
4. Explain ON DELETE CASCADE.
5. Create customers and orders tables with a foreign key.

---

## 8. Candidate Keys

A candidate key is a minimal set of columns that uniquely identifies each row.

A table can have multiple candidate keys.

One candidate key is selected as the primary key.

### Example

| employee_id | email | employee_name |
|---|---|---|
| 1 | a@example.com | Rahul |
| 2 | b@example.com | Priya |

Assume both employee_id and email are unique and non-NULL.

Candidate keys:
- employee_id
- email

If employee_id is selected as the primary key, email becomes an alternate key.

### Important Concepts

- Candidate key
- Primary key
- Alternate key
- Super key
- Minimality
- Uniqueness

### Practice
1. Define candidate key.
2. What is an alternate key?
3. What is a super key?
4. Difference between candidate key and primary key.

---

## 9. Composite Keys

A composite key consists of two or more columns used together to uniquely identify a record.

### Example

```sql
CREATE TABLE enrollments (
    student_id INT,
    course_id INT,
    enrollment_date DATE,

    PRIMARY KEY (student_id, course_id)
);
```

Here:
- student_id alone may not be unique.
- course_id alone may not be unique.
- Together they uniquely identify an enrollment.

### When to Use Composite Keys

- Student-course relationships.
- Order-product relationships.
- Employee-project assignments.
- Many-to-many relationship tables.

### Practice
Create a table for employees and projects where the combination of employee_id and project_id is unique.

---

## 10. Unique Keys

A UNIQUE constraint ensures that values in a column or combination of columns are unique.

### Example

```sql
CREATE TABLE users (
    user_id INT PRIMARY KEY,
    email VARCHAR(150) UNIQUE,
    username VARCHAR(100) UNIQUE
);
```

### Composite Unique Constraint

```sql
CREATE TABLE employee_departments (
    employee_id INT,
    department_id INT,

    UNIQUE (employee_id, department_id)
);
```

### Primary Key vs Unique Key

| Primary Key | Unique Key |
|---|---|
| Uniquely identifies a record | Enforces uniqueness |
| Cannot contain NULL | NULL behavior depends on database |
| One primary key constraint per table | Multiple unique constraints allowed |
| Can contain multiple columns | Can contain multiple columns |

### Important MySQL and PostgreSQL Difference

- MySQL unique indexes permit multiple NULL values.
- PostgreSQL unique constraints normally permit multiple NULL values by default.
- PostgreSQL also supports UNIQUE NULLS NOT DISTINCT for treating NULL values as equal in a unique constraint.

### Practice
1. What is a UNIQUE constraint?
2. Can a table have multiple UNIQUE constraints?
3. Compare primary key and unique key.
4. Explain composite unique constraints.

---

## 11. Constraints

Constraints are rules that maintain the correctness and integrity of database data.

### Types of Constraints

#### 1. PRIMARY KEY

Uniquely identifies a record.

#### 2. FOREIGN KEY

Maintains relationships between tables.

#### 3. UNIQUE

Prevents duplicate values.

#### 4. NOT NULL

Prevents NULL values.

#### 5. CHECK

Validates a condition.

```sql
CREATE TABLE employees (
    employee_id INT PRIMARY KEY,
    employee_name VARCHAR(100),
    salary DECIMAL(10,2)
        CHECK (salary >= 0)
);
```

#### 6. DEFAULT

Provides a default value.

```sql
CREATE TABLE users (
    user_id INT PRIMARY KEY,
    status VARCHAR(20) DEFAULT 'active'
);
```

### Multiple Constraints

```sql
CREATE TABLE employees (
    employee_id INT PRIMARY KEY,
    email VARCHAR(150) UNIQUE NOT NULL,
    salary DECIMAL(10,2) CHECK (salary >= 0),
    status VARCHAR(20) DEFAULT 'active'
);
```

### Practice
1. List all major SQL constraints.
2. Why do we need constraints?
3. Difference between CHECK and NOT NULL.
4. Create a table using all major constraints.

---

## 12. Relationships

Relationships describe how records in different tables are associated.

There are three major types.

### 12.1 One-to-One Relationship

One record in Table A is associated with one record in Table B.

Example:
- One person has one passport.
- One passport belongs to one person.

```sql
CREATE TABLE persons (
    person_id INT PRIMARY KEY,
    person_name VARCHAR(100)
);

CREATE TABLE passports (
    passport_id INT PRIMARY KEY,
    person_id INT UNIQUE NOT NULL,

    FOREIGN KEY (person_id)
    REFERENCES persons(person_id)
);
```

The UNIQUE constraint ensures that one person cannot be associated with multiple passport records.

### 12.2 One-to-Many Relationship

One record in Table A can be associated with multiple records in Table B.

Example:
- One customer can place multiple orders.
- Each order belongs to one customer.

```sql
CREATE TABLE customers (
    customer_id INT PRIMARY KEY,
    customer_name VARCHAR(100)
);

CREATE TABLE orders (
    order_id INT PRIMARY KEY,
    customer_id INT NOT NULL,

    FOREIGN KEY (customer_id)
    REFERENCES customers(customer_id)
);
```

The foreign key is placed in the many-side table.

### 12.3 Many-to-Many Relationship

Multiple records in Table A can be associated with multiple records in Table B.

Example:
- One student can enroll in multiple courses.
- One course can have multiple students.

Use a junction table.

```sql
CREATE TABLE students (
    student_id INT PRIMARY KEY,
    student_name VARCHAR(100)
);

CREATE TABLE courses (
    course_id INT PRIMARY KEY,
    course_name VARCHAR(100)
);

CREATE TABLE student_courses (
    student_id INT,
    course_id INT,

    PRIMARY KEY (student_id, course_id),

    FOREIGN KEY (student_id)
    REFERENCES students(student_id),

    FOREIGN KEY (course_id)
    REFERENCES courses(course_id)
);
```

### Relationship Comparison

| Relationship | Example | Implementation |
|---|---|---|
| One-to-One | Person-Passport | Foreign key + UNIQUE |
| One-to-Many | Customer-Orders | Foreign key on many side |
| Many-to-Many | Students-Courses | Junction table |

---

# Final Practice Exercises

Complete these exercises before moving to the next topic.

1. Create a database named company_db.
2. Create an employees table.
3. Add employee_id as the primary key.
4. Add email as a unique column.
5. Add a NOT NULL constraint to employee_name.
6. Add a CHECK constraint to salary.
7. Create a departments table.
8. Create a foreign key between employees and departments.
9. Create a student-course many-to-many relationship.
10. Create a person-passport one-to-one relationship.
11. Identify candidate keys in a sample table.
12. Create a composite primary key.
13. Explain all major database relationships.
14. Explain primary key vs foreign key.
15. Explain DBMS vs RDBMS.

---

# Completion Checklist

- [ ] Understand SQL.
- [ ] Understand DBMS.
- [ ] Understand RDBMS.
- [ ] Understand relational databases.
- [ ] Understand tables, rows, and columns.
- [ ] Understand primary keys.
- [ ] Understand foreign keys.
- [ ] Understand candidate keys.
- [ ] Understand composite keys.
- [ ] Understand unique keys.
- [ ] Understand constraints.
- [ ] Understand one-to-one relationships.
- [ ] Understand one-to-many relationships.
- [ ] Understand many-to-many relationships.
- [ ] Complete all SQL practice exercises.
- [ ] Implement examples in MySQL.
- [ ] Implement examples in PostgreSQL.

---

## Learning Resources

- MySQL Documentation: https://dev.mysql.com/doc/
- PostgreSQL Documentation: https://www.postgresql.org/docs/
- PostgreSQL Exercises: https://pgexercises.com/
- SQLBolt: https://sqlbolt.com/

## Completion Goal

You should be able to explain database fundamentals and independently create relational database tables with appropriate keys, constraints, and relationships in both MySQL and PostgreSQL.
