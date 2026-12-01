# Experiment 5: Subqueries and Views

## AIM
To study and implement subqueries and views.

## THEORY

### Subqueries
A subquery is a query inside another SQL query and is embedded in:
- WHERE clause
- HAVING clause
- FROM clause

**Types:**
- **Single-row subquery**:
  Sub queries can also return more than one value. Such results should be made use along with the operators in and any.
- **Multiple-row subquery**:
  Here more than one subquery is used. These multiple sub queries are combined by means of ‘and’ & ‘or’ keywords.
- **Correlated subquery**:
  A subquery is evaluated once for the entire parent statement whereas a correlated Sub query is evaluated once per row processed by the parent statement.

**Example:**
```sql
SELECT * FROM employees
WHERE salary > (SELECT AVG(salary) FROM employees);
```
### Views
A view is a virtual table based on the result of an SQL SELECT query.
**Create View:**
```sql
CREATE VIEW view_name AS
SELECT column1, column2 FROM table_name WHERE condition;
```
**Drop View:**
```sql
DROP VIEW view_name;
```

**Question 1**
<img width="1597" height="445" alt="Screenshot 2026-12-01 at 10 52 44 AM" src="https://github.com/user-attachments/assets/0f50596e-67e7-4f9e-8b92-a4e21854b217" />e

```
select * from Medications where dosage = (select min(dosage) from Medications);
```

**Output:**

<img width="1597" height="395" alt="Screenshot 2026-12-01 at 10 52 51 AM" src="https://github.com/user-attachments/assets/06ddcbb5-28e6-483f-a40b-7f00defe6cef" />

**Question 2**
<img width="1597" height="629" alt="Screenshot 2026-12-01 at 10 52 59 AM" src="https://github.com/user-attachments/assets/95bdf3ce-124c-44e5-a1bc-67eaf290befb" />

```
select * from customer where customer_id=(select salesman_id from salesman where name='Mc Lyon')-2001;
```

**Output:**

<img width="1595" height="318" alt="Screenshot 2026-12-01 at 10 53 05 AM" src="https://github.com/user-attachments/assets/66716824-0945-422c-8f7a-d15e84efc218" />

**Question 3**
<img width="1595" height="488" alt="Screenshot 2026-12-01 at 10 53 12 AM" src="https://github.com/user-attachments/assets/37991c70-6abc-450a-bb07-c2b7de21ce43" />

```
SELECT name, city
FROM customer
WHERE city IN (SELECT city FROM customer WHERE id IN (3, 7));
```

**Output:**

<img width="1596" height="439" alt="Screenshot 2026-12-01 at 10 53 21 AM" src="https://github.com/user-attachments/assets/c816e4af-9460-47d6-95a4-4a15a45f6e6e" />

**Question 4**
<img width="1597" height="557" alt="Screenshot 2026-12-01 at 10 53 31 AM" src="https://github.com/user-attachments/assets/f4ce97b5-4217-49ab-891d-a3b9a6c4bcda" />

```
select * from customers where Address='Delhi';
```

**Output:**

<img width="1593" height="341" alt="Screenshot 2026-12-01 at 10 53 38 AM" src="https://github.com/user-attachments/assets/25e02545-d85e-4043-9992-e773544b3f82" />

**Question 5**
<img width="1595" height="551" alt="Screenshot 2026-12-01 at 10 53 46 AM" src="https://github.com/user-attachments/assets/0f2a69e0-f843-421a-b8dc-2e05514146a5" />

```
SELECT student_name,grade
FROM GRADES G1
WHERE grade=(SELECT MIN(grade) FROM GRADES G2 WHERE G1.subject=G2.subject);
```

**Output:**

<img width="1599" height="419" alt="Screenshot 2026-12-01 at 10 53 54 AM" src="https://github.com/user-attachments/assets/ea36c291-8ad1-4afb-a706-cd4acbe3b1f3" />

**Question 6**
<img width="1599" height="554" alt="Screenshot 2026-12-01 at 10 54 04 AM" src="https://github.com/user-attachments/assets/789bcfc0-f868-4a58-9fe0-08b3189d16e2" />

```
select * from GRADES g1 where grade = (select max(grade) from GRADES g2 where g1.subject = g2.subject);
```

**Output:**

<img width="1592" height="425" alt="Screenshot 2026-12-01 at 10 54 12 AM" src="https://github.com/user-attachments/assets/4c95f992-7526-44f1-8c3d-49d0b9f64a83" />

**Question 7**
<img width="1595" height="591" alt="Screenshot 2026-12-01 at 10 54 21 AM" src="https://github.com/user-attachments/assets/afc3a2e6-8891-4d35-a4aa-318f55e20ad7" />

```
select * from customers where salary<2500;
```

**Output:**
<img width="1594" height="436" alt="Screenshot 2026-12-01 at 10 54 28 AM" src="https://github.com/user-attachments/assets/85e09054-6aed-4b24-aeca-80bdda0754ab" />

**Question 8**
<img width="1596" height="504" alt="Screenshot 2026-12-01 at 10 54 38 AM" src="https://github.com/user-attachments/assets/a4a08541-f3d2-42d4-b10a-a01656b9a241" />


```
SELECT name FROM customer
WHERE id IN (SELECT id FROM customer GROUP BY phone HAVING count(phone)=1);
```

**Output:**
<img width="1599" height="440" alt="Screenshot 2026-12-01 at 10 54 47 AM" src="https://github.com/user-attachments/assets/95a2dd2a-0242-43da-be69-aff9741cff70" />

**Question 9**
<img width="1594" height="553" alt="Screenshot 2026-12-01 at 10 54 56 AM" src="https://github.com/user-attachments/assets/d7d0b088-3847-48b6-a73a-50ad86480084" />

```
select * from CUSTOMERS where salary = 1500;
```

**Output:**

<img width="1591" height="341" alt="Screenshot 2026-12-01 at 10 55 03 AM" src="https://github.com/user-attachments/assets/e3f6f203-c166-451b-83c8-f3d5792b8c9d" />

**Question 10**
<img width="1598" height="412" alt="Screenshot 2026-12-01 at 10 55 15 AM" src="https://github.com/user-attachments/assets/d81c5c56-31bd-4c71-be44-2acd0016440e" />

```
select department_id as depar,department_name from Departments where length(department_name)>(
select avg(length(department_name)) from Departments);
```

**Output:**
<img width="1596" height="394" alt="Screenshot 2026-12-01 at 10 55 22 AM" src="https://github.com/user-attachments/assets/0b488f58-7ca0-410f-8cbd-dd31a12caf48" />


## RESULT
Thus, the SQL queries to implement subqueries and views have been executed successfully.
