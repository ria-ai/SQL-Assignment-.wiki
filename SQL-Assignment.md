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

# Display employees whose job_id is 'MAN'
```
select employee_id,first_name,last_name,salary,department_id,job_id from employees where job_id like '%MAN%';
```
<img width="1440" height="900" alt="Screenshot 2026-05-13 at 6 39 41 AM" src="https://github.com/user-attachments/assets/3bce3410-c39d-4d52-8cec-762cb70e9e2c" />

# List employees without department 
```
select emloyee_id,first_name,last_name,salary,department_id from employees where department_id is null;
```
<img width="1440" height="900" alt="Screenshot 2026-05-12 at 10 47 00 AM" src="https://github.com/user-attachments/assets/7217c113-1974-4115-a2df-495450062a34" />

# Show employees with a commission percentage
```
select employee_id,first_name,last_name,salary,department_id,commmission_pct where commission_pct is not null;
```
<img width="1440" height="900" alt="Screenshot 2026-05-12 at 3 16 12 PM" src="https://github.com/user-attachments/assets/0a53d836-41dc-4a8d-8ab8-9b60ab3f4048" />

# Get employees without a manager
```
select employee_id,first_name,last_name,salary,department_id,manager_id from employees where manager_id is null;
```
<img width="1440" height="900" alt="Screenshot 2026-05-12 at 10 57 38 AM" src="https://github.com/user-attachments/assets/3d583aac-c8cd-4f19-bf86-f678eba87c9e" />

# Retrieve employee names and salaries, PF 10% of salary, HRA 12% of Salary and Total
# Salary = Salary +HRA-PF
```
select employee_id,first_name,last_name,salary,salary *0.10 as PF,salary * 0.12 as HRA,salary + (salary * 0.12) - (salary * 0.10) as Total salary from employees;
```
<img width="1440" height="900" alt="Screenshot 2026-05-12 at 11 54 17 AM" src="https://github.com/user-attachments/assets/4f973a6c-6351-4a83-adb8-fb8f3dc0c0d4" />

# Select the employees whose last name start with ‘L’
```
select first_name,last_name from employees where last_name like 'L%';
```
<img width="1440" height="900" alt="Screenshot 2026-05-12 at 11 57 38 AM" src="https://github.com/user-attachments/assets/d5414390-bcc1-46fa-b528-781a62526f87" />

# Select job IDs from employees table
```
select job_id from employees;
```
<img width="1440" height="900" alt="Screenshot 2026-05-12 at 11 59 56 AM" src="https://github.com/user-attachments/assets/016824ba-988e-4f96-885c-38df6d5b2b35" />

# Find the employees in department 50
```
select first_name,last_name,department_id from employees where department_id = 50;
```
<img width="1440" height="900" alt="Screenshot 2026-05-12 at 12 04 41 PM" src="https://github.com/user-attachments/assets/1aefeff5-a672-41cc-a6ff-ca98c1971330" />

# List employees with first names starting with 'A'
```
select first_name,last_name from employees where first_name like 'A%';
```
<img width="1440" height="900" alt="Screenshot 2026-05-12 at 12 07 57 PM" src="https://github.com/user-attachments/assets/895a1ad1-77b6-4e55-ba8c-facebae9c084" />

# Find employees whose names contain the letter 'e'
```
select first_name,last_name from employees where first_name like '%e%' or last_name like '%e%';
```
<img width="1440" height="900" alt="Screenshot 2026-05-12 at 12 11 55 PM" src="https://github.com/user-attachments/assets/636efe8f-cfd5-48cf-abb3-4826a6fa198c" />

# Display employees having First Name start with ‘P’ and working in department 80
```
select first_name,last_name,department_id from employees where first_name like 'P%' and department_id = 80;
```
<img width="1440" height="900" alt="Screenshot 2026-05-12 at 12 16 10 PM" src="https://github.com/user-attachments/assets/afba3f8f-3343-4fc8-b01d-e490c08d8a40" />

# Show the full name (first + last name) of each employee
```
select first_name || ' ' || last_name as full name from employees;
```
<img width="1440" height="900" alt="Screenshot 2026-05-12 at 12 21 10 PM" src="https://github.com/user-attachments/assets/658a70bc-d602-4591-87bf-c3cb94de1794" />

# List employees where the salary is between 3000 and 6000
```
select first_name,last_name,salary from employees where salary between 3000 and 6000;
```
<img width="1440" height="900" alt="Screenshot 2026-05-12 at 12 25 02 PM" src="https://github.com/user-attachments/assets/f3e2863d-7597-4f77-816c-d9d57eaa75e5" />

# Show the employee’s first name who receive a commission
```
select employee_id,first_name,commission_pct from employees where commission_pct is not null;
```
<img width="1440" height="900" alt="Screenshot 2026-05-12 at 3 22 57 PM" src="https://github.com/user-attachments/assets/970fa398-00ae-4011-a785-6c81148de6b7" />

# List employees who don’t receive a commission
```
select employee_id,first_name,last_name,commission_pct from employees where commission_pct is not null;
```
<img width="1440" height="900" alt="Screenshot 2026-05-14 at 3 27 59 PM" src="https://github.com/user-attachments/assets/411c0970-75e6-4985-83d4-9490db7299f6" />




