# Experiment 2: DDL Commands

o study and implement DDL commands and different types of constraints.

THEORY
1. CREATE
Used to create a new relation (table).

Syntax:

CREATE TABLE (
  field_1 data_type(size),
  field_2 data_type(size),
  ...
);
2. ALTER
Used to add, modify, drop, or rename fields in an existing relation. (a) ADD

ALTER TABLE std ADD (Address CHAR(10));
(b) MODIFY

ALTER TABLE relation_name MODIFY (field_1 new_data_type(size));
(c) DROP

ALTER TABLE relation_name DROP COLUMN field_name;
(d) RENAME

ALTER TABLE relation_name RENAME COLUMN old_field_name TO new_field_name;
3. DROP TABLE
Used to permanently delete the structure and data of a table.

DROP TABLE relation_name;
4. RENAME
Used to rename an existing database object.

RENAME TABLE old_relation_name TO new_relation_name;
CONSTRAINTS
Constraints are used to specify rules for the data in a table. If there is any violation between the constraint and the data action, the action is aborted by the constraint. It can be specified when the table is created (using CREATE TABLE) or after it is created (using ALTER TABLE).

1. NOT NULL
When a column is defined as NOT NULL, it becomes mandatory to enter a value in that column. Syntax:

CREATE TABLE Table_Name (
  column_name data_type(size) NOT NULL
);
2. UNIQUE
Ensures that values in a column are unique. Syntax:

CREATE TABLE Table_Name (
  column_name data_type(size) UNIQUE
);
3. CHECK
Specifies a condition that each row must satisfy. Syntax:

CREATE TABLE Table_Name (
  column_name data_type(size) CHECK (logical_expression)
);
4. PRIMARY KEY
Used to uniquely identify each record in a table. Properties: Must contain unique values. Cannot be null. Should contain minimal fields. Syntax:

CREATE TABLE Table_Name (
  column_name data_type(size) PRIMARY KEY
);
5. FOREIGN KEY
Used to reference the primary key of another table. Syntax:

CREATE TABLE Table_Name (
  column_name data_type(size),
  FOREIGN KEY (column_name) REFERENCES other_table(column)
);
6. DEFAULT
Used to insert a default value into a column if no value is specified.

Syntax:

CREATE TABLE Table_Name (
  col_name1 data_type,
  col_name2 data_type,
  col_name3 data_type DEFAULT 'default_value'
);
Question 1
-- image

--
create table Tasks(
TaskID INTEGER,
TaskName TEXT,
DueDate DATE
);
Output:

image
Question 2
-- image

--
insert into Customers(CustomerID,Name,Address)
values(304,"Peter Parker","Spider St");
Output:

image
Question 3
-- image

--
create table Orders(
OrderID INTEGER primary key,
OrderDate date not null,
CustomerID integer,
foreign key(CustomerID) references Customers(CustomerID)
);
Output:

image
Question 4
-- image

--
alter table Employees add column Date_of_joining Date;
alter table Employees rename column job_title to Designation;
Output:

image
Question 5
-- image

--
create table Invoices(
InvoiceID INTEGER primary key,
InvoiceDate DATE,
Amount REAL check(Amount>0),
DueDate DATE check(DueDate>InvoiceDate),
OrderID INTEGER,
foreign key (OrderID) references Orders(OrderID)
);
Output:

image
Question 6
-- image

--
create table jobs(
job_id integer,
job_title text default ' ',
min_salary decimal(10,1) default 8000.0,
max_salary decimal(10,1) default null
);
Output:

image
Question 7
-- image

--
insert into Employee(EmployeeID,Name,Department,Salary)
select EmployeeID,Name,Department,Salary from Former_employees;
Output:

image
Question 8
-- image

--
insert into Employee(EmployeeID,Name,Position,Department,Salary)
values(5,"George Clark","Consultant",null,null);
insert into Employee(EmployeeID,Name,Position,Department,Salary) 
values(7,"Noah Davis","Manager","HR",60000); 
insert into Employee(EmployeeID,Name,Position,Department,Salary) 
values(8,"Ava Miller","Consultant","IT",null);
Output:

image
Question 9
-- image

--
alter table employee add column department_id INTEGER;
alter table employee add column manager_id INTEGER default NULL;
Output:

image
Question 10
-- image

--
create table Products(
ProductID INTEGER primary key,
ProductName TEXT NOT NULL,
Price real check(Price>=0),
Stock integer check(Stock>=0)
);
Output:

image image
RESULT
Thus, the SQL queries to implement different types of constraints and DDL commands have been executed successfully.
