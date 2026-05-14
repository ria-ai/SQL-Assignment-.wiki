#  Select all columns from the EMPLOYEES table
```
select employee_id,first_name,last_name,email,phone_number,hire_date,job_id,salary,commission_pct,manager_id,department_id from employees; 
```
<img width="1440" height="900" alt="Screenshot 2026-05-13 at 10 03 10 PM" src="https://github.com/user-attachments/assets/a419d96f-888c-41a4-b589-a4719ff5be55" />

# Retrieve the first and last names of all employees
```
select employee_id,first_name,last_name from employees;
```
<img width="1440" height="900" alt="Screenshot 2026-05-11 at 9 20 42 PM" src="https://github.com/user-attachments/assets/f5f03105-54f3-4c8e-a0b8-ad02219264e2" />

# Show all employees whose salary greater then 4000 or less then 14000
```
select employee_id,first_name,last_name,salary,department_id from employees where salary > 4000 or salary < 14000;
````
<img width="1440" height="900" alt="Screenshot 2026-05-12 at 10 31 20 AM" src="https://github.com/user-attachments/assets/38786680-f4c3-41cf-a552-e2a6b5f9ad79" />

# List employees whose salary is greater than 5000
```
select employee_id,first_name,last_name,salary,department_id from employees where salary > 5000;
```
<img width="1440" height="900" alt="Screenshot 2026-05-12 at 10 31 20 AM" src="https://github.com/user-attachments/assets/38786680-f4c3-41cf-a552-e2a6b5f9ad79" />

# Find employees who work in department 90
```
select employee_id,first_name,last_name,salary,department_id from employees where department_id = 90;
```
<img width="1440" height="900" alt="Screenshot 2026-05-12 at 10 37 58 AM" src="https://github.com/user-attachments/assets/258e3d0e-9d41-4e24-a695-69b09f3b8f7c" />


