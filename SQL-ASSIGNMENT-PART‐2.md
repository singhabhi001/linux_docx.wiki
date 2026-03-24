# Display the first name and last name of all employees in uppercase.

code: Select upper(first_name), upper(last_name) from employees;

<img width="790" height="611" alt="image" src="https://github.com/user-attachments/assets/da80a358-4f07-41d5-8a97-fa56d4a6244a" />
<img width="789" height="294" alt="image" src="https://github.com/user-attachments/assets/22836f6e-209f-48b2-939d-1efe6c7c37b0" />

# Display the first name of all employees in lowercase.

code: Select lower(first_name) from employees;

<img width="601" height="596" alt="image" src="https://github.com/user-attachments/assets/561ca4ee-1086-43f3-9790-a3d0a95dc704" />

# Display the first name and last name using INITCAP (capitalize first letter only).

code: Select initcap(first_name), initcap(last_name) from employees;

<img width="816" height="602" alt="image" src="https://github.com/user-attachments/assets/b48648c3-5631-4a40-a3db-3f7500f5f5e7" />
<img width="814" height="275" alt="image" src="https://github.com/user-attachments/assets/1184fafa-f63e-41ac-bb88-4b57041c0c77" />

# Display the first name and its length.

code: Select first_name, length(first_name) from employees;

<img width="709" height="601" alt="image" src="https://github.com/user-attachments/assets/1cdc542a-f944-4b03-b844-0412307bebca" />

#  Display the first name and show only the first three characters

code: Select first_name, substr(first_name, 1, 4) from employees;

<img width="758" height="613" alt="image" src="https://github.com/user-attachments/assets/ef1981ad-4bdf-4f29-bb09-34451423c049" />
<img width="758" height="273" alt="image" src="https://github.com/user-attachments/assets/4fb61363-d386-493c-856b-7b41b4bfaf1a" />

# Display the first name and replace all occurrences of ‘a’ with ‘@’

code: Select first_name, replace(first_name, 'a','@') from employees;

<img width="831" height="615" alt="image" src="https://github.com/user-attachments/assets/a50cc109-66b1-443f-9635-98d580b84acd" />
<img width="835" height="279" alt="image" src="https://github.com/user-attachments/assets/908e3105-12df-46cb-8731-e61d627d5149" />

# Display the first name right-padded with * up to 15 characters.

code: Select first_name, rpad(first_name, 15, '*') from employees;

<img width="899" height="639" alt="image" src="https://github.com/user-attachments/assets/074e05d4-2875-4bc0-97e6-b5915964e9c3" />

# Display the first name left-padded with # up to 20 characters.

code: Select first_name, lpad(first_name, 20, '#') from employees;

<img width="898" height="593" alt="image" src="https://github.com/user-attachments/assets/9127bf73-5d8f-47d1-aa38-37ccc929df91" />

# Display the first name and last name concatenated as Full_Name.

code: Select first_name, last_name, first_name || ' ' || last_name as Full_Name from employees;

<img width="893" height="611" alt="image" src="https://github.com/user-attachments/assets/7d94137c-dcf0-4511-ba4e-548941f79871" />
<img width="895" height="273" alt="image" src="https://github.com/user-attachments/assets/62e75d9f-ec4f-40d0-9270-541cbebcc11b" />

# Display the employee name, salary, and the rounded salary to the nearest thousand

code: Select first_name, salary, round(salary) from employees;

<img width="734" height="607" alt="image" src="https://github.com/user-attachments/assets/d2a45e14-7c76-4429-a4aa-5654ebd6036e" />

#  Display the employee name, salary, and the truncated salary to the nearest hundred.

code: Select first_name, salary, trunc(salary, -2P from employees;

<img width="788" height="602" alt="image" src="https://github.com/user-attachments/assets/fdf8b9f9-15be-4299-ba37-2510a228d278" />

# Display the employee name and salary raised to power 2.

code: Select first_name, salary, power(salary,2) from employees;

<img width="781" height="599" alt="image" src="https://github.com/user-attachments/assets/bf9f0614-f8b1-4f2f-8a50-78e50e7fa28e" />
<img width="781" height="282" alt="image" src="https://github.com/user-attachments/assets/2a5e33ed-bbe8-4c66-bf55-08b50f96e287" />

# Display the employee name, commission_pct, and the total pay

code: Select first_name, commission_pct, salary, (salary +(salary * commission_pct)) as "Total Pay" from employees;

<img width="896" height="609" alt="image" src="https://github.com/user-attachments/assets/4db274a1-a4cb-41e2-bc55-2ae95598b2a9" />

# Display the employee name and their hire date in the format DD-MON-YYYY

code: Select first_name, to_char(hire_date, 'DD-MON-YYYY') from employees;

<img width="896" height="603" alt="image" src="https://github.com/user-attachments/assets/44b8873c-d6b8-47c8-8e9e-67f60430ef32" />
<img width="890" height="418" alt="image" src="https://github.com/user-attachments/assets/df90f259-2981-4a54-a493-02ac7f7e0c35" />

#  Display the employee name, hire_date, and next Monday after hire_date

code: select first_name, hire_date, next_day(hire_date, 'Monday') from employees;

<img width="897" height="591" alt="image" src="https://github.com/user-attachments/assets/dc66006e-b41d-4a03-a2de-a47c5888e30b" />

# Display the employee name, hire_date, and last day of the hire month.

code: select first_name, hire_date, last_day(hire_date) from employees;

<img width="843" height="593" alt="image" src="https://github.com/user-attachments/assets/523e82f2-64ed-4a20-86b0-12497eb0fd30" />

# Display the employee name and the number of months worked till today

code: select first_ name, months_between(sysdate, hire_date) as "months worked" from employees;

<img width="895" height="618" alt="image" src="https://github.com/user-attachments/assets/e450f7af-4607-4281-834a-d16b051bc187" />

# Display the employee name and the hire year

code: select first_ name, to_char(hire_date, 'YYYY') as "hire year" from employees;

<img width="896" height="596" alt="image" src="https://github.com/user-attachments/assets/e4b7f0d3-ed23-4d14-ad12-a74c0a71fa06" />

# Display the employee name and hire_date + 30 days using date arithmetic.

code: select first_ name, hire_date, hire_date+30 from employees;

<img width="820" height="615" alt="image" src="https://github.com/user-attachments/assets/5331f284-bca7-4b44-92ce-d7b3ada66288" />

# Display the employee name, hire_date, and add 6 months to hire_date using ADD_MONTHS.

code: select first_ name, hire_date, add_months(hire_date, 6) from employees;

<img width="898" height="598" alt="image" src="https://github.com/user-attachments/assets/189986aa-eb5f-4647-bc64-446213ec612a" />

# Display the employee name and the day name (e.g., Monday, Tuesday) of their hire_date

code: select first_ name, to_char(hire_date, 'DAY') from employees;

<img width="840" height="604" alt="image" src="https://github.com/user-attachments/assets/388a7a9c-069c-4cc1-a9e3-33125b330807" />

