# Write a query to display employee names and their department names
```
SELECT e.first_name,e.last_name,d.department_name FROM EMPLOYEES e JOIN DEPARTMENTS d ON e.department_id = d.department_id;
```
<img width="1440" height="900" alt="Screenshot 2026-05-19 at 8 14 13 PM" src="https://github.com/user-attachments/assets/f0c476c0-569b-470c-a7cb-af53378298d1" />


# Display employee name, job title, and department name for all employees
```
SELECT e.first_name, e.last_name,j.job_title,d.department_name FROM EMPLOYEES e JOIN JOBS j ON e.job_id = j.job_id JOIN DEPARTMENTS d ON e.department_id = d.department_id;
```
<img width="1440" height="900" alt="Screenshot 2026-05-19 at 8 29 04 PM" src="https://github.com/user-attachments/assets/fc38692e-f978-4bce-a690-288b8a90cde0" />


# List all employees who do not belong to any department
```
SELECT first_name,last_name,department_id FROM EMPLOYEES WHERE department_id IS NULL;
```
<img width="1440" height="900" alt="Screenshot 2026-05-19 at 8 33 34 PM" src="https://github.com/user-attachments/assets/ebe72a72-e303-4b27-a9b1-49f3f21d07cf" />

# Write a query to show department names along with the city they are located in
```
SELECT d.department_name,l.city FROM DEPARTMENTS d JOIN LOCATIONS l ON d.location_id = l.location_id;
```
<img width="1440" height="900" alt="Screenshot 2026-05-19 at 8 39 58 PM" src="https://github.com/user-attachments/assets/bb91169b-97d1-4a76-b474-7d03ce387335" />


# Display employee name, manager name, and department name
```
SELECT e.first_name || ' ' || e.last_name AS employee_name,
       m.first_name || ' ' || m.last_name AS manager_name,
       d.department_name
FROM EMPLOYEES e
LEFT JOIN EMPLOYEES m
ON e.manager_id = m.employee_id
LEFT JOIN DEPARTMENTS d
ON e.department_id = d.department_id;
```
<img width="1440" height="900" alt="Screenshot 2026-05-19 at 9 06 19 PM" src="https://github.com/user-attachments/assets/4dfff0d6-37a8-4c6f-8fbe-d94afe8346df" />

# List all employees who work in the same department as their manager
```
SELECT e.first_name || ' ' || e.last_name AS employee_name,
       m.first_name || ' ' || m.last_name AS manager_name,
       e.department_id
FROM EMPLOYEES e
JOIN EMPLOYEES m
ON e.manager_id = m.employee_id
WHERE e.department_id = m.department_id;
```
<img width="1440" height="900" alt="Screenshot 2026-05-20 at 9 58 46 AM" src="https://github.com/user-attachments/assets/c3adb138-3eb4-4453-a6a6-555c3c492c4c" />

# Show employees whose salary is greater than their manager’s salary
```
SELECT e.first_name || ' ' || e.last_name AS employee_name,
       e.salary AS employee_salary,
       m.first_name || ' ' || m.last_name AS manager_name,
       m.salary AS manager_salary
FROM EMPLOYEES e
JOIN EMPLOYEES m
ON e.manager_id = m.employee_id
WHERE e.salary > m.salary;
```
<img width="1440" height="900" alt="Screenshot 2026-05-20 at 10 20 43 AM" src="https://github.com/user-attachments/assets/3df75942-9c41-44a2-a689-2171b6495eb1" />

# Display department name and the number of employees in each department
```
SELECT d.department_name,
       COUNT(e.employee_id) AS total_employees
FROM DEPARTMENTS d
LEFT JOIN EMPLOYEES e
ON d.department_id = e.department_id
GROUP BY d.department_name;
```
<img width="1440" height="900" alt="Screenshot 2026-05-20 at 10 25 55 AM" src="https://github.com/user-attachments/assets/908f34a8-2eaf-4fa7-bf61-1f8bf32cb996" />

# Write a query to show employees and their job grades based on salary range(assume job grades table exists or simulate using CASE).
```
SELECT first_name,
       last_name,
       salary,
       CASE
           WHEN salary >= 20000 THEN 'Grade A'
           WHEN salary >= 10000 THEN 'Grade B'
           WHEN salary >= 5000 THEN 'Grade C'
           ELSE 'Grade D'
       END AS job_grade
FROM EMPLOYEES;
```
<img width="1440" height="900" alt="Screenshot 2026-05-20 at 10 36 43 AM" src="https://github.com/user-attachments/assets/e63b9ac5-d9d5-4359-8c5f-949b3f09d668" />

# List all departments, including those with no employees
```
SELECT d.department_id,
       d.department_name,
       e.first_name,
       e.last_name
FROM DEPARTMENTS d
LEFT JOIN EMPLOYEES e
ON d.department_id = e.department_id;
```
<img width="1440" height="900" alt="Screenshot 2026-05-20 at 10 49 58 AM" src="https://github.com/user-attachments/assets/5fd5bea6-8b70-4eb1-bace-52786d4cc4c1" />

# Display employees hired after their manager was hired
```
SELECT e.first_name || ' ' || e.last_name AS employee_name,
       e.hire_date AS employee_hire_date,
       m.first_name || ' ' || m.last_name AS manager_name,
       m.hire_date AS manager_hire_date
FROM EMPLOYEES e
JOIN EMPLOYEES m
ON e.manager_id = m.employee_id
WHERE e.hire_date > m.hire_date;
```
<img width="1440" height="900" alt="Screenshot 2026-05-20 at 11 18 08 AM" src="https://github.com/user-attachments/assets/0567ac05-e655-426f-a8b1-2aac6957e799" />

# Show employee name, department name, country name, and region name
```
SELECT e.first_name || ' ' || e.last_name AS employee_name,
       d.department_name,
       c.country_name,
       r.region_name
FROM EMPLOYEES e
JOIN DEPARTMENTS d
ON e.department_id = d.department_id
JOIN LOCATIONS l
ON d.location_id = l.location_id
JOIN COUNTRIES c
ON l.country_id = c.country_id
JOIN REGIONS r
ON c.region_id = r.region_id;
```
<img width="1440" height="900" alt="Screenshot 2026-05-20 at 2 19 18 PM" src="https://github.com/user-attachments/assets/76e83c76-4870-4b1b-8d0f-160e04a44911" />

# Write a query to find employees working in the ‘Sales’ department along with their location
```
SELECT e.first_name,
       e.last_name,
       d.department_name,
       l.city
FROM EMPLOYEES e
JOIN DEPARTMENTS d
ON e.department_id = d.department_id
JOIN LOCATIONS l
ON d.location_id = l.location_id
WHERE d.department_name = 'Sales';
```
<img width="1440" height="900" alt="Screenshot 2026-05-20 at 2 32 07 PM" src="https://github.com/user-attachments/assets/88ab46a0-f46b-4ec4-9a7b-7294998c5231" />


# List employees whose department is located in the same city as their manager’s department
```SELECT e.first_name || ' ' || e.last_name AS employee_name,
       l1.city AS employee_city,
       m.first_name || ' ' || m.last_name AS manager_name,
       l2.city AS manager_city
FROM EMPLOYEES e
JOIN EMPLOYEES m
ON e.manager_id = m.employee_id
JOIN DEPARTMENTS d1
ON e.department_id = d1.department_id
JOIN LOCATIONS l1
ON d1.location_id = l1.location_id
JOIN DEPARTMENTS d2
ON m.department_id = d2.department_id
JOIN LOCATIONS l2
ON d2.location_id = l2.location_id
WHERE l1.city = l2.city;
```
<img width="1440" height="900" alt="Screenshot 2026-05-20 at 3 34 14 PM" src="https://github.com/user-attachments/assets/be32f51f-5c0b-4437-9f2c-3f859197f10e" />

# Display department name, average salary, and maximum salary in each department
```
SELECT d.department_name,
       AVG(e.salary) AS avg_salary,
       MAX(e.salary) AS max_salary
FROM DEPARTMENTS d
LEFT JOIN EMPLOYEES e
ON d.department_id = e.department_id
GROUP BY d.department_name;
```
<img width="1440" height="900" alt="Screenshot 2026-05-20 at 3 40 44 PM" src="https://github.com/user-attachments/assets/31936132-c4b3-4c85-840b-42c35ce8107c" />

# Write a query to show employees who do not have a manager
```
SELECT first_name,last_name,manager_id
FROM EMPLOYEES
WHERE manager_id IS NULL;
```
<img width="1440" height="900" alt="Screenshot 2026-05-20 at 3 44 10 PM" src="https://github.com/user-attachments/assets/3f12e7e8-d0de-4206-9282-c4e7e9d69422" />

# Display job title and total salary paid for each job role
```
SELECT j.job_title,
       SUM(e.salary) AS total_salary
FROM EMPLOYEES e
JOIN JOBS j
ON e.job_id = j.job_id
GROUP BY j.job_title;
```
<img width="1440" height="900" alt="Screenshot 2026-05-20 at 3 48 57 PM" src="https://github.com/user-attachments/assets/f0a750e9-0ab4-4f04-9fde-837ce551e7f0" />

# List employees working in departments located in the United States
```
SELECT e.first_name,
       e.last_name,
       d.department_name,
       c.country_name
FROM EMPLOYEES e
JOIN DEPARTMENTS d
ON e.department_id = d.department_id
JOIN LOCATIONS l
ON d.location_id = l.location_id
JOIN COUNTRIES c
ON l.country_id = c.country_id
WHERE lower(c.country_name ) = 'United States of America';
```
<img width="1440" height="900" alt="Screenshot 2026-05-20 at 4 03 58 PM" src="https://github.com/user-attachments/assets/b252d6d1-f535-4879-88e9-d1382a20e05c" />

# Write a query to display employees and their previous job history (use JOB_HISTORY table)
```
SELECT e.first_name,
       e.last_name,
       jh.start_date,
       jh.end_date,
       j.job_title
FROM EMPLOYEES e
JOIN JOB_HISTORY jh
ON e.employee_id = jh.employee_id
JOIN JOBS j
ON jh.job_id = j.job_id;
```
<img width="1440" height="900" alt="Screenshot 2026-05-20 at 4 17 19 PM" src="https://github.com/user-attachments/assets/fb71c92f-8719-4003-a87f-e31ef9cf4535" />

# Display employees who changed jobs within the same department
```
SELECT e.employee_id,
       e.first_name,
       e.last_name,
       jh.department_id,
       jh.job_id AS previous_job,
       e.job_id AS current_job
FROM EMPLOYEES e
JOIN JOB_HISTORY jh
ON e.employee_id = jh.employee_id
WHERE jh.department_id = e.department_id
  AND jh.job_id <> e.job_id;
```
<img width="1440" height="900" alt="Screenshot 2026-05-20 at 4 24 15 PM" src="https://github.com/user-attachments/assets/0a1a4f2c-6e85-47eb-b45a-b2f61b38c2db" />






