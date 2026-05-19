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



