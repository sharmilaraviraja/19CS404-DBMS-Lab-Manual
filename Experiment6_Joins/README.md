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
--
-- Paste Question 1 here

<img width="842" height="632" alt="image" src="https://github.com/user-attachments/assets/f9db1f3b-e1df-451d-ba9f-7a74473819d2" />

```sql
SELECT s.name AS Salesman, c.cust_name, s.city
FROM salesman s
INNER JOIN customer c
ON s.city = c.city;
-- Paste your SQL code below for Question 1
```

**Output:**


<img width="1150" height="705" alt="image" src="https://github.com/user-attachments/assets/23ee99f2-5f71-48b9-8070-c0754c57317b" />


**Question 2**
---


<img width="1205" height="497" alt="image" src="https://github.com/user-attachments/assets/b9cd7486-93a3-44e6-a61e-fa5717237feb" />

```sql
SELECT s.name, c.cust_name, c.city, c.grade, c.salesman_id
FROM salesman s
LEFT JOIN customer c
ON s.salesman_id = c.salesman_id;

```

**Output:**

<img width="1307" height="591" alt="image" src="https://github.com/user-attachments/assets/b5b229ca-a4ff-4e1f-bbea-d8d6963be06b" />



**Question 3**
---

<img width="1308" height="605" alt="image" src="https://github.com/user-attachments/assets/fa07f756-163d-4ddf-a62a-f7d35d92b016" />

```sql
SELECT c.cust_name,
       c.city,
       c.grade,
       s.name AS Salesman,
       s.city
FROM customer c
INNER JOIN salesman s
ON c.salesman_id = s.salesman_id
WHERE c.grade < 300
ORDER BY c.customer_id ASC;
```

**Output:**


<img width="1323" height="532" alt="image" src="https://github.com/user-attachments/assets/30cf3743-ac80-443c-ba7a-a70bf3842169" />


**Question 4**
---


<img width="1257" height="620" alt="image" src="https://github.com/user-attachments/assets/d03243ef-c529-4d8a-8cf3-d200497de1f6" />

```sql
SELECT p.first_name, p.last_name
FROM patients p
INNER JOIN surgeries s
ON p.patient_id = s.patient_id
WHERE s.surgery_date BETWEEN '2024-01-01' AND '2024-01-31';
```

**Output:**

<img width="1327" height="477" alt="image" src="https://github.com/user-attachments/assets/e0d00954-0f82-4065-a71d-7642b7084bb2" />


**Question 5**
---
 

<img width="1397" height="782" alt="image" src="https://github.com/user-attachments/assets/3fee7f42-95a7-4c51-b6c3-9665fa272e8e" />

```sql
SELECT o.ord_no,
       o.ord_date,
       o.purch_amt,
       c.cust_name AS "Customer Name",
       c.grade,
       s.name AS Salesman,
       s.commission
FROM orders o
INNER JOIN customer c
ON o.customer_id = c.customer_id
INNER JOIN salesman s
ON o.salesman_id = s.salesman_id;
```

**Output:**


<img width="1252" height="472" alt="image" src="https://github.com/user-attachments/assets/5576fbbc-8fcf-44a7-967d-844499c5876b" />


**Question 6**
---


<img width="1251" height="746" alt="image" src="https://github.com/user-attachments/assets/c42435c8-59b2-4c08-a075-1734a4cf6e7c" />

```sql
SELECT c.cust_name,
       c.city,
       o.ord_no,
       o.ord_date,
       o.purch_amt AS "Order Amount"
FROM customer c
LEFT JOIN orders o
ON c.customer_id = o.customer_id
ORDER BY o.ord_date ASC;
```

**Output:**

<img width="1230" height="445" alt="image" src="https://github.com/user-attachments/assets/eb01b4bb-93f0-42a3-bb72-6460942e488c" />


**Question 7**
---

<img width="1332" height="726" alt="image" src="https://github.com/user-attachments/assets/42de40d5-b8fe-4419-a0e7-f6b8f14af895" />

```sql
SELECT p.*
FROM patients p
INNER JOIN appointments a
ON p.patient_id = a.patient_id
WHERE a.appointment_date BETWEEN '2024-01-01' AND '2024-01-31';
```

**Output:**

<img width="1216" height="416" alt="image" src="https://github.com/user-attachments/assets/4c022ee2-9448-4310-9e84-4fd3bc0be27c" />


**Question 8**
---

 <img width="1292" height="608" alt="image" src="https://github.com/user-attachments/assets/26b3a922-580f-4d99-84a3-af71b8544ca4" />

```sql
 SELECT p.first_name
FROM patients p
INNER JOIN surgeries s
ON p.patient_id = s.patient_id
WHERE s.surgery_date = '2024-01-15';
```

**Output:**


 <img width="1013" height="468" alt="image" src="https://github.com/user-attachments/assets/66fdf66a-460c-469a-bcce-4930798aa67e" />


**Question 9**
---

 <img width="1265" height="785" alt="image" src="https://github.com/user-attachments/assets/2f35a148-8b03-4389-a6e5-0b283628c31c" />


```sql
 SELECT o.ord_no,
       o.purch_amt,
       o.ord_date,
       c.cust_name,
       c.city AS customer_city,
       c.grade,
       s.name AS salesman_name,
       s.city AS salesman_city,
       s.commission
FROM orders o
INNER JOIN customer c
ON o.customer_id = c.customer_id
INNER JOIN salesman s
ON o.salesman_id = s.salesman_id;
```

**Output:**


 <img width="1227" height="790" alt="image" src="https://github.com/user-attachments/assets/6bf4231b-ad1d-4b88-b004-fb940fef443e" />

**Question 10**
---

 <img width="1251" height="460" alt="image" src="https://github.com/user-attachments/assets/82a67461-fdfc-463c-ac07-8373d84273f1" />

```sql
SELECT c.*
FROM customer c
LEFT JOIN orders o
ON c.customer_id = o.customer_id
WHERE o.ord_date BETWEEN '2012-08-01' AND '2012-08-30';
```

**Output:**

<img width="1266" height="526" alt="image" src="https://github.com/user-attachments/assets/cbdd61ed-7bc0-41c9-ad54-52603db34f50" />



## RESULT
Thus, the SQL queries to implement different types of joins have been executed successfully.
