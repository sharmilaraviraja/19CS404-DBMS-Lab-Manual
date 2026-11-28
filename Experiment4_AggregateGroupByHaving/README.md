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
--

<img width="911" height="487" alt="Screenshot 2026-11-28 091618" src="https://github.com/user-attachments/assets/4ca82558-f670-4301-8304-b924643f510e" />
-- Paste Question 1 here

```sql
SELECT Address ,COUNT(PatientID) AS TotalPatients
FROM Patients
GROUP BY Address;

-- Paste your SQL code below for Question 1
```

**Output:**
<img width="817" height="523" alt="Screenshot 2026-11-28 091741" src="https://github.com/user-attachments/assets/65089e00-95f1-416a-8d8c-11e8613ff7ff" />

![Output1](output.png)

**Question 2**
---
-- Paste Question 2 here
<img width="712" height="487" alt="Screenshot 2026-11-28 092136" src="https://github.com/user-attachments/assets/38e357a0-0c00-44e4-8de3-38b65a440051" />
<img width="712" height="487" alt="Screenshot 2026-11-28 092136" src="https://github.com/user-attachments/assets/d0c58ac0-bb41-4325-8e6a-4dcffc699eda" />
<img width="712" height="487" alt="Screenshot 2026-11-28 092136" src="https://github.com/user-attachments/assets/47887ca7-eac0-43af-8e3e-fb606e87b60b" />
<img width="712" height="487" alt="Screenshot 2026-11-28 092136" src="https://github.com/user-attachments/assets/6837892b-553c-4a04-8222-36c0993a363a" />
<img width="928" height="597" alt="Screenshot 2026-11-28 091858" src="https://github.com/user-attachments/assets/14c15b53-b279-4a9c-9812-5f0a44bf772f" />

```sql
SELECT
strftime('%Y-%m',Date) AS Month,
COUNT(RecordID)AS TotalRecords
FROM 
MedicalRecords
GROUP BY
Month
ORDER BY
Month ;


-- Paste your SQL code below for Question 2
```

**Output:**
<img width="712" height="487" alt="Screenshot 2026-11-28 092136" src="https://github.com/user-attachments/assets/1e29316b-8ad6-4458-bf9b-3d592ab93301" />

![Output2](output.png)

**Question 3**
---


-- Paste Question 3 here
<img width="905" height="433" alt="Screenshot 2026-11-28 092450" src="https://github.com/user-attachments/assets/cbf04fc3-fd3b-4669-abb0-637432dd7be9" />

```sql
SELECT Gender,COUNT(*) AS TotalPatients
FROM Patients
GROUP BY Gender
ORDER BY Gender;

-- Paste your SQL code below for Question 3
```

**Output:**
<img width="781" height="468" alt="Screenshot 2026-11-28 092549" src="https://github.com/user-attachments/assets/c0f931cb-21ea-4234-9c84-159caa560681" />

![Output3](output.png)

**Question 4**
---
-- Paste Question 4 here
<img width="720" height="517" alt="Screenshot 2026-11-28 092612" src="https://github.com/user-attachments/assets/80b1341f-6e02-4cb3-8fa4-f444d8113b86" />

```sql
SELECT MAX(purch_amt) AS MAXIMUM
FROM orders;

-- Paste your SQL code below for Question 4
```

**Output:**
<img width="700" height="530" alt="Screenshot 2026-11-28 092714" src="https://github.com/user-attachments/assets/475fc941-2413-40a6-b9d9-0c5b5d3acfe4" />
<img width="700" height="530" alt="Screenshot 2026-11-28 092714" src="https://github.com/user-attachments/assets/7a6a53d1-8070-4b9a-aa65-1ba776aa9441" />
<img width="710" height="402" alt="Screenshot 2026-11-28 092701" src="https://github.com/user-attachments/assets/cf1bf796-cce4-495f-b958-8ad4287c4594" />

![Output4](output.png)

**Question 5**
---
-- Paste Question 5 here
<img width="700" height="530" alt="Screenshot 2026-11-28 092714" src="https://github.com/user-attachments/assets/87761141-c0d7-4f1d-b2f0-53667f812fb2" />


```sql
SELECT name AS fruit_name,inventory AS lowest_quantity
FROM fruits
WHERE inventory =(SELECT MIN(inventory) FROM fruits);<img width="743" height="383" alt="Screenshot 2026-11-28 092747" src="https://github.com/user-attachments/assets/be37e9db-5464-435a-abdd-7fbf64733787" />



-- Paste your SQL code below for Question 5
```

**Output:**

![Output5](output.png)
<img width="743" height="383" alt="Screenshot 2026-11-28 092747" src="https://github.com/user-attachments/assets/097aeae0-e602-45d5-925b-683887e1c515" />

**Question 6**
---
-- Paste Question 6 here
<img width="697" height="548" alt="Screenshot 2026-11-28 092934" src="https://github.com/user-attachments/assets/2dc06caf-c4ea-4463-9a54-a8b226ba5974" />

```sql
SELECT MIN(purch_amt)AS MINIMUM
FROM orders;

-- Paste your SQL code below for Question 6
```

**Output:**
<img width="697" height="548" alt="Screenshot 2026-11-28 092934" src="https://github.com/user-attachments/assets/e2a4780f-9961-42e1-b75b-a6c156156a90" />

![Output6](output.png)

**Question 7**
---
-- Paste Question 7 here
<img width="760" height="485" alt="Screenshot 2026-11-28 092835" src="https://github.com/user-attachments/assets/b4dc7508-e104-48ce-9124-aa9e9b138643" />

```sql
SELECT COUNT(customer_id) AS COUNT FROM Customer;

-- Paste your SQL code below for Question 7
```

**Output:**
<img width="425" height="353" alt="Screenshot 2026-11-28 092915" src="https://github.com/user-attachments/assets/03a42c6f-d3e2-4af9-9a68-076a52f8e67f" />

![Output7](output.png)

**Question 8**
---
-- Paste Question 8 here
<img width="688" height="528" alt="Screenshot 2026-11-28 093217" src="https://github.com/user-attachments/assets/209e3b03-09a9-4650-a425-f755d74685c3" />
<img width="827" height="576" alt="Screenshot 2026-11-28 093126" src="https://github.com/user-attachments/assets/0297f0d1-c286-44ae-be90-7112a45a6fb5" />

```sql
SELECT occupation,MIN(workhour)
FROM employee1
GROUP BY occupation
HAVING MIN(workhour)>8;SELECT occupation,MIN(workhour)
FROM employee1
GROUP BY occupation
HAVING MIN(workhour)>8;


-- Paste your SQL code below for Question 8
```

**Output:**
<img width="728" height="481" alt="Screenshot 2026-11-28 093102" src="https://github.com/user-attachments/assets/89c60bd6-399f-41cd-a2fd-b8a8765ce9a4" />


![Output8](output.png)

**Question 9**
---
-- Paste Question 9 here
<img width="817" height="502" alt="Screenshot 2026-11-28 093012" src="https://github.com/user-attachments/assets/b6921de1-dc43-43a1-a095-e5bda414abfe" />

```sql
SELECT age,SUM(income)
FROM employee
GROUP BY age
HAVING SUM(income)>1000000;
-- Paste your SQL code below for Question 9
```

**Output:**
<img width="728" height="481" alt="Screenshot 2026-11-28 093102" src="https://github.com/user-attachments/assets/89c60bd6-399f-41cd-a2fd-b8a8765ce9a4" />

![Output9](output.png)

**Question 10**
---
-- Paste Question 10 here

<img width="865" height="493" alt="Screenshot 2026-11-28 093256" src="https://github.com/user-attachments/assets/d9b7bc55-4afb-4efc-b562-064bb9e0c306" />

```sql
SELECT occupation,AVG(workhour)
FROM employee1
GROUP BY occupation
HAVING AVG(workhour)BETWEEN 10 AND 12;

-- Paste your SQL code below for Question 10
```

**Output:**
<img width="826" height="486" alt="Screenshot 2026-11-28 093321" src="https://github.com/user-attachments/assets/d9002759-dd7e-4c11-9b36-c610ddd45882" />
![Output10](output.png)


## RESULT
Thus, the SQL queries to implement aggregate functions, GROUP BY, and HAVING clause have been executed successfully.
