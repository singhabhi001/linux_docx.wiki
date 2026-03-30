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



