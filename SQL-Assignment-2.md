# Display employee full name by concatenating FIRST_NAME and LAST_NAME
```
select first_name || '' || as full_name from employees;
```
<img width="1440" height="900" alt="Screenshot 2026-05-18 at 2 00 10 PM" src="https://github.com/user-attachments/assets/ed50ee25-cd24-47eb-89c4-120781d6fd65" />

# Show employee FIRST_NAME in uppercase and LAST_NAME in lowercase
```
SELECT UPPER(first_name) AS FIRST_NAME,LOWER(last_name) AS LAST_NAME FROM EMPLOYEES;
```
<img width="1440" height="900" alt="Screenshot 2026-05-18 at 2 12 57 PM" src="https://github.com/user-attachments/assets/2177deeb-49b7-47cd-8834-a72cb8c7073a" />

# Display employee names whose FIRST_NAME length > 6
```
SELECT first_name, last_name FROM EMPLOYEES WHERE LENGTH(first_name) > 6;
```
<img width="1440" height="900" alt="Screenshot 2026-05-18 at 2 40 23 PM" src="https://github.com/user-attachments/assets/abbcbf7d-d8e0-4da4-9dd2-7f28f1dc54bf" />

# Show employee details with annual salary
```
SELECT first_name,last_name,salary,salary * 12 AS annual_salary FROM EMPLOYEES;
```
<img width="1440" height="900" alt="Screenshot 2026-05-18 at 3 54 00 PM" src="https://github.com/user-attachments/assets/f7b144af-94a5-42f4-9bb1-9d11711eab1e" />

# Display employees whose commission is NULL
```
SELECT first_name,last_name,commission_pct FROM EMPLOYEES WHERE commission_pct IS NULL;
```
<img width="1440" height="900" alt="Screenshot 2026-05-18 at 4 15 08 PM" src="https://github.com/user-attachments/assets/41a52094-bdeb-478c-bdbd-4176e86f6561" />

# Show employees with commission amount, replacing NULL with 0
```
SELECT first_name,last_name,NVL(commission_pct, 0) AS commission FROM EMPLOYEES;
```
<img width="1440" height="900" alt="Screenshot 2026-05-18 at 4 22 05 PM" src="https://github.com/user-attachments/assets/270238cf-2ca8-4810-8608-918395052c60" />

# Display employee email IDs with @sha-infotech.com appended
```
SELECT email || '@sha-infotech.com' AS company_email FROM EMPLOYEES;
```
<img width="1440" height="900" alt="Screenshot 2026-05-18 at 4 29 02 PM" src="https://github.com/user-attachments/assets/a5d89e0d-4992-401d-9c6b-50e5538144be" />


# Display employees hired in the year 2005
```
SELECT first_name,last_name FROM EMPLOYEES WHERE EXTRACT(YEAR FROM hire_date) = 2005;
```
<img width="1440" height="900" alt="Screenshot 2026-05-18 at 4 38 11 PM" src="https://github.com/user-attachments/assets/fdf1b93b-4eb3-440c-89a9-78d34bb23b0a" />

# Display employees with rounded salary to nearest hundred
```
SELECT first_name,last_name,ROUND(salary, -2) AS rounded_salary FROM EMPLOYEES;
```
<img width="1440" height="900" alt="Screenshot 2026-05-18 at 4 42 32 PM" src="https://github.com/user-attachments/assets/71a98007-d292-4a25-ad29-c9bc09d5796f" />

# Show employee details along with experience in years
```
SELECT first_name,last_name,hire_date,ROUND(MONTHS_BETWEEN(SYSDATE, hire_date) / 12, 2) AS experience_years FROM EMPLOYEES;
```
<img width="1440" height="900" alt="Screenshot 2026-05-18 at 4 51 58 PM" src="https://github.com/user-attachments/assets/4c564c0d-cc79-41c2-9818-cebaef2ac7ea" />


# Find the number of employees in each department
```
SELECT department_id,COUNT(*) AS total_employees FROM EMPLOYEES GROUP BY department_id;
```
<img width="1440" height="900" alt="Screenshot 2026-05-18 at 5 00 32 PM" src="https://github.com/user-attachments/assets/edbef921-beec-45e6-b95f-7d4ffe50185e" />

# Display department-wise average salary
```
SELECT department_id,AVG(salary) AS avg_salary FROM EMPLOYEES GROUP BY department_id;
```
<img width="1440" height="900" alt="Screenshot 2026-05-18 at 5 04 19 PM" src="https://github.com/user-attachments/assets/d9920068-654b-4aeb-b9a5-ca90aa2ae9e0" />


# Show maximum salary in each department
```
SELECT department_id,MAX(salary) AS max_salary FROM EMPLOYEES GROUP BY department_id;
```
<img width="1440" height="900" alt="Screenshot 2026-05-18 at 5 08 47 PM" src="https://github.com/user-attachments/assets/23cbda87-8af6-4728-bd79-b3c91b156163" />


# Find departments having more than 5 employees
```
SELECT department_id,COUNT(*) AS total_employees FROM EMPLOYEES GROUP BY department_id HAVING COUNT(*) > 5;
```
<img width="1440" height="900" alt="Screenshot 2026-05-18 at 5 29 25 PM" src="https://github.com/user-attachments/assets/aae5d7dd-4ced-45ed-ba86-a4839d3c90db" />


# Display department-wise total salary expense
```
SELECT department_id,SUM(salary) AS total_salary FROM EMPLOYEES GROUP BY department_id;
```
<img width="1440" height="900" alt="Screenshot 2026-05-18 at 5 34 24 PM" src="https://github.com/user-attachments/assets/f58a1d4b-71b7-4288-87d6-7e322cda7a61" />


# Find job-wise average salary
```
SELECT job_id, AVG(salary) AS avg_salary FROM EMPLOYEES GROUP BY job_id;
```
<img width="1440" height="900" alt="Screenshot 2026-05-18 at 5 39 03 PM" src="https://github.com/user-attachments/assets/f0c500d6-df45-41d0-85f7-5976e32f58d7" />

# Show departments where average salary > 8000
```
SELECT department_id,AVG(salary) AS avg_salary FROM EMPLOYEES GROUP BY department_id HAVING AVG(salary) > 8000;
```
<img width="1440" height="900" alt="Screenshot 2026-05-18 at 5 44 00 PM" src="https://github.com/user-attachments/assets/85927c70-f79b-4c0a-880e-5a4d3ddf4dc9" />


# Display minimum and maximum salary for each job_id
```
SELECT job_id,MIN(salary) AS min_salary,MAX(salary) AS max_salary FROM EMPLOYEES GROUP BY job_id;
```
<img width="1440" height="900" alt="Screenshot 2026-05-18 at 5 48 18 PM" src="https://github.com/user-attachments/assets/5ff7f224-1371-40a9-b261-cf09ac97adbc" />


# Display employees who earn more than the average salary
```
SELECT first_name,last_name,salary FROM EMPLOYEES WHERE salary > (SELECT AVG(salary) FROM EMPLOYEES);
```
<img width="1440" height="900" alt="Screenshot 2026-05-18 at 5 54 39 PM" src="https://github.com/user-attachments/assets/e59641d8-5b19-452f-b089-aee14000edd7" />

# Find employees earning maximum salary in the company
```
SELECT first_name,last_name,salary FROM EMPLOYEES WHERE salary = (SELECT MAX(salary) FROM EMPLOYEES);
```
<img width="1440" height="900" alt="Screenshot 2026-05-18 at 6 00 25 PM" src="https://github.com/user-attachments/assets/abc6257b-5dff-4ca9-8ab4-27233412a137" />

# Display employees who earn more than their department’s average salary
```
SELECT e.first_name,e.last_name,e.salary,e.department_id FROM EMPLOYEES e WHERE e.salary > (SELECT AVG(salary) FROM EMPLOYEES WHERE department_id = e.department_id);
```
<img width="1440" height="900" alt="Screenshot 2026-05-18 at 6 08 26 PM" src="https://github.com/user-attachments/assets/640a1071-8036-4a5c-810f-470d52ddc658" />


# Find employees working in the same department as Steven King.
```
SELECT first_name,last_name,department_id FROM EMPLOYEES WHERE department_id =(SELECT department_id FROM EMPLOYEES WHERE first_name ='Steven'AND last_name = 'King');
```
<img width="1440" height="900" alt="Screenshot 2026-05-18 at 7 18 19 PM" src="https://github.com/user-attachments/assets/c73f20d3-e62b-4f0a-80ab-5e6c87782a81" />


# Display employees who have the same job as employee 102
```
SELECT employee_id,job_id FROM EMPLOYEES WHERE job_id =(SELECT job_id FROM EMPLOYEES WHERE employee_id = 102);
```
<img width="1440" height="900" alt="Screenshot 2026-05-18 at 7 24 38 PM" src="https://github.com/user-attachments/assets/e949c349-4b68-44c7-b36a-007e6df3da20" />


# Find employees whose salary is greater than all employees in department 50
```
SELECT first name,last_name,salary,department_id FROM EMPLOYEES WHERE salary > ALL (SELECT salary FROM EMPLOYEES WHERE department_id = 50);
```
<img width="1440" height="900" alt="Screenshot 2026-05-18 at 7 31 09 PM" src="https://github.com/user-attachments/assets/5c4de15e-1c23-4c9a-8262-345200f2e7d3" />


# Display employees who earn the second highest salary
```
SELECT first_name,last_name,salary FROM EMPLOYEES WHERE salary =(SELECT MAX(salary) FROM EMPLOYEES WHERE salary < (SELECT MAX(salary) FROM EMPLOYEES));
```
<img width="1440" height="900" alt="Screenshot 2026-05-18 at 7 42 49 PM" src="https://github.com/user-attachments/assets/589897ff-edae-479f-93f6-fbfc3186262d" />




