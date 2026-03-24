# Display all columns from the employees table.

code: desc employees;

<img width="818" height="465" alt="image" src="https://github.com/user-attachments/assets/800c854b-6e09-43a5-a8d9-472ccf850e4c" />

# Display the first_name and last_name of all employees.

code: select first_name, last_name from employees;

<img width="661" height="627" alt="image" src="https://github.com/user-attachments/assets/cf9c289d-86da-42a9-b692-512a80283af7" />

# Display the employee_id, job_id, and salary of all employees.

code: select employee_id, job_id, salary from employees;

<img width="702" height="619" alt="image" src="https://github.com/user-attachments/assets/7cfdb2d2-6bbb-4d1e-bd15-ffe3bf93bc3e" />

# Display employees whose salary is greater than 10000.

code: select employee_id, first_name, last_name, job_id, salary from employees where salary>=10000;

<img width="897" height="621" alt="image" src="https://github.com/user-attachments/assets/c0677b96-c382-4df0-9103-17f1cb592014" />
