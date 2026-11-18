# 🗄️ Module 4: Databases and SQL


---

# 📖 Overview

Databases are used to store, organize, and manage information. Cybersecurity professionals use SQL (Structured Query Language) to retrieve and analyze database records, investigate suspicious activities, and support security-related decisions.

## 🗂️ Introduction to Databases

A database is an organized collection of information. Relational databases store data in tables consisting of rows and columns.

- **Table:** Stores related information.
- **Row:** Represents an individual record.
- **Column:** Represents a specific attribute.
- **Primary Key:** Uniquely identifies each record.
- **Foreign Key:** Connects records between related tables.

## 💻 Introduction to SQL

SQL is a programming language used to communicate with relational databases. It allows users to retrieve, filter, and organize information.

Common SQL commands include:

- `SELECT` – Retrieves data from a table.
- `FROM` – Specifies the table to query.
- `WHERE` – Filters records based on conditions.
- `ORDER BY` – Sorts query results.
- `DISTINCT` – Removes duplicate values from results.

Example:

```sql
SELECT *
FROM employees;
```

This query retrieves all columns and records from the employees table.

## 🔍 Filtering Data with SQL

The `WHERE` clause helps retrieve specific records instead of displaying an entire table.

Common operators include:

- `=` – Equal to
- `>` and `<` – Greater than and less than
- `AND` – Requires multiple conditions to be true.
- `OR` – Requires at least one condition to be true.
- `NOT` – Excludes records matching a condition.

SQL can also filter dates and numerical values.

## 🔗 Joining Multiple Tables

SQL joins combine information from two or more related tables.

- **INNER JOIN:** Returns records with matching values in both tables.
- **LEFT JOIN:** Returns all records from the left table and matching records from the right table.
- **RIGHT JOIN:** Returns all records from the right table and matching records from the left table.

Example:

```sql
SELECT employees.name, departments.department_name
FROM employees
INNER JOIN departments
ON employees.department_id = departments.department_id;
```

## 🛡️ SQL in Cybersecurity

Security analysts use SQL to investigate user accounts, examine login records, identify suspicious activities, and retrieve relevant information from security databases. Filtering and joining tables help analysts find meaningful patterns across large datasets.

---

# 📊 Key Takeaways

- Relational databases organize information into tables.
- SQL is used to communicate with databases.
- `SELECT` retrieves information from tables.
- `WHERE` filters records using specific conditions.
- SQL joins combine information from related tables.
- SQL supports cybersecurity investigations and analysis.

# 📝 Module Summary

This module introduced relational databases and SQL. It covered database structure, basic queries, filtering conditions, and joins. These skills help cybersecurity analysts retrieve and examine information required for security investigations.