# Experiment 3: DML Commands

## AIM
To study and implement DML (Data Manipulation Language) commands.

## THEORY

### 1. INSERT INTO
Used to add records into a relation.
These are three type of INSERT INTO queries which are as
A)Inserting a single record
**Syntax (Single Row):**
```sql
INSERT INTO table_name (field_1, field_2, ...) VALUES (value_1, value_2, ...);
```
**Syntax (Multiple Rows):**
```sql
INSERT INTO table_name (field_1, field_2, ...) VALUES
(value_1, value_2, ...),
(value_3, value_4, ...);
```
**Syntax (Insert from another table):**
```sql
INSERT INTO table_name SELECT * FROM other_table WHERE condition;
```
### 2. UPDATE
Used to modify records in a relation.
Syntax:
```sql
UPDATE table_name SET column1 = value1, column2 = value2 WHERE condition;
```
### 3. DELETE
Used to delete records from a relation.
**Syntax (All rows):**
```sql
DELETE FROM table_name;
```
**Syntax (Specific condition):**
```sql
DELETE FROM table_name WHERE condition;
```
### 4. SELECT
Used to retrieve records from a table.
**Syntax:**
```sql
SELECT column1, column2 FROM table_name WHERE condition;
```
**Question 1**
	<img width="1554" height="523" alt="Screenshot 2026-11-30 at 6 56 48 PM" src="https://github.com/user-attachments/assets/e9aa1165-8042-42b3-9581-06d6c19952fc" />


```
UPDATE Employees
SET salary = 8000
WHERE employee_id = 105 and salary < 5000;
```

**Output:**

<img width="1553" height="261" alt="Screenshot 2026-11-30 at 6 58 01 PM" src="https://github.com/user-attachments/assets/89520194-0c7d-4416-ac9f-67fa9abbc09b" />


**Question 2**
<img width="968" height="701" alt="Screenshot 2026-11-30 at 7 00 29 PM" src="https://github.com/user-attachments/assets/caa0fb95-023d-4842-a9aa-0fa4bb7da086" />


```
UPDATE SALES
SET sell_price = sell_price + 3
WHERE product_id IN( 
     SELECT product_id
     FROM PRODUCTS
     WHERE supplier_id = 4
     );
```

**Output:**

<img width="970" height="379" alt="Screenshot 2026-11-30 at 7 00 42 PM" src="https://github.com/user-attachments/assets/0e10f0d8-4d80-4be2-9bbd-883255ac9606" />


**Question 3**
<img width="968" height="574" alt="Screenshot 2026-11-30 at 7 01 58 PM" src="https://github.com/user-attachments/assets/5b4fc734-73e6-4d83-826c-7dd68e55c211" />


```
UPDATE Employees
SET email = "Unavailable";
```

**Output:**

<img width="971" height="436" alt="Screenshot 2026-11-30 at 7 02 07 PM" src="https://github.com/user-attachments/assets/c748b21a-dd99-4c6e-9dd0-e27a9f0dd2b5" />

**Question 4**
<img width="1006" height="447" alt="Screenshot 2026-11-30 at 7 03 26 PM" src="https://github.com/user-attachments/assets/4235800f-88f7-43fc-a8d7-090c0ad7c572" />


```
UPDATE Suppliers
SET address = '58 Lakeview, Magnolia' 
WHERE supplier_id = 5;

```

**Output:**

<img width="1554" height="398" alt="Screenshot 2026-11-30 at 7 03 48 PM" src="https://github.com/user-attachments/assets/1bab01b2-89f1-4334-85a2-6f378712b0a7" />

**Question 5**
<img width="1556" height="296" alt="Screenshot 2026-11-30 at 7 03 59 PM" src="https://github.com/user-attachments/assets/c55560a8-e2f0-4242-b53e-d70e57e0644f" />


```
UPDATE Products
SET quantity = quantity * 1.10;
```

**Output:**

<img width="1558" height="577" alt="Screenshot 2026-11-30 at 7 04 07 PM" src="https://github.com/user-attachments/assets/28c0a200-eb62-41fc-a740-8d027d26cbbd" />

**Question 6**
<img width="1556" height="482" alt="Screenshot 2026-11-30 at 7 04 16 PM" src="https://github.com/user-attachments/assets/2df5d240-282a-49af-a430-5a576f237c4a" />


```
DELETE
FROM Customer
WHERE CUST_NAME LIKE '%Holmes%';
```

**Output:**

<img width="1554" height="512" alt="Screenshot 2026-11-30 at 7 04 22 PM" src="https://github.com/user-attachments/assets/ab46e6ea-ce13-4bda-8fe1-2e4443615831" />

**Question 7**
<img width="1554" height="420" alt="Screenshot 2026-11-30 at 7 04 29 PM" src="https://github.com/user-attachments/assets/01dda00d-d951-4feb-9d5c-437729cfc83b" />

```
DELETE 
FROM Customer
WHERE CUST_COUNTRY = 'UK' AND WORKING_AREA = 'London' AND GRADE < 3;
```

**Output:**

<img width="1558" height="458" alt="Screenshot 2026-11-30 at 7 04 49 PM" src="https://github.com/user-attachments/assets/2cb69ceb-6d36-4282-903c-547d04afbfaf" />

**Question 8**
<img width="1560" height="420" alt="Screenshot 2026-11-30 at 7 04 57 PM" src="https://github.com/user-attachments/assets/dcfcfb64-8f84-4480-891d-6a96e680c4ea" />

```
DELETE
FROM Customer
WHERE (GRADE = 3 OR AGENT_CODE = 'A008') AND OUTSTANDING_AMT < 5000;
```

**Output:**

<img width="1548" height="394" alt="Screenshot 2026-11-30 at 7 05 07 PM" src="https://github.com/user-attachments/assets/f3ce51bf-d4b8-445f-b62c-e222273652fc" />

**Question 9**
<img width="1557" height="443" alt="Screenshot 2026-11-30 at 7 05 13 PM" src="https://github.com/user-attachments/assets/3cd72138-9823-4e82-a0f9-8e44525ce489" />

```
DELETE
FROM Surgeries
WHERE surgery_id = 3;
```

**Output:**

<img width="1560" height="370" alt="Screenshot 2026-11-30 at 7 05 19 PM" src="https://github.com/user-attachments/assets/48f52033-e6a7-46b1-ae38-81b15b1e3df6" />

**Question 10**
<img width="1551" height="561" alt="Screenshot 2026-11-30 at 7 05 26 PM" src="https://github.com/user-attachments/assets/81a9537a-cb92-48fa-beae-f524de452a0b" />

```
DELETE
FROM Surgeries 
WHERE surgery_id = 3 or surgeon_id = 4;
```

**Output:**

<img width="1557" height="803" alt="Screenshot 2026-11-30 at 7 05 34 PM" src="https://github.com/user-attachments/assets/6f7000b2-c467-48cb-8bc1-cd1bd0107eac" />

**Question 11**
<img width="1554" height="454" alt="Screenshot 2026-11-30 at 7 05 42 PM" src="https://github.com/user-attachments/assets/3c10385d-3937-4a89-9320-e3a6c789b601" />

~~~
SELECT *
FROM EmployeeInfo
ORDER BY EmpID DESC LIMIT 5;
~~~

**Output:**
<img width="1558" height="347" alt="Screenshot 2026-11-30 at 7 05 49 PM" src="https://github.com/user-attachments/assets/8f1f5576-8e2b-4aca-8810-a804598e3726" />

**Question 12**
<img width="1555" height="518" alt="Screenshot 2026-11-30 at 7 06 01 PM" src="https://github.com/user-attachments/assets/4d5d2085-439b-4bec-a878-74887e420abf" />

~~~
SELECT * 
FROM EmployeeInfo
WHERE Department = 'HR' OR Department = 'Account'; 
~~~

**Output:**
<img width="1563" height="306" alt="Screenshot 2026-11-30 at 7 06 08 PM" src="https://github.com/user-attachments/assets/2ab231da-2eda-473e-abaa-e597e964ed9d" />


**Question 13**
<img width="1561" height="523" alt="Screenshot 2026-11-30 at 7 06 14 PM" src="https://github.com/user-attachments/assets/8dce38b7-1936-4e3d-a08d-420b459e0baf" />

~~~
SELECT id, value1,
CASE
   WHEN value1 > 0 THEN 'Positive'
   WHEN value1 < 0 THEN 'Negative'
   ELSE 'Zero'
END AS value_status
FROM calculations;  
~~~

**Output:**
<img width="1554" height="458" alt="Screenshot 2026-11-30 at 7 06 21 PM" src="https://github.com/user-attachments/assets/1f84bd1c-e0da-4a6e-9196-0c4de61be80b" />


**Question 14**
<img width="1553" height="527" alt="Screenshot 2026-11-30 at 7 06 30 PM" src="https://github.com/user-attachments/assets/b5399a8d-76b9-4395-91ee-b907c3662f2e" />

~~~
SELECT id, value1, abs(value1) AS absolute_value
FROM Calculations;
~~~

**Output:**
<img width="1554" height="312" alt="Screenshot 2026-11-30 at 7 06 39 PM" src="https://github.com/user-attachments/assets/71fb0e75-5d80-426a-b7ef-70aa85ef83c5" />


**Question 15**
<img width="1553" height="408" alt="Screenshot 2026-11-30 at 7 06 47 PM" src="https://github.com/user-attachments/assets/066b8268-c7b5-4094-9509-cc85586c86c5" />

~~~
SELECT *
FROM customer
WHERE city = 'New York' OR NOT grade > 100;;
~~~

**Output:**
<img width="1554" height="399" alt="Screenshot 2026-11-30 at 7 06 57 PM" src="https://github.com/user-attachments/assets/f3a5a8c9-9708-480c-b131-a380614bf03a" />

**Question 16**
<img width="1559" height="436" alt="Screenshot 2026-11-30 at 7 07 04 PM" src="https://github.com/user-attachments/assets/9c5f5e6c-3922-4574-8b70-b83e895a953c" />

~~~
SELECT product_id, original_price, discount_percentage, original_price * (1-discount_percentage) AS discounted_price
FROM Products;
~~~

**Output:**
<img width="1554" height="417" alt="Screenshot 2026-11-30 at 7 07 10 PM" src="https://github.com/user-attachments/assets/cbd69c03-10c0-4733-8feb-501193d26b4f" />


**Question 17**
<img width="1558" height="385" alt="Screenshot 2026-11-30 at 7 07 17 PM" src="https://github.com/user-attachments/assets/7c01b139-c458-46c8-8e36-6b5022b4ec68" />

~~~
SELECT product_id, original_price, discount_percentage, original_price * (1-discount_percentage) AS discounted_price, 
CAST((1 - discount_percentage) * 100 AS INT) || '%' AS discounted_price_percentage
FROM products;
~~~

**Output:**
<img width="1553" height="330" alt="Screenshot 2026-11-30 at 7 07 24 PM" src="https://github.com/user-attachments/assets/be6d9937-bf5b-4677-b4ad-56b14e9a0b91" />


**Question 18**
<img width="1552" height="607" alt="Screenshot 2026-11-30 at 7 07 31 PM" src="https://github.com/user-attachments/assets/46c552e4-08e3-43c4-8f49-640059d50c37" />

~~~
SELECT 
     ename,
     CAST((julianday('2024-08-30')-julianday(hiredate))/365.25 AS INT) AS Tenure
FROM
    EMP;
~~~

**Output:**
<img width="1555" height="364" alt="Screenshot 2026-11-30 at 7 07 38 PM" src="https://github.com/user-attachments/assets/dd0d6015-e8f6-45cd-a1a0-dec206dcf12e" />


**Question 19**
<img width="1557" height="543" alt="Screenshot 2026-11-30 at 7 07 44 PM" src="https://github.com/user-attachments/assets/61d853ed-0363-4f90-89bd-132f907c7cb6" />

~~~
SELECT EmployeeID, FirstName, BirthDate, CAST((julianday('2023-12-30') - julianday(BirthDate)) / 365.25 AS INTEGER) AS age
FROM employees
WHERE age > 50;
~~~

**Output:**
<img width="1552" height="543" alt="Screenshot 2026-11-30 at 7 07 52 PM" src="https://github.com/user-attachments/assets/7072f9df-f78f-436a-bcf1-fb8abeb4891d" />


**Question 20**
<img width="1557" height="443" alt="Screenshot 2026-11-30 at 7 18 45 PM" src="https://github.com/user-attachments/assets/47cd93d6-a45a-436b-8858-f44b8f2c3aad" />

~~~
SELECT EmpFname || ' ' || EmpLname AS FullName
FROM EmployeeInfo;
~~~

**Output:**
<img width="1556" height="332" alt="Screenshot 2026-11-30 at 7 08 30 PM" src="https://github.com/user-attachments/assets/0d6d9ffb-b421-41c3-8ac0-75d239eb603b" />








## RESULT
Thus, the SQL queries to implement DML commands have been executed successfully.
