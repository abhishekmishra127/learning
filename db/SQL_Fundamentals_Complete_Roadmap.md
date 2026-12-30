SQL Fundamentals – Complete Learning Roadmap
MySQL + PostgreSQL | Beginner to Advanced Foundations

Goal: Build a strong understanding of SQL fundamentals before moving into advanced SQL, MySQL internals, and PostgreSQL engineering.

How to use this document:

Study each topic in depth.
Practise every concept with SQL queries.
Test queries in both MySQL and PostgreSQL.
Write notes and save practical examples.
Complete exercises before moving to the next section.
1. Database Fundamentals
1.1 Introduction to Databases
What is data?
What is a database?
Why do we need databases?
What is a DBMS?
What is an RDBMS?
DBMS vs RDBMS
Database vs spreadsheet
File system vs database
Relational databases
Non-relational databases
SQL vs NoSQL
OLTP vs OLAP
Client-server database architecture
Database schemas
Database instances
1.2 SQL Introduction
What is SQL?
Why is SQL used?
SQL history
SQL standards
SQL syntax
SQL statements
SQL keywords
SQL identifiers
SQL comments
SQL case sensitivity
SQL statement termination
SQL execution order
Declarative vs procedural languages
SQL dialects
MySQL vs PostgreSQL SQL differences
1.3 Relational Database Concepts
What is a relation?
What is a tuple?
What is an attribute?
What is a domain?
What is a table?
What is a row?
What is a column?
Records and fields
Entity
Entity relationships
Database schema
Database constraints
Referential integrity
Entity integrity
Data integrity
1.4 Keys in Relational Databases
Primary key
Foreign key
Candidate key
Super key
Alternate key
Composite key
Unique key
Natural key
Surrogate key
Single-column primary key
Multi-column primary key
Primary key vs unique key
Natural key vs surrogate key
Foreign key relationships
Referential actions
ON DELETE CASCADE
ON DELETE SET NULL
ON UPDATE CASCADE
1.5 Database Relationships
One-to-one relationship
One-to-many relationship
Many-to-many relationship
Self-referencing relationship
Parent-child relationship
Junction tables
Associative entities
Relationship cardinality
Optional relationships
Mandatory relationships
ER diagrams
Entity identification
Relationship identification
2. SQL Commands
2.1 SQL Command Categories
DDL – Data Definition Language
CREATE
ALTER
DROP
TRUNCATE
CREATE DATABASE
CREATE TABLE
ALTER TABLE
DROP TABLE
TRUNCATE TABLE
CREATE SCHEMA
DML – Data Manipulation Language
INSERT
UPDATE
DELETE
INSERT multiple records
UPDATE with conditions
DELETE with conditions
INSERT INTO SELECT
DQL – Data Query Language
SELECT
SELECT specific columns
SELECT all columns
SELECT with conditions
SELECT with expressions
DCL – Data Control Language
GRANT
REVOKE
Database permissions
User permissions
Object-level privileges
TCL – Transaction Control Language
BEGIN
START TRANSACTION
COMMIT
ROLLBACK
SAVEPOINT
ROLLBACK TO SAVEPOINT
RELEASE SAVEPOINT
3. SQL Data Types
3.1 Numeric Data Types
SMALLINT
INTEGER / INT
BIGINT
DECIMAL
NUMERIC
FLOAT
REAL
DOUBLE PRECISION
Numeric precision
Numeric scale
Integer vs decimal
Signed vs unsigned (MySQL)
3.2 String Data Types
CHAR
VARCHAR
TEXT
TINYTEXT (MySQL)
MEDIUMTEXT (MySQL)
LONGTEXT (MySQL)
Character sets
Collations
Case sensitivity
Character length vs byte length
3.3 Date and Time Data Types
DATE
TIME
DATETIME (MySQL)
TIMESTAMP
TIMESTAMPTZ (PostgreSQL)
INTERVAL (PostgreSQL)
Time zones
UTC
Date and time precision
Daylight saving time
3.4 Other Data Types
BOOLEAN
BIT
BINARY
VARBINARY
BLOB
UUID
JSON
JSONB (PostgreSQL)
ENUM
ARRAY (PostgreSQL)
BYTEA (PostgreSQL)
3.5 Data Type Concepts
Static vs dynamic typing concepts
Implicit type conversion
Explicit type conversion
CAST
Data type compatibility
Type precision
Type storage requirements
Choosing appropriate data types
4. SQL Constraints
4.1 Basic Constraints
NOT NULL
UNIQUE
PRIMARY KEY
FOREIGN KEY
CHECK
DEFAULT
4.2 Advanced Constraint Concepts
Single-column constraints
Multi-column constraints
Composite UNIQUE constraints
Composite FOREIGN KEY
Named constraints
Adding constraints using ALTER TABLE
Removing constraints
Constraint validation
DEFERRABLE constraints (PostgreSQL)
ON DELETE actions
ON UPDATE actions
Constraint violations
Constraint enforcement
5. Basic SQL Queries
5.1 SELECT
SELECT statement
SELECT *
Selecting specific columns
Selecting expressions
Calculated columns
Column aliases
5.2 DISTINCT
DISTINCT
DISTINCT on multiple columns
Removing duplicate results
DISTINCT vs GROUP BY
5.3 WHERE
WHERE clause
Filtering records
Comparison operators
Filtering strings
Filtering numbers
Filtering dates
5.4 ORDER BY
ORDER BY
ASC
DESC
Multiple-column sorting
Sorting using aliases
NULL sorting behavior
5.5 LIMIT and OFFSET
LIMIT
OFFSET
Pagination
LIMIT with ORDER BY
Pagination with multiple columns
5.6 SQL Operators
Arithmetic operators
Comparison operators
Logical operators
AND
OR
NOT
IN
NOT IN
BETWEEN
NOT BETWEEN
LIKE
NOT LIKE
ILIKE (PostgreSQL)
IS NULL
IS NOT NULL
EXISTS
NOT EXISTS
6. SQL Functions
6.1 String Functions
CONCAT
LENGTH
CHAR_LENGTH
UPPER
LOWER
TRIM
LTRIM
RTRIM
SUBSTRING
REPLACE
LEFT
RIGHT
POSITION
LOCATE (MySQL)
STRING_AGG (PostgreSQL)
GROUP_CONCAT (MySQL)
6.2 Numeric Functions
ROUND
ABS
CEIL
FLOOR
MOD
POWER
SQRT
SIGN
TRUNC
RANDOM
RAND (MySQL)
6.3 Date and Time Functions
CURRENT_DATE
CURRENT_TIME
NOW
EXTRACT
DATE_FORMAT (MySQL)
DATEDIFF (MySQL)
DATE_ADD (MySQL)
DATE_SUB (MySQL)
DATE_TRUNC (PostgreSQL)
AGE (PostgreSQL)
TO_CHAR (PostgreSQL)
TO_DATE (PostgreSQL)
INTERVAL
Time zone conversion
6.4 NULL Handling Functions
COALESCE
NULLIF
IFNULL (MySQL)
ISNULL (MySQL)
NULL handling in calculations
NULL handling in comparisons
NULL handling in aggregates
6.5 Aggregate Functions
COUNT
SUM
AVG
MIN
MAX
COUNT(*)
COUNT(DISTINCT)
Aggregate functions with NULL
Multiple aggregate functions
7. Intermediate SQL
7.1 GROUP BY
GROUP BY
Grouping by one column
Grouping by multiple columns
GROUP BY with aggregate functions
GROUP BY with expressions
GROUP BY with NULL values
7.2 HAVING
HAVING
HAVING with COUNT
HAVING with SUM
HAVING with AVG
WHERE vs HAVING
Multiple HAVING conditions
7.3 SQL Joins
INNER JOIN
LEFT JOIN
RIGHT JOIN
FULL OUTER JOIN (PostgreSQL)
FULL OUTER JOIN emulation (MySQL)
CROSS JOIN
SELF JOIN
Multiple table joins
Joining three or more tables
ON vs WHERE
USING clause
Join cardinality
Handling duplicates in joins
Handling NULL values in joins
7.4 Subqueries
Scalar subqueries
Single-row subqueries
Multiple-row subqueries
Nested subqueries
Correlated subqueries
Non-correlated subqueries
Subqueries in SELECT
Subqueries in FROM
Subqueries in WHERE
EXISTS
NOT EXISTS
ANY
ALL
IN vs EXISTS
Subquery vs JOIN
7.5 Set Operations
UNION
UNION ALL
INTERSECT
EXCEPT
Column compatibility
Data type compatibility
Duplicate elimination
UNION vs UNION ALL
7.6 Conditional Expressions
CASE WHEN
Simple CASE
Searched CASE
Nested CASE
Conditional aggregation
COALESCE
NULLIF
8. Advanced SQL Fundamentals
8.1 Common Table Expressions
WITH clause
Basic CTE
Multiple CTEs
CTE chaining
CTE with JOIN
CTE with aggregation
CTE vs subquery
Recursive CTEs
8.2 Window Functions
OVER()
PARTITION BY
Window ORDER BY
ROW_NUMBER()
RANK()
DENSE_RANK()
NTILE()
LAG()
LEAD()
FIRST_VALUE()
LAST_VALUE()
Running totals
Moving averages
Top N per group
8.3 Advanced Query Patterns
Conditional aggregation
Deduplication
Gaps and islands
Date series analysis
Month-over-month analysis
Year-over-year analysis
Pagination
Keyset pagination
Pivoting data
Anti joins
Semi joins
9. Transactions and ACID
9.1 Transaction Fundamentals
What is a transaction?
BEGIN
START TRANSACTION
COMMIT
ROLLBACK
SAVEPOINT
Transaction boundaries
Auto-commit behavior
9.2 ACID Properties
Atomicity
Consistency
Isolation
Durability
Real-world ACID examples
Transaction failure scenarios
9.3 Isolation Levels
Read Uncommitted
Read Committed
Repeatable Read
Serializable
Dirty reads
Non-repeatable reads
Phantom reads
Serialization anomalies
9.4 Locking Fundamentals
What are database locks?
Shared locks
Exclusive locks
Row-level locks
Table-level locks
Deadlocks
Lock conflicts
Lock waiting
FOR UPDATE
FOR SHARE
10. Database Design Fundamentals
10.1 Database Modeling
Requirements analysis
Entity identification
Attribute identification
Relationship identification
ER diagrams
Logical data modeling
Physical data modeling
Cardinality
Optional vs mandatory relationships
10.2 Normalization
First Normal Form (1NF)
Second Normal Form (2NF)
Third Normal Form (3NF)
Boyce-Codd Normal Form (BCNF)
Fourth Normal Form (4NF)
Fifth Normal Form (5NF)
Functional dependencies
Partial dependencies
Transitive dependencies
Update anomalies
Insert anomalies
Delete anomalies
10.3 Denormalization
What is denormalization?
Why denormalization is needed
Read vs write trade-offs
Redundant data
Summary tables
Data consistency
Materialized views
10.4 Schema Design
Naming conventions
Primary key strategies
Foreign key strategies
Natural vs surrogate keys
UUID vs BIGINT
Composite keys
Audit columns
Soft deletes
Temporal data
Multi-tenant schema concepts
11. MySQL and PostgreSQL Fundamentals Comparison
11.1 SQL Compatibility
SQL syntax differences
Data type differences
String function differences
Numeric function differences
Date function differences
NULL handling differences
Join differences
Set operation support
CTE differences
Window function differences
11.2 MySQL Fundamentals
MySQL architecture overview
MySQL database and schema concepts
MySQL storage engines
InnoDB fundamentals
MyISAM fundamentals
AUTO_INCREMENT
MySQL constraints
MySQL transactions
MySQL SQL modes
ONLY_FULL_GROUP_BY
11.3 PostgreSQL Fundamentals
PostgreSQL architecture overview
PostgreSQL database clusters
Database vs schema
PostgreSQL data types
SERIAL and IDENTITY
PostgreSQL constraints
PostgreSQL transactions
PostgreSQL extensions
PostgreSQL system catalogs
PostgreSQL SQL features
12. Practical Projects
Beginner Projects
Student Management Database
Library Management Database
Employee Management Database
Intermediate Projects
E-commerce Database
Banking Database
Inventory Management Database
Hospital Management Database
Advanced SQL Projects
Sales Analytics Database
Customer Retention Analysis
Employee Performance Analysis
Monthly Revenue Reporting
Customer Transaction Analysis
Project Requirements

For each project:

Design the database schema
Create tables
Define primary keys
Define foreign keys
Apply constraints
Insert sample records
Write CRUD queries
Write JOIN queries
Write aggregate queries
Write subqueries
Write CTEs
Write window functions
Implement transactions
Test edge cases
Test in MySQL
Test in PostgreSQL
Document the project
13. Final SQL Fundamentals Checklist
Database Concepts
Understand DBMS and RDBMS
Understand relational databases
Understand tables, rows and columns
Understand keys
Understand relationships
Understand constraints
SQL Commands
Master DDL
Master DML
Master DQL
Understand DCL
Master TCL
SQL Queries
Write SELECT queries
Filter records
Sort records
Use operators
Use functions
Perform aggregations
Write JOINs
Write subqueries
Write CTEs
Write window functions
Database Design
Design relational schemas
Understand normalization
Apply constraints
Design relationships
Understand indexing fundamentals
Transactions
Understand ACID
Understand transaction commands
Understand isolation levels
Understand locking basics
Understand deadlocks
Database Comparison
Practise SQL in MySQL
Practise SQL in PostgreSQL
Understand syntax differences
Understand data type differences
Understand function differences
Build projects in both databases
14. Learning Completion Criteria

Do not consider a topic complete simply because you have watched a tutorial.

For every topic:

Understand what it is.
Understand why it exists.
Learn the syntax.
Understand how it works internally at an appropriate level.
Write queries independently.
Test queries with different datasets.
Understand edge cases.
Compare MySQL and PostgreSQL behavior.
Solve practical problems.
Save notes and examples.

Final Goal:

Become confident in SQL fundamentals and develop a strong foundation for advanced MySQL and PostgreSQL database engineering.
