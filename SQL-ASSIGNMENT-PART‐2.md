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

