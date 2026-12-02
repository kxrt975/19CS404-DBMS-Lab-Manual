# Experiment 6: Joins

## AIM
To study and implement different types of joins.

## THEORY

SQL Joins are used to combine records from two or more tables based on a related column.

### 1. INNER JOIN
Returns records with matching values in both tables.

**Syntax:**
```sql
SELECT columns
FROM table1
INNER JOIN table2
ON table1.column = table2.column;
```

### 2. LEFT JOIN
Returns all records from the left table, and matched records from the right.

**Syntax:**

```sql
SELECT columns
FROM table1
LEFT JOIN table2
ON table1.column = table2.column;
```
### 3. RIGHT JOIN
Returns all records from the right table, and matched records from the left.

**Syntax:**

```sql
SELECT columns
FROM table1
RIGHT JOIN table2
ON table1.column = table2.column;
```
### 4. FULL OUTER JOIN
Returns all records when there is a match in either left or right table.

**Syntax:**

```sql
SELECT columns
FROM table1
FULL OUTER JOIN table2
ON table1.column = table2.column;
```

**Question 1**
<img width="1293" height="367" alt="Screenshot 2026-12-02 095929" src="https://github.com/user-attachments/assets/b8fc67f9-c1d1-4392-915d-63bfb2e3a3c6" />


```
SELECT s.name
FROM salesman s 
LEFT JOIN customer c ON s.salesman_id = c.salesman_id
WHERE c.city = 'London'
```

**Output:**

<img width="1300" height="497" alt="Screenshot 2026-12-02 095956" src="https://github.com/user-attachments/assets/6fdfe6ba-78f4-41a8-9518-0ea2f3604157" />


**Question 2**
<img width="1294" height="708" alt="image" src="https://github.com/user-attachments/assets/ea436699-4cb5-4a70-adb0-e8b733ce1510" />


```
SELECT n.*, d.department_name
FROM nurses AS n
INNER JOIN departments AS d
ON n.department_id = d.department_id;
```

**Output:**

<img width="1300" height="578" alt="image" src="https://github.com/user-attachments/assets/592c6b6a-4344-4dce-9635-734d80f71df4" />


**Question 3**
<img width="1286" height="914" alt="image" src="https://github.com/user-attachments/assets/f4b173da-0c56-4cf3-b1a9-5c35f606d8ce" />


```
SELECT  a.ord_no, a.purch_amt,
        b.cust_name, b.city 
FROM orders a, customer b 
WHERE a.customer_id = b.customer_id 
AND a.purch_amt BETWEEN 500 AND 2000;
```

**Output:**

<img width="1298" height="495" alt="image" src="https://github.com/user-attachments/assets/001b02e9-6f49-486a-9d73-35cb471af214" />


**Question 4**
<img width="1309" height="885" alt="image" src="https://github.com/user-attachments/assets/cc23d087-9f5e-4a75-8961-2d1d3eed50c5" />


```
SELECT a.cust_name AS "Customer Name", 
       a.city, 
       b.name AS "Salesman", 
       b.commission 
FROM customer a 
INNER JOIN salesman b 
ON a.salesman_id = b.salesman_id 
WHERE b.commission > 0.12;
```

**Output:**

<img width="1303" height="762" alt="image" src="https://github.com/user-attachments/assets/8bce83e3-af39-46cd-9b89-69a5c47556c4" />


**Question 5**
<img width="1289" height="853" alt="image" src="https://github.com/user-attachments/assets/341187d0-7cee-43be-90ba-e896e84a80ea" />

```
SELECT a.cust_name AS "Customer Name", 
       a.city, 
       b.name AS "Salesman", 
       b.city, b.commission  
FROM customer a  
INNER JOIN salesman b  
ON a.salesman_id = b.salesman_id 
WHERE b.commission > 0.12 
AND a.city <> b.city;
```

**Output:**

<img width="1297" height="647" alt="image" src="https://github.com/user-attachments/assets/90c17c3a-a75b-4f8c-8834-b66a38c3c25b" />

**Question 6**
<img width="1295" height="897" alt="image" src="https://github.com/user-attachments/assets/592d1a69-f75c-4952-a011-aacc3d68c1a3" />



```
-- Selecting specific columns from the 'customer' and 'salesman' tables
SELECT a.cust_name, a.city, a.grade, 
       b.name AS "Salesman", b.city 
-- Specifying the tables to retrieve data from ('customer' as 'a' and 'salesman' as 'b')
FROM customer a 
-- Performing a left outer join based on the salesman_id, including unmatched rows from 'customer'
LEFT OUTER JOIN salesman b 
ON a.salesman_id = b.salesman_id 
-- Filtering the results based on the condition that 'grade' is less than 300
WHERE a.grade < 300 
-- Sorting the result set by customer_id in ascending order
ORDER BY a.customer_id;
```

**Output:**
<img width="1307" height="780" alt="image" src="https://github.com/user-attachments/assets/125855cf-bad7-4fb8-a52c-95205d31cbce" />


**Question 7**
<img width="1300" height="665" alt="image" src="https://github.com/user-attachments/assets/25ba4965-0178-486c-ab31-64ab8abcc778" />


```
SELECT p.*
FROM patients p
INNER JOIN test_results t ON p.patient_id = t.patient_id
WHERE t.test_date BETWEEN '2024-03-01' AND '2024-03-31'
```

**Output:**

<img width="1301" height="454" alt="image" src="https://github.com/user-attachments/assets/8d45e976-1d0b-497e-9ea3-0beac2e7e710" />


**Question 8**
<img width="1304" height="747" alt="image" src="https://github.com/user-attachments/assets/128a408f-7e67-40ed-ba4d-8ccd7ab170f9" />

```
SELECT p.*
FROM patients p 
INNER JOIN doctors d ON p.doctor_id = d.doctor_id
WHERE d.first_name = 'John' AND d.last_name = 'Smith'
```

**Output:**

<img width="1302" height="446" alt="image" src="https://github.com/user-attachments/assets/5d2de92a-c890-4376-8bb6-74d7be1184a3" />

**Question 9**
<img width="1297" height="916" alt="image" src="https://github.com/user-attachments/assets/6da0857c-2edc-4107-8e72-eae1acc29221" />

```
SELECT a.cust_name AS "Customer Name", 
       a.city, 
       b.name AS "Salesman", 
       b.commission 
FROM customer a 
INNER JOIN salesman b 
ON a.salesman_id = b.salesman_id;
```

**Output:**

<img width="1305" height="903" alt="image" src="https://github.com/user-attachments/assets/43221da8-91c5-406c-ab54-208bb4f0fab1" />

**Question 10**
<img width="1301" height="501" alt="image" src="https://github.com/user-attachments/assets/f47ee265-6ddd-4384-92bc-c63601305072" />

```
SELECT c.cust_name, o.ord_no, o.ord_date, o.purch_amt
FROM customer c  
LEFT JOIN orders o ON c.customer_id = o.customer_id
WHERE o.purch_amt > 1000
```

**Output:**

<img width="1290" height="691" alt="image" src="https://github.com/user-attachments/assets/8251e347-ebfa-4c12-b592-0616d5cdf5ab" />



## RESULT
Thus, the SQL queries to implement different types of joins have been executed successfully.
