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
