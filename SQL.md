### Database 
Database is an organized collection of related data where the data is stored and organized

### DBMS (database management system) & RDBMS (relational database management system)
The key difference is that RDBMS stores data in a table form, and it has relationships between tables. While DBMS stores data as file, so there will be no relationship.

### SQL and MySQL
SQL is coding language, MY SQL is a tool

### Table and View
Table is an object that consists of rows and columns to store and retrieve data whenever the user needs it. 
View is a virtual table based on an SQL statement's result set and will disappear when the current session is closed. 

### Group by and Having  
Group by is used to arrange identical data into groups.
Having works similarly to Where. Having is used to filter records from groups. Where is used to filter the records from the table 
The simple rule: If we work with aggregate functions, use GROUP BY and HAVING. If we apply general conditions, use WHERE.

### Order by 
Order by is used to sort the results in a descending or ascending order.

### Rank
The RANK() function is a window function that assigns a rank to each row in a query's result set.
There are 3 types: ROW_NUMBER(), RANK(), DENSE_RANK() 

* ROW_NUMBER() returns a unique sequential number to each row, starting at 1 even if there are duplicates.
* RANK() returns a unique sequential number to each row, starting at 1. When there're duplicates, it will be returned the same rank, and skip ranking of the duplicates. 
* DENSE_RANK() it won't skip the ranking of the duplicates which means the next row will have the next rank in the sequence. 

### Partition
Partition is used to divide the data into a smaller subset. When the data is partitioned, the integer value is reset to 1 when the partition changes.

### Join
* Inner join — Return matched rows
* Left join — Return all records from the left table, even when they do not match in the right table. Missing values become NULL
* Right join — Return all records from the right table, even when they do not match in the left table. Missing values become NULL
* Self join - Self join is used to join a table to itself. 


### Union and Join
Union is used to combine rows from two tables, whereas Join combines columns from two or more tables

### Subqueries or nested query 
It executes inner query first then outer

### Standard SQL Query — must be in this order
* select
* from
* where
* group by
* having 
* order by
* limit

### Alter 
Alter is used to add, delete, or modify columns in an existing table

### Stored procedure
A group of SQL statements that is used to perform a specific task.
It provides advantages. Enhance security, Users can be granted permission to execute a stored procedure rather than high privileges such as UPDATE, SELETE. Allows faster execution.

### Trigger 
A trigger is a special type of stored procedure that automatically runs when an event occurs in the database server.
Triggers are useful for auditing data changes or auditing database as well as managing business rules. 

### Cursors
It can be used when the data needs to be updated row by row. 

### T-SQL,PL/SQL,SQL
T-SQL (Transact-SQL) is the extension of SQL. It is a procedural language used by Microsoft in SQL Server.
PL/SQL is a procedural language used by Oracle
SQL is a query language. Less standardized, and used by almost all relational database management systems: SQL Server, Oracle, MySQL etc
Procedural languages are designed to extend SQL's abilities while being able to integrate well with SQL. 

### What is the difference between a primary key and a unique key?
Primary key - PK is used to identify table records uniquely. It cannot have NULL values and must contain unique values.
Unique key - UK is used to ensure that data is not duplicated in two rows in the database. 

### View 
A view is a virtual table that consists of a subset of data from a table. To prevent direct access to database tables (for security purposes). Allow you to reuse common ways of looking at the data without having to write the same complex SQL over and over. 

### View & Stored procedure
View is used when only a SELECT statement is needed. You can create a view with only the columns you need and grant access to the view. Stored procedures hold the more complex logic, such as INSERT, DELETE, and UPDATE statements to automate large SQL workflows.

### Subquery
Subquery is a query within another query. A subquery is always executed first, and its result is then passed on to the main query. 

### Constraints
Constraints are used to specify rules for processing data and limiting the type of data that can go into a table.

### Index
Indexes help speed up searching in a database. 

### Function
A set of SQL statements that allows input parameters, perform processing, and return results. A function can only return a single value or table; the ability to insert, update, and delete records in database tables is not available.

### UNION & UNION ALL
UNION will exclude duplicate records, whereas UNION ALL will include duplicate records.

