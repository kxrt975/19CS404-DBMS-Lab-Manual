# Experiment 2: DDL Commands

## AIM
To study and implement DDL commands and different types of constraints.

## THEORY

### 1. CREATE
Used to create a new relation (table).

**Syntax:**
```sql
CREATE TABLE (
  field_1 data_type(size),
  field_2 data_type(size),
  ...
);
```
### 2. ALTER
Used to add, modify, drop, or rename fields in an existing relation.
(a) ADD
```sql
ALTER TABLE std ADD (Address CHAR(10));
```
(b) MODIFY
```sql
ALTER TABLE relation_name MODIFY (field_1 new_data_type(size));
```
(c) DROP
```sql
ALTER TABLE relation_name DROP COLUMN field_name;
```
(d) RENAME
```sql
ALTER TABLE relation_name RENAME COLUMN old_field_name TO new_field_name;
```
### 3. DROP TABLE
Used to permanently delete the structure and data of a table.
```sql
DROP TABLE relation_name;
```
### 4. RENAME
Used to rename an existing database object.
```sql
RENAME TABLE old_relation_name TO new_relation_name;
```
### CONSTRAINTS
Constraints are used to specify rules for the data in a table. If there is any violation between the constraint and the data action, the action is aborted by the constraint. It can be specified when the table is created (using CREATE TABLE) or after it is created (using ALTER TABLE).
### 1. NOT NULL
When a column is defined as NOT NULL, it becomes mandatory to enter a value in that column.
Syntax:
```sql
CREATE TABLE Table_Name (
  column_name data_type(size) NOT NULL
);
```
### 2. UNIQUE
Ensures that values in a column are unique.
Syntax:
```sql
CREATE TABLE Table_Name (
  column_name data_type(size) UNIQUE
);
```
### 3. CHECK
Specifies a condition that each row must satisfy.
Syntax:
```sql
CREATE TABLE Table_Name (
  column_name data_type(size) CHECK (logical_expression)
);
```
### 4. PRIMARY KEY
Used to uniquely identify each record in a table.
Properties:
Must contain unique values.
Cannot be null.
Should contain minimal fields.
Syntax:
```sql
CREATE TABLE Table_Name (
  column_name data_type(size) PRIMARY KEY
);
```
### 5. FOREIGN KEY
Used to reference the primary key of another table.
Syntax:
```sql
CREATE TABLE Table_Name (
  column_name data_type(size),
  FOREIGN KEY (column_name) REFERENCES other_table(column)
);
```
### 6. DEFAULT
Used to insert a default value into a column if no value is specified.

Syntax:
```sql
CREATE TABLE Table_Name (
  col_name1 data_type,
  col_name2 data_type,
  col_name3 data_type DEFAULT 'default_value'
);
```

**Question 1**
<img width="1763" height="578" alt="Screenshot 2026-11-29 194928" src="https://github.com/user-attachments/assets/702acc02-d861-4679-8a4a-18ace9c52bc7" />


```
INSERT INTO Customers(ID,NAME,AGE,ADDRESS,SALARY)
VALUES(1,'Ramesh',32,'Ahmedabad',2000),(2,'Khilan',25,'Delhi',1500),(3,'Kaushik',23,'Kota',2000); 
```

**Output:**

<img width="1841" height="398" alt="Screenshot 2026-11-29 195023" src="https://github.com/user-attachments/assets/bb02bf70-d4df-4cbc-8b6e-bc54198ea60f" />


**Question 2**
<img width="1824" height="407" alt="Screenshot 2026-11-29 195117" src="https://github.com/user-attachments/assets/42d2a5e8-9af6-40a7-b018-5c0555737464" />


```
ALTER TABLE employee
ADD first_name varchar(50);

ALTER TABLE employee
ADD last_name varchar(50);
```

**Output:**

<img width="1830" height="460" alt="Screenshot 2026-11-29 195252" src="https://github.com/user-attachments/assets/799878c1-6612-4505-a40f-6564adb6ff89" />

**Question 3**
<img width="1823" height="451" alt="Screenshot 2026-11-29 195319" src="https://github.com/user-attachments/assets/0984bf16-ca88-4b5d-8a83-aea18f515bdd" />


```
INSERT INTO Books
SELECT * FROM out_of_print_books;
```

**Output:**

<img width="1823" height="425" alt="Screenshot 2026-11-29 195349" src="https://github.com/user-attachments/assets/59d0fa62-e5da-467f-b240-7d9ee2107487" />

**Question 4**
<img width="1815" height="436" alt="Screenshot 2026-11-29 195544" src="https://github.com/user-attachments/assets/b9a119d5-a7d6-4fe8-9450-644acc83b237" />


```
CREATE TABLE Orders(
    OrderID INT primary key,
    OrderDate DATE NOT NULL,
    CustomerID INT,
    FOREIGN KEY (CustomerID) REFERENCES Customers(CustomerID)
);
```

**Output:**

<img width="1828" height="421" alt="Screenshot 2026-11-29 195624" src="https://github.com/user-attachments/assets/fef8fbef-48e2-4575-9569-6fac5dfcbc46" />


**Question 5**
<img width="1830" height="572" alt="Screenshot 2026-11-29 195659" src="https://github.com/user-attachments/assets/b57666c0-1b7c-4b97-9ad1-1ad13c3cee41" />


```
CREATE TABLE item
(
     item_id TEXT primary key
     item_desc TEXT NOT NULL,
     rate INTEGER NOT NULL,
     icom_id TEXT CHECK(length(com_id) = 4),
     icom_id_ref TEXT,
     FOREIGN KEY(com_id_ref) REFERENCES company(com_id)
            ON UPDATE SET NULL
            ON DELETE SET NULL
);            
```

**Output:**

<img width="1831" height="559" alt="Screenshot 2026-11-29 195842" src="https://github.com/user-attachments/assets/bdf2a379-4498-4501-abfb-4c67fc248302" />


**Question 6**
<img width="1820" height="600" alt="Screenshot 2026-11-29 195904" src="https://github.com/user-attachments/assets/c39494e8-c286-4dd3-8a78-d64fa63eacc3" />


```
CREATE TABLE products(
    product_id INT PRIMARY KEY,
    product_name TEXT NOT NULL,
    list_price DECIMAL(10,2) NOT NULL,
    discount DECIMAL(10,2) NOT NULL DEFAULT 0,
    CHECK(list_price>=discount AND discount>=0 AND list_price>=0)
);
```

**Output:**

<img width="1824" height="427" alt="Screenshot 2026-11-29 195930" src="https://github.com/user-attachments/assets/3e73aab1-8968-4a03-8222-f14d6a720e2b" />


**Question 7**
<img width="1820" height="347" alt="Screenshot 2026-11-29 200005" src="https://github.com/user-attachments/assets/aa3ffbc6-ed32-4d76-bd64-ce3cd7619dbe" />


```
CREATE TABLE jobs(
    job_id INT primary key,
    job_title VARCHAR(100),
    min_salary DECIMAL(10,2) DEFAULT 8000,
    max_salary DECIMAL(10,2) NULL
);
```

**Output:**
<img width="1821" height="471" alt="Screenshot 2026-11-29 200128" src="https://github.com/user-attachments/assets/50ab7b46-c867-444e-b15c-f46fa37fe8a3" />


**Question 8**
<img width="1821" height="727" alt="Screenshot 2026-11-29 200607" src="https://github.com/user-attachments/assets/b631086e-9b05-43df-ba9a-1d24e8688524" />


```
ALTER TABLE Student_details
ADD mobilenumber number;
```

**Output:**

<img width="1817" height="506" alt="Screenshot 2026-11-29 200646" src="https://github.com/user-attachments/assets/7a6e5eb1-8fa3-4fb1-ad4a-18fefe34a9c4" />


**Question 9**
<img width="1821" height="609" alt="Screenshot 2026-11-29 200719" src="https://github.com/user-attachments/assets/82cb5a56-29d8-4e8c-96f2-5c7eca4b3e9e" />


```
INSERT INTO Books(ISBN,Title,Author)
Values('978-6655443321', 'Big Data Analytics','Karen Adams'); 
```

**Output:**

<img width="1820" height="435" alt="Screenshot 2026-11-29 200813" src="https://github.com/user-attachments/assets/8cc79b90-cc62-4aa3-a750-ea98020c854f" />


**Question 10**
<img width="1820" height="564" alt="Screenshot 2026-11-29 200839" src="https://github.com/user-attachments/assets/99be09be-246f-41a9-869a-ae38ee787fa2" />


```
CREATE TABLE Employees
(
    EmployeeID INTEGER,
    FirstName TEXT,
    LastName TEXT,
    HireDate DATE
);
```

**Output:**

<img width="1830" height="439" alt="Screenshot 2026-11-29 200915" src="https://github.com/user-attachments/assets/f6ef8a14-e219-4745-ad09-af2a774ba57e" />



## RESULT
Thus, the SQL queries to implement different types of constraints and DDL commands have been executed successfully.
