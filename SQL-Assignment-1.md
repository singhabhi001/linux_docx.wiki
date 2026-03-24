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

# Display employees whose job_id is not 'SA_REP'.

code: select employee_id, first_name, last_name, job_id, salary, department_id from employees where job_id!='SA_REP';

<img width="807" height="619" alt="image" src="https://github.com/user-attachments/assets/ea2b596f-6c30-48ec-8782-c3e99cc8c074" />

# Display employees whose first_name starts with ‘A’.

code: select employee_id, first_name, last_name, job_id, salary, department_id from employees where first_name like 'A%';

<img width="806" height="308" alt="image" src="https://github.com/user-attachments/assets/53dda69e-edc6-4138-a065-665e76d142e0" />

# Display employees whose last_name ends with ‘n’.

code: select employee_id, first_name, last_name, job_id, salary, department_id from employees where last_name like '%n';

<img width="807" height="519" alt="image" src="https://github.com/user-attachments/assets/31f15337-bccf-4e6c-bed4-b0390ffe0da5" />

# Display employees whose first_name contains the letter ‘e’.

code: select employee_id, first_name, last_name, job_id, salary, department_id from employees where first_name like '%e%';

<img width="900" height="614" alt="image" src="https://github.com/user-attachments/assets/2a5ca494-1a43-4303-ab4e-fc6edd76b2c2" />
<img width="905" height="481" alt="image" src="https://github.com/user-attachments/assets/f4cfd2f4-7476-4ffb-9219-008a74dfdfb1" />

# Display employees whose manager_id is null.

code: select employee_id, first_name, last_name, job_id, salary, department_id, manger_id from employees where manager_id is null;

<img width="899" height="124" alt="image" src="https://github.com/user-attachments/assets/4755d0ab-5074-4d15-b440-06fadc5da423" />

# Display employees whose commission_pct is not null.

code: select employee_id, first_name, last_name, job_id, salary, department_id, manger_id, comission_pct from employees commission_pct is not null;

<img width="896" height="598" alt="image" src="https://github.com/user-attachments/assets/688a26dc-9cc7-494d-a2b6-6fd8b538fefe" />
<img width="897" height="416" alt="image" src="https://github.com/user-attachments/assets/beee9a1b-09aa-4cce-9c20-64353583509f" />

# Display employees who have job_id = 'SA_MAN' and salary greater then 10000.

code: select employee_id, first_name, last_name, job_id, salary, department_id from employees where job_id like 'SA_MAN';

<img width="902" height="200" alt="image" src="https://github.com/user-attachments/assets/ba5065b4-37e1-4b3e-a750-8e1ca27ac0dc" />

# Display employees who have department_id is 60 or job_id is 'IT_PROG'.

code: select employee_id, first_name, last_name, job_id, salary, department_id from employees where department_id=60 or job_id like 'IT_PROG';

<img width="897" height="206" alt="image" src="https://github.com/user-attachments/assets/cf94b174-621e-42ce-946f-16e8ab01399b" />

# Display employees whose department_id is between 40 and 100.

code: select employee_id, first_name, last_name, job_id, salary, department_id from employees where department_id between 40 and 100.

<img width="908" height="613" alt="image" src="https://github.com/user-attachments/assets/e599d5f3-4b54-40ab-aa59-72e2d41517e2" />
<img width="896" height="488" alt="image" src="https://github.com/user-attachments/assets/2d66dbff-d692-49c6-a3de-10ef621536af" />

# Display employees who do not have any commission_pct assigned.

code: select employee_id, first_name, last_name, job_id, salary, department_id, comission_pct from employees where commission_pct is null.

<img width="899" height="621" alt="image" src="https://github.com/user-attachments/assets/4e9c16f3-f2fc-4d8b-a8ea-ae1e57e49d8a" />
<img width="899" height="289" alt="image" src="https://github.com/user-attachments/assets/0d4789c9-468d-4c0c-92dd-3909f7107db8" />

