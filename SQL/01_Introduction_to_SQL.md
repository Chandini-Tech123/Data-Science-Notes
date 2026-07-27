# Introduction to SQL

## What is Data?

Data is a collection of raw facts or information that describes the properties (attributes) of an entity.

### Entity
An entity is a real-world object, person, place, or thing about which data is stored.

### Attributes
Attributes are the properties or characteristics of an entity.

### Example

**Entity:** Student

| Attribute | Value |
|----------|-------|
| Name | Ajay |
| Age | 21 |
| Date of Birth | 21-Nov-2001 |
| Height | 5 ft |
| Weight | 50 kg |
| Gender | Male |

---

## What is a Database?

A database is an organized collection of data that allows us to store, manage, and retrieve information efficiently.

### Advantages

- Stores large amounts of data
- Organizes data systematically
- Enables quick retrieval of information
- Reduces data redundancy
- Improves data security

---

## CRUD Operations

The four basic operations performed on a database are:

| Operation | Description |
|-----------|-------------|
| Create | Insert new records into the database |
| Read | Retrieve data from the database |
| Update | Modify existing records |
| Delete | Remove records from the database |

---

## What is DBMS?

**DBMS (Database Management System)** is software used to create, store, organize, maintain, and manage databases.

Examples:
- Oracle Database
- MySQL
- Microsoft SQL Server
- PostgreSQL

### Features of DBMS

- Provides security for stored data
- Supports user authorization
- Stores data in files
- Uses query languages to communicate with the database
- Maintains data consistency

---

## Relational Model

The Relational Model stores data in the form of rows and columns.

It was introduced by **Dr. Edgar F. Codd (E. F. Codd)** in 1970.

```
DBMS → Relational Model → RDBMS
```

---

## Table

A table is a collection of related data organized into rows and columns.

### Example

| Student_ID | Name | Age |
|------------|------|-----|
| 101 | Ajay | 21 |
| 102 | Priya | 22 |

---

## Row (Record / Tuple)

A row represents one complete record in a table.

Example:

| Student_ID | Name | Age |
|------------|------|-----|
| 101 | Ajay | 21 | ← One Row

---

## Column (Field / Attribute)

A column represents a specific attribute of an entity.

Example:

| Student_ID | Name | Age |
|------------|------|-----|

Here:
- Student_ID → Column
- Name → Column
- Age → Column

---

## Cell

A cell is the intersection of a row and a column.

Example:

| Student_ID | Name | Age |
|------------|------|-----|
| 101 | Ajay | **21** |

Here, **21** is a cell.

---

## What is RDBMS?

**RDBMS (Relational Database Management System)** is a database management system that stores data in the form of related tables.

It uses **SQL (Structured Query Language)** to communicate with the database.

### Features of RDBMS

- Stores data in tables
- Supports relationships between tables
- Maintains data integrity
- Provides security and authorization
- Reduces data redundancy

### Examples

- Oracle Database
- MySQL
- Microsoft SQL Server
- PostgreSQL
