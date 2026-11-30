# Python-MySQL Database Connectivity

## About the Project

Python-MySQL Database Connectivity is a practical project that demonstrates the integration of Python with a MySQL database.

This project explores how Python can communicate with a relational database to create databases, manage tables, insert records, retrieve information, and perform data filtering using SQL queries.

It provides hands-on experience in connecting Python applications with MySQL and managing structured data efficiently.

## Project Goals

- Understand Python and MySQL integration.
- Establish a database connection using MySQL Connector.
- Create databases and tables dynamically.
- Perform single and bulk data insertion.
- Retrieve stored information from database tables.
- Apply conditions to search and filter records.
- Execute SQL queries through Python.

## Tools & Technologies

- Python
- MySQL
- MySQL Connector
- SQL
- Jupyter Notebook

## Implementation & Operations

The following database operations are covered in this project:

1. Establishing a Python-MySQL connection.
2. Creating a database named `db_demos`.
3. Creating a table named `Person`.
4. Inserting individual records.
5. Inserting multiple records using `executemany()`.
6. Displaying records using `SELECT`.
7. Searching for specific records using SQL conditions.

## Database Design

**Database Name:** `db_demos`

**Table Name:** `Person`

| Column Name | Data Type |
|---|---|
| p_name | VARCHAR(50) |
| age | INT |
| salary | DECIMAL(8,2) |

## Getting Started

### Prerequisites

- Python installed on your system.
- MySQL Server.
- Jupyter Notebook.

### Install Required Package

```bash
pip install mysql-connector-python
```

### Execution Steps

1. Download or clone the project.
2. Open the notebook in Jupyter Notebook.
3. Configure your MySQL username and password.
4. Replace the password placeholder with your actual MySQL password.
5. Execute the notebook cells sequentially.

## Folder Structure

```text
Python-MySQL-Database-Connectivity/
│
├── Python_dbconnect_Project.ipynb
│
└── README.md
```

## Skills Demonstrated

- Python Programming
- MySQL Database Connectivity
- SQL Query Handling
- Database Creation & Management
- CRUD Fundamentals
- Data Retrieval and Filtering



---

This project reflects practical learning in Python and MySQL integration, demonstrating the ability to connect applications with databases, execute SQL operations, and manage structured information effectively.
