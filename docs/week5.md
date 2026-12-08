# Database Design & Implementation

## Database

Databases are used to permanently store data, which is often required in a full-stack web application. Databases typically run on their own servers, separate from the backend application. Communication between the backend and the database server is handled through a database driver or client library using a database-specific protocol (unlike HTTP requests).

### Relational Database

A relational database stores data in tables that are related to each other. Each row represents an entity (or record), and each column represents an attribute defined by the table's schema. The schema describes the structure of the table, including the attributes, data types, and constraints, and is often documented in a data dictionary.

Non-relational (NoSQL) databases do not require a strict, fixed schema and often store data in formats such as JSON documents or graphs. NoSQL databases are out of scope for ISD.

### SQLite

SQLite is a lightweight SQL database that does not require a dedicated database server. It stores the entire database in a single file, which makes it suitable for the development stage of software.

The Python module `sqlite3` provides methods to connect to a SQLite database, create tables, and perform CRUD operations.

``` python
import sqlite3
import os

BASE_DIR = os.path.dirname(os.path.abspath(__file__))
DB_NAME = os.path.join(BASE_DIR, "../../db/", "app.db")

def get_connection():
    conn = sqlite3.connect(DB_NAME)
    conn.row_factory = sqlite3.Row
    return conn
```

`conn.row_factory = sqlite3.Row` returns dictionary-like rows. Fields can be accessed with `u["name"]` and `u["email"]`.

> Creating a table

``` python
conn = get_connection()
cursor = conn.cursor()
cursor.execute("""
    CREATE TABLE IF NOT EXISTS users (
        id INTEGER PRIMARY KEY AUTOINCREMENT,
        name TEXT NOT NULL,
        email TEXT NOT NULL UNIQUE,
        password TEXT NOT NULL,
        gender TEXT,
        favcol TEXT
    )
""")
conn.commit()
```

`cursor = conn.cursor()` creates a cursor for the connection. `conn.commit()` applies changes made during a transaction. If `conn.close()` is called without committing, SQLite rolls back uncommitted changes.

In `db_init.py`, `CREATE TABLE IF NOT EXISTS` creates the table when it does not already exist. `INSERT OR IGNORE` adds initial records without replacing an existing record.

``` python
cursor.execute("""
    INSERT OR IGNORE INTO users (name, email, password, gender, favcol)
    VALUES (?, ?, ?, ?, ?)
""", ("YH", "yh@email.com", "pw", "f", "yellow"))
conn.commit()
```

> Think: How would you design your tests when testing databases? Choices include temporarily or permanently changing the database state.

## Database Design

### Primary Key & Foreign Key

A primary key uniquely identifies each row in a table; it is `UNIQUE` and `NOT NULL`.

A foreign key links one table to another; it is a column that refers to a primary key in another table.

### Data Types & Constraints

Data types define what kind of data can go into a column, e.g., `INT`, `VARCHAR/TEXT`, `DATE`, `BOOLEAN`.

> Common constraints

| Constraint | Description |
|----|----------|
| PRIMARY KEY | unique + required |
| FOREIGN KEY | must match an existing primary key in another table |
| NOT NULL | cannot be empty |
| UNIQUE | no duplicate values |
| CHECK | must satisfy a condition |
| DEFAULT | use the default value if none is provided |

### No Multi-Valued Fields

Referred to as *First Normal Form (1NF)* in database design theory.

> Bad: multi-valued cells

| Student | Subjects |
|---|---------|
| Alice | Math, Science |
| Bob | English |

> Bad: repeating column names

| Student | Subject1 | Subject2 |
|---|-------|-------|
| Alice | Math | Science |
| Bob | English | Literature |

> Good: only single-valued cells

| Student | Subject |
|---|-------|
| Alice | Math |
| Alice | Science |
| Bob | English |

### Entity-Relationship Diagram (ERD)

Relationships between tables can be expressed using an Entity-Relationship Diagram (ERD).

> Many-to-many relationships

For subject enrolment, one student can enrol in multiple subjects, and one subject can have multiple students. Introduce a junction table to store the mappings, with a compound key containing the primary keys of both tables.

> Workshop case study

There is a one-to-many relationship between projects and students. A project can have multiple students allocated, and a student can be uniquely assigned to a project. The sample source code creates an `Allocations` table to store unique student-project pairs and can include additional columns, such as a role.

For simplicity, the admin details are hard-coded in `models/admin.py`, not stored in the database.

### Data Flow Diagram (DFD)

A DFD illustrates the flow of data in a system. It focuses on processes, data stores, and data flows, not implementation. Use arrows to show the direction of data movement.
