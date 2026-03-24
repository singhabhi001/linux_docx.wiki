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

# Display employees whose salary is less than 5000.

code: select employee_id, first_name, last_name, job_id, salary from employees where salary<=5000;

<img width="901" height="610" alt="image" src="https://github.com/user-attachments/assets/e0aa44a1-b660-4271-94af-620b00c7b981" />

# Display employees who belong to department_id = 90.

code: select employee_id, first_name, last_name, job_id, salary from employees where department_id=90;

<img width="902" height="242" alt="image" src="https://github.com/user-attachments/assets/eb8a9c6f-63ba-4aec-adf8-e3b2c8974cc5" />

# Display employees who work as 'IT_PROG'.

code: select employee_id, first_name, last_name, job_id, salary from employees where job_id='IT_PROG';

<img width="894" height="258" alt="image" src="https://github.com/user-attachments/assets/acf93464-87ad-4aa4-9d4d-d4372e9aa1cf" />

# Display employees whose salary is between 8000 and 12000.

code: select employee_id, first_name, last_name, job_id, salary from employees where salary between 8000 and 12000;

<img width="808" height="622" alt="image" src="https://github.com/user-attachments/assets/5cc9e2ac-730c-4371-8917-965fa9c877a1" />

# Display employees whose department_id is 10, 20, 30.

code: select employee_id, first_name, last_name, job_id, salary, department_id from employees where department_id in (10, 20, 30);

<img width="894" height="367" alt="image" src="https://github.com/user-attachments/assets/d2f3ee8e-ecee-4228-a65b-2108bc67d9b7" />

# Display employees whose department_id is not 50.

code: select employee_id, first_name, last_name, job_id, salary, department_id from employees where department_id!=50;

<img width="808" height="632" alt="image" src="https://github.com/user-attachments/assets/a7d6fead-c063-4ff5-9e6b-f09ed512ad75" />
