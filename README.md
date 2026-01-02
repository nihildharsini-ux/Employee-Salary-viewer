Employee salary viewer

Objective:
To retrieve and display the salary of an employee using their employee ID through a JDBC program.

Description:
The user enters an employee ID, and the system retrieves the employee's salary from the database. Demonstrates SELECT queries, ResultSet processing, and Java console interaction. 

Java:
•	Basic console input
•	JDBC connection
•	ResultSet reading

JDBC Concepts:
•	Parameterized SELECT
•	ResultSet getInt(), getDouble(), getString()
•	Handling "Record not found" cases

Database SQL:
CREATE DATABASE companydb;
USE companydb;

CREATE TABLE employees (
    emp_id INT PRIMARY KEY,
    emp_name VARCHAR(50),
    salary DOUBLE,
    department VARCHAR(50)
);
