# Write a query to display employee names and their department names
```
SELECT e.first_name,e.last_name,d.department_name FROM EMPLOYEES e JOIN DEPARTMENTS d ON e.department_id = d.department_id;
```
