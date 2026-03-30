# 1. How to check SGA size

<img width="852" height="425" alt="image" src="https://github.com/user-attachments/assets/5af9e40c-2b19-45b6-8df9-1ec1f035fec6" />

# 2. How to check database up/running

<img width="844" height="563" alt="image" src="https://github.com/user-attachments/assets/b86bf58b-ad4b-43b9-b5f6-fc0ce2aa2398" />
<img width="677" height="70" alt="image" src="https://github.com/user-attachments/assets/f1110fc2-146d-46fc-bfa6-206aefdf0e6d" />

# 3. How to check Processes up/running

<img width="717" height="198" alt="image" src="https://github.com/user-attachments/assets/6be45b2b-f0d6-472a-8f16-1a8bc7f437e1" />

# 4. How to check Tablespace size

<img width="869" height="550" alt="image" src="https://github.com/user-attachments/assets/89bdb93c-5bf4-43df-8ade-7b9abbef3b3f" />
<img width="717" height="240" alt="image" src="https://github.com/user-attachments/assets/2f036147-870d-466b-9749-648dc84c4f81" />

# 5. How to resize datafile

Step 1: Create a datafile.

code: create tablespace Abhishek datafile '/u01/app/oracle/oradata/PROD/Abhishek01.dbf' size 10M ;

Step 2: Now resize the datafile.

code: alter database datafile '/u01/app/oracle/oradata/PROD//Abhishek01.dbf' resize 50M;

SQL> alter database datafile '/u01/app/oracle/oradata/PROD//Abhishek01.dbf' resize 50M;

Database altered.

SQL>

Step 3: Next check the datafile size has been resized to 50mb.

code: select file_id, file_name, tablespace_name, bytes/1024/1024 "Size in MB", online_status from dba_data_files;

# 6. How to offline datafile

Ans: You offline a datafile by offlining the tablespace it is in.

code: alter tablespace Abhishek offline;

SQL> alter tablespace Abhishek offline;

Tablespace altered.

# 7. How to change processes parameter value

<img width="921" height="528" alt="image" src="https://github.com/user-attachments/assets/acef9e1a-2ba8-49e3-aaaa-1008b8876092" />
<img width="862" height="280" alt="image" src="https://github.com/user-attachments/assets/88bc9817-91fa-44e5-8806-7c94bed1c032" />

# 8. How to check archive location

<img width="861" height="385" alt="image" src="https://github.com/user-attachments/assets/a335fff5-3a94-40fe-9a9b-f46fbcafd96d" />

# 9. How to check datafile location

<img width="862" height="457" alt="image" src="https://github.com/user-attachments/assets/eee5b6cb-b329-4f1e-887e-42580d8f7fec" />
<img width="820" height="519" alt="image" src="https://github.com/user-attachments/assets/339a0c86-2303-4e87-97fd-f8cf67f2207b" />
<img width="659" height="247" alt="image" src="https://github.com/user-attachments/assets/32e0dc00-d4d5-431d-8061-2f934638323d" />

# 10. How to check controlfile location

<img width="879" height="247" alt="image" src="https://github.com/user-attachments/assets/c68f977e-b88e-499f-b3cc-b8e4df6a6e91" />

# 11. How to check password file location

<img width="955" height="438" alt="image" src="https://github.com/user-attachments/assets/e8873fbb-27fd-4036-add6-06a0365a5d55" />

# 12. How to check alert log file location

<img width="709" height="117" alt="image" src="https://github.com/user-attachments/assets/a23bd2f2-776e-4b95-89b3-fb80293ab74c" />

# 13. How to check redolog file location

<img width="924" height="484" alt="image" src="https://github.com/user-attachments/assets/b8493a3f-14a7-4de1-bc60-7b9cb7f35782" />

# 14. How to drop tablespace

<img width="712" height="155" alt="image" src="https://github.com/user-attachments/assets/6340dbf3-35dc-4401-9449-37a95ca86013" />

# 15. How to drop datafile

code: ALTER DATABASE DATAFILE '/u01/app/oracle/oradata/PROD/Abhishek01.dbf' OFFLINE DROP;

or

alter tablespace abhishek drop datafile '/u01/app/oracle/oradata/PROD/Abhishek01.dbf';

# 16. How to create pfile from spfile

<img width="846" height="201" alt="image" src="https://github.com/user-attachments/assets/33fb57b2-0b20-4976-911f-3c964ab43046" />

# 17. How to create spfile from pfile

<img width="906" height="417" alt="image" src="https://github.com/user-attachments/assets/1f6c8348-de79-486d-9d5b-23b35fd83fea" />
<img width="879" height="272" alt="image" src="https://github.com/user-attachments/assets/e4a52262-1c08-425a-818b-1a7acde2fbc5" />

# 18. How to check maxsize of the datafile

<img width="986" height="372" alt="image" src="https://github.com/user-attachments/assets/b2420f43-2ccf-4749-b599-38a5f920bd59" />

# 19. How to create bigfile Tablespace

<img width="1022" height="464" alt="image" src="https://github.com/user-attachments/assets/737438d2-5940-4592-a74e-9b3ad3174dd4" />

# 20. How to create temporary tablepsace

<img width="1060" height="299" alt="image" src="https://github.com/user-attachments/assets/d7a3387b-7e8d-48ef-9efc-80cbc8e2c9eb" />

# 21. How to create undo tablespace

<img width="1025" height="520" alt="image" src="https://github.com/user-attachments/assets/147bb276-6b15-4b4f-98b1-d47b2b23604a" />

# 22. How to start database nomount

<img width="668" height="237" alt="image" src="https://github.com/user-attachments/assets/9eb8265c-3471-4a05-9fa1-a04659851a50" />

# 23. How to start database mount

<img width="592" height="242" alt="image" src="https://github.com/user-attachments/assets/d5df0f54-2940-4af2-9e1f-84deba7af2b4" />

# 24. How to switch logfile

<img width="856" height="495" alt="image" src="https://github.com/user-attachments/assets/97347cc2-ff9d-4bdd-ac3b-8b2eb51d4782" />

# 25. Create tablespace myprod and datafile myprod01.dbf

<img width="1040" height="564" alt="image" src="https://github.com/user-attachments/assets/7ac48b84-8050-4c71-8734-2fd9f3723d99" />

# 26. Create user SHA?

<img width="695" height="177" alt="image" src="https://github.com/user-attachments/assets/0a7405e8-85ce-4628-b9a9-927b27a4a45c" />

# 27. Give quota 2GB to user SHA

<img width="622" height="149" alt="image" src="https://github.com/user-attachments/assets/951e6516-cabc-47ca-b5dc-607867d80ade" />

# 28. Increase the quota size 2GB to 5GB

<img width="660" height="157" alt="image" src="https://github.com/user-attachments/assets/307578f3-52f2-4a50-a202-b8ddc6659ba1" />

# 29. Give system permission to user SHA

<img width="555" height="147" alt="image" src="https://github.com/user-attachments/assets/2d2e4faa-4af1-40e2-ab97-14f8100642b6" />

# 30. Drop the user SHA

<img width="720" height="171" alt="image" src="https://github.com/user-attachments/assets/f9db8686-3877-485d-be3e-677163b12001" />

# 31. Create another user with your first name and Set myprod as default tablespace

code: create user Abhishek identified by oracle default tablespace myprod;

SQL> create user Abhishek identified by oracle default tablespace myprod;

User created.

SQL>

# 32. Give system privileges permission to user

code: grant create session, create table to Abhishek;

SQL> grant create session, create table to Abhishek;

Grant succeeded.

SQL>

# 33. Give select, Insert privileges of Employees table to your name user

code: grant select, insert on employees to Abhishek;

SQL> grant select, insert on employees to Abhishek;

Grant succeeded.

# 34. Change the password of your name user

<img width="526" height="132" alt="image" src="https://github.com/user-attachments/assets/19d0407f-c0e7-467b-b90d-203bb2ee4101" />

# 35. How to unlock user

<img width="475" height="155" alt="image" src="https://github.com/user-attachments/assets/cfcdb29f-61d7-421d-a78d-d98d8ccd35bf" />

# 36. How to check user login time

<img width="1032" height="596" alt="image" src="https://github.com/user-attachments/assets/bbf7e1a9-56ec-4865-8980-416db65fc45a" />
<img width="778" height="513" alt="image" src="https://github.com/user-attachments/assets/ca224078-aab6-49c4-876c-773318877ed9" />
<img width="850" height="258" alt="image" src="https://github.com/user-attachments/assets/53f6c7d5-5180-411a-8e9f-8b2244cdf1df" />

# 37. how to check user last login time

<img width="921" height="325" alt="image" src="https://github.com/user-attachments/assets/d3176710-db81-4e75-a510-10d80cce85ec" />

# 38. How to check users object privileges

<img width="945" height="432" alt="image" src="https://github.com/user-attachments/assets/90b3b2cb-b95a-4b70-89db-40537072ddb9" />

# 39. How to check users system privileges

<img width="852" height="220" alt="image" src="https://github.com/user-attachments/assets/587021ee-a28c-4f51-9fbb-c81b1582ef1b" />

# 40. How to check active and inactive session

<img width="669" height="333" alt="image" src="https://github.com/user-attachments/assets/8b6c5cef-0193-4564-af44-d0fadfe332f5" />

# 41. How to check how many users in database

<img width="668" height="211" alt="image" src="https://github.com/user-attachments/assets/1023f955-180d-4696-8933-9a13c6b4625b" />

# 42. Create a synonym for hr.employees table

<img width="688" height="179" alt="image" src="https://github.com/user-attachments/assets/be061177-6f55-46d5-abcd-110f6aa666b8" />

# 43. Write a script to grant all privileges of hr user to your name user

<img width="956" height="282" alt="image" src="https://github.com/user-attachments/assets/92aaf52e-f642-4bc2-ba8b-528ae051c648" />
<img width="1034" height="585" alt="image" src="https://github.com/user-attachments/assets/8b876490-b1d7-4b41-b756-abe9e4e7e8e4" />
<img width="1064" height="382" alt="image" src="https://github.com/user-attachments/assets/c125305b-4c28-4fb0-bc44-1302bb66387b" />
<img width="1146" height="561" alt="image" src="https://github.com/user-attachments/assets/65b93a71-6969-4b61-a63e-023076cad09a" />
<img width="1073" height="459" alt="image" src="https://github.com/user-attachments/assets/fedc4e15-c7e4-47c7-8a5d-cab2d72d1589" />
<img width="1013" height="311" alt="image" src="https://github.com/user-attachments/assets/ae1b7d4f-3f52-49c4-8a68-477a087526c5" />
<img width="899" height="610" alt="image" src="https://github.com/user-attachments/assets/7cf08222-ba58-42fd-9d20-278b107adaf3" />
<img width="894" height="260" alt="image" src="https://github.com/user-attachments/assets/4245d0c2-c05a-4ef9-8ad6-abe30ab2fbf2" />
<img width="976" height="624" alt="image" src="https://github.com/user-attachments/assets/c89d1f6a-438d-45a4-8341-ddda53a3890d" />
<img width="895" height="252" alt="image" src="https://github.com/user-attachments/assets/6955e0ff-c3a4-4e31-b0dc-e7a1db6fc201" />

<img width="1069" height="491" alt="image" src="https://github.com/user-attachments/assets/04d7fe7d-47ef-46a7-81bb-1b447a8e8d82" />

# Step 3: Now we execute the file called privs.sql

code: set feedback on

code: @/home/oracle/privs.sql

<img width="923" height="613" alt="image" src="https://github.com/user-attachments/assets/1fc270aa-2db6-4819-941d-2041844310f1" />
<img width="897" height="531" alt="image" src="https://github.com/user-attachments/assets/369a254a-8381-45e9-bb52-b97bc95d80a0" />

# 44. create a role rolename like Role_1

<img width="516" height="174" alt="image" src="https://github.com/user-attachments/assets/b296c18b-ac41-45c6-afe0-f321d8cf9b95" />

# 45. How to give system privileges to role_1

<img width="666" height="196" alt="image" src="https://github.com/user-attachments/assets/e46c4872-7940-4fb3-b862-fda499a00812" />

# 46. How to give object privileges to role_1

<img width="606" height="179" alt="image" src="https://github.com/user-attachments/assets/1afa7180-cc33-4620-a1f8-6d7ffdb1c17e" />

# 47. How to give role_1 privileges to new role

<img width="701" height="294" alt="image" src="https://github.com/user-attachments/assets/1f3e1814-a2e1-4ca1-be6a-d4d81949ac3b" />

# 48. How to drop role

<img width="732" height="190" alt="image" src="https://github.com/user-attachments/assets/70536d85-2186-403a-a74d-90857ff89e31" />
