# Experiment 4: Aggregate Functions, Group By and Having Clause

## AIM
To study and implement aggregate functions, GROUP BY, and HAVING clause with suitable examples.

## THEORY

### Aggregate Functions
These perform calculations on a set of values and return a single value.

- **MIN()** – Smallest value  
- **MAX()** – Largest value  
- **COUNT()** – Number of rows  
- **SUM()** – Total of values  
- **AVG()** – Average of values

**Syntax:**
```sql
SELECT AGG_FUNC(column_name) FROM table_name WHERE condition;
```
### GROUP BY
Groups records with the same values in specified columns.
**Syntax:**
```sql
SELECT column_name, AGG_FUNC(column_name)
FROM table_name
GROUP BY column_name;
```
### HAVING
Filters the grouped records based on aggregate conditions.
**Syntax:**
```sql
SELECT column_name, AGG_FUNC(column_name)
FROM table_name
GROUP BY column_name
HAVING condition;
```

**Question 1**
<img width="1555" height="488" alt="Screenshot 2026-12-01 at 10 21 01 AM" src="https://github.com/user-attachments/assets/3dbfc1f7-1333-413d-9bd8-10363755abd9" />


```
SELECT DoctorID, COUNT(*) AS TotalAppointments
FROM Appointments
GROUP BY DoctorID
ORDER BY DoctorID;
```

**Output:**

<img width="1558" height="579" alt="Screenshot 2026-12-01 at 10 22 23 AM" src="https://github.com/user-attachments/assets/b408bca1-4b2a-4986-b40c-7628bdf3b402" />


**Question 2**
<img width="1550" height="584" alt="Screenshot 2026-12-01 at 10 22 39 AM" src="https://github.com/user-attachments/assets/a6b344d2-3129-4002-b62b-050dc2df7d82" />

```
SELECT
    strftime('%H', AppointmentDateTime) AS HourOfDay,
    COUNT(*) AS TotalAppointments
FROM
    Appointments
GROUP BY
    HourOfDay
ORDER BY
    HourOfDay;
```

**Output:**

<img width="1554" height="500" alt="Screenshot 2026-12-01 at 10 23 37 AM" src="https://github.com/user-attachments/assets/174e1ccc-44e0-4d5d-b291-bb2aaf9251eb" />

**Question 3**
<img width="1556" height="563" alt="Screenshot 2026-12-01 at 10 24 47 AM" src="https://github.com/user-attachments/assets/6faed2e6-0204-485f-a6a5-76b9a544f43c" />

```
select PatientID, COUNT(Medication) as TotalMedications
from Prescriptions
group by PatientID;
```

**Output:**

<img width="1553" height="680" alt="Screenshot 2026-12-01 at 10 24 54 AM" src="https://github.com/user-attachments/assets/0523c6f0-319f-4803-84dd-120ceb44b8e7" />

**Question 4**
<img width="1540" height="426" alt="Screenshot 2026-12-01 at 10 25 05 AM" src="https://github.com/user-attachments/assets/8885720b-6ef7-40b4-af81-eec91ade7129" />

```
select name     ,   email   , min(length(email)) as       min_email_length
from customer;
```

**Output:**
<img width="1563" height="320" alt="Screenshot 2026-12-01 at 10 25 12 AM" src="https://github.com/user-attachments/assets/226ec663-cbfb-452c-b604-6fba635b0980" />

<img width="1554" height="429" alt="Screenshot 2026-12-01 at 10 25 19 AM" src="https://github.com/user-attachments/assets/4a2070a3-7905-4518-929b-8ead50a2c033" />

```
select avg(income)  as avg_income 
from employee
where name like 'A%';
```

**Output:**

<img width="1561" height="317" alt="Screenshot 2026-12-01 at 10 25 27 AM" src="https://github.com/user-attachments/assets/1d66eefb-0623-4b37-a678-96a39b6d907c" />

**Question 6**
<img width="1551" height="426" alt="Screenshot 2026-12-01 at 10 25 38 AM" src="https://github.com/user-attachments/assets/bf9a3d41-e98c-4585-a569-4a36857a6c35" />

```
select avg(length(email)) as avg_email_length_below_30 from customer where city = 'Mumbai';
```

**Output:**

<img width="1552" height="321" alt="Screenshot 2026-12-01 at 10 25 46 AM" src="https://github.com/user-attachments/assets/56f6beb7-a6dd-41ef-aa87-e3d6e5ce429a" />

**Question 7**
<img width="1552" height="458" alt="Screenshot 2026-12-01 at 10 25 54 AM" src="https://github.com/user-attachments/assets/448b5eaf-1bde-4d82-89ee-a623e42af02d" />

```
select name as Employee_Name,
min(age) as Age
from employee;
```

**Output:**

<img width="1555" height="320" alt="Screenshot 2026-12-01 at 10 26 04 AM" src="https://github.com/user-attachments/assets/20b802c1-2a62-4fe4-b4f8-08b5aa201dad" />

**Question 8**
<img width="1549" height="500" alt="Screenshot 2026-12-01 at 10 26 14 AM" src="https://github.com/user-attachments/assets/bbce49e0-784a-4f6b-a8ac-374246b4adc2" />

```
select 5*(age/5) as age_group,MAX(salary)
from customer1
group by age_group
having MAX(salary) > 8000;
```

**Output:**

<img width="1555" height="363" alt="Screenshot 2026-12-01 at 10 26 21 AM" src="https://github.com/user-attachments/assets/2dff2e4b-c76d-43cb-8fce-c9c556890277" />

**Question 9**
<img width="1552" height="428" alt="Screenshot 2026-12-01 at 10 26 35 AM" src="https://github.com/user-attachments/assets/a71526fe-dcb6-43ad-a107-978af8f4d7a5" />

```
select (age/5)*5 as age_group   ,SUM(salary) from customer1
group by age_group
having SUM(salary)>5000;
```

**Output:**

<img width="1553" height="363" alt="Screenshot 2026-12-01 at 10 26 43 AM" src="https://github.com/user-attachments/assets/ce0d5f12-0077-45ab-a862-c5fc48c313d4" />

**Question 10**
<img width="1553" height="424" alt="Screenshot 2026-12-01 at 10 26 52 AM" src="https://github.com/user-attachments/assets/bc1da43c-5cb5-4334-978e-edd3a3f5e0c2" />

```
SELECT address,AVG(salary)
FROM customer1
GROUP BY address
HAVING AVG(salary)>5000;
```

**Output:**
<img width="1551" height="416" alt="Screenshot 2026-12-01 at 10 27 00 AM" src="https://github.com/user-attachments/assets/675cb3c5-ab10-428a-a62c-d4b17900589e" />


## RESULT
Thus, the SQL queries to implement aggregate functions, GROUP BY, and HAVING clause have been executed successfully.
