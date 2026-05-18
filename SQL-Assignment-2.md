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




