********************************Welcome to the CREATING-A-NEW-MACHINE-FROM-SCRATCH-AND-MANUALLY-CREATING-A-DATABASE wiki!**********************************


                                                            VIRTUAL MACHINE INSTALLATION

<img width="1440" height="863" alt="Capture" src="https://github.com/user-attachments/assets/d7cf6156-799b-45e9-8093-72e4fc5dbedb" />

<img width="823" height="529" alt="Capture2" src="https://github.com/user-attachments/assets/8c838408-61dc-4f39-a0f0-b63e993954d9" />

<img width="828" height="543" alt="Capture3" src="https://github.com/user-attachments/assets/3a5afea2-3570-4d2b-8550-a05059cc9d3e" />

<img width="791" height="520" alt="Capture4" src="https://github.com/user-attachments/assets/6cdb663c-c474-49d8-8ec8-31849191ac42" />

<img width="786" height="515" alt="Capture5" src="https://github.com/user-attachments/assets/d19a19a2-cabe-46f0-860d-104af4acab13" />

<img width="1440" height="853" alt="Capture6" src="https://github.com/user-attachments/assets/9832e79d-86c0-485a-b47a-fafdf5bb7152" />


                                                ORACLE LINUX SOFTWARE (OS SOFTWARE) INSTALLATION (MACHINE LEVEL)


<img width="1440" height="853" alt="Capture6" src="https://github.com/user-attachments/assets/a0812156-172b-4247-bb81-e6feb85761bb" />

<img width="916" height="700" alt="Capture7" src="https://github.com/user-attachments/assets/00e80738-1918-4a7e-a645-541bbaadd8ec" />

<img width="926" height="712" alt="Capture8" src="https://github.com/user-attachments/assets/ced8a7aa-823a-44bc-b060-c78b23ba1765" />

<img width="939" height="669" alt="Capture9" src="https://github.com/user-attachments/assets/71da8b4c-17ae-40e7-9c72-ed07e107d8bd" />

<img width="895" height="631" alt="Capture10" src="https://github.com/user-attachments/assets/f8d64bc5-eeb3-4ac3-a5a0-cef84312f3e8" />

<img width="912" height="627" alt="Capture11" src="https://github.com/user-attachments/assets/e19b9931-4578-48fa-b0ce-2df2261ed2b3" />

<img width="1440" height="900" alt="Screenshot (1)" src="https://github.com/user-attachments/assets/84e4ee97-b975-4400-8cac-7bfea09209b6" />

<img width="883" height="582" alt="Capture12" src="https://github.com/user-attachments/assets/28008679-11ef-4506-a0ca-63d1d3d68b68" />

<img width="1440" height="803" alt="Capture13" src="https://github.com/user-attachments/assets/c9e85275-0c70-4d79-a26a-d0cad1b9f05f" />

<img width="1092" height="716" alt="Capture14" src="https://github.com/user-attachments/assets/cfb25a71-276e-44b9-948f-44e848101dd4" />

<img width="1440" height="852" alt="Capture15" src="https://github.com/user-attachments/assets/38861329-f04e-4255-b2ea-1a14173409ed" />

<img width="1406" height="751" alt="Capture16" src="https://github.com/user-attachments/assets/17558772-f5dc-4de9-9880-e72eeda22d63" />

<img width="1440" height="486" alt="Capture17" src="https://github.com/user-attachments/assets/aa904c58-8a8f-4ac9-b691-feedd5e21169" />

<img width="1430" height="443" alt="Capture18" src="https://github.com/user-attachments/assets/f12a6471-d98c-4dab-be01-170af789e997" />

<img width="1344" height="705" alt="Capture19" src="https://github.com/user-attachments/assets/fe384707-5da8-4157-86e5-9dfaf4a8f994" />

<img width="1440" height="298" alt="Capture20" src="https://github.com/user-attachments/assets/a67c232c-2c36-4100-9a43-b9cfe38200e1" />

******************************************************ORACLE LINUX SERVER LEVEL APLICATION SOFTWARE******************************************************

<img width="1376" height="521" alt="Capture1" src="https://github.com/user-attachments/assets/b3edd0a1-d892-4aea-a80a-f6458c65ac99" />

<img width="1377" height="536" alt="Capture2" src="https://github.com/user-attachments/assets/6088d09b-2ada-4491-8b74-d40049e8e03e" />

<img width="1487" height="462" alt="Capture3" src="https://github.com/user-attachments/assets/7c0c0fdc-00a6-4e1d-9f79-169c6593e939" />

<img width="1403" height="562" alt="Capture5" src="https://github.com/user-attachments/assets/c7562fba-5c3c-4458-ad42-98c66342d14f" />

<img width="1435" height="598" alt="Capture7" src="https://github.com/user-attachments/assets/f617e17f-ae8c-4b26-aab7-9a0737a47ec5" />

<img width="589" height="69" alt="Capture8" src="https://github.com/user-attachments/assets/77f19ec6-aa51-4198-a311-b1bc1472d552" />

<img width="959" height="639" alt="Capture9" src="https://github.com/user-attachments/assets/5126cb5d-aad1-4d0c-af45-a376edf53dad" />

<img width="927" height="617" alt="Capture10" src="https://github.com/user-attachments/assets/3f1fa59f-bcde-4a3d-822e-450ab49ae433" />

<img width="1412" height="709" alt="Capture11" src="https://github.com/user-attachments/assets/5a6b3b33-678e-4a1a-b20f-36d805dabea0" />

<img width="1421" height="447" alt="Capture13" src="https://github.com/user-attachments/assets/432bbbfa-42cd-4755-becd-1dac0a7aaecf" />

************************************************************MANUAL ORACLE DATABASE CREATION**************************************************************

                                                    FIRST WE HAVE TO CREATE PFILE FROM ANOTHER MOCHINE

[oracle@localhost ~]$ cat /etc/oratab

# The first and second fields are the system identifier and home
# directory of the database respectively.  The third field indicates
# to the dbstart utility that the database should , "Y", or should not,
# "N", be brought up at system boot time.
#
# Multiple entries with the same $ORACLE_SID are not allowed.
#
#
orcl:/u01/app/oracle/product/19.0.0/dbhome_1:N

[oracle@localhost ~]$ cd /u01/app/oracle/product/19.0.0/dbhome_1
[oracle@localhost dbhome_1]$ ll
total 128
drwxrwxr-x.  2 oracle oinstall   102 Mar 31 12:21 addnode
drwxrwxr-x.  6 oracle oinstall  4096 Apr 17  2019 apex
drwxrwxr-x.  9 oracle oinstall    93 Apr 17  2019 assistants
drwxr-xr-x.  2 oracle oinstall  8192 Mar 31 12:22 bin
drwxr-xr-x.  4 oracle oinstall    30 Mar 31 12:21 cfgtoollogs
drwxrwxr-x.  4 oracle oinstall    87 Mar 31 12:21 clone
drwxrwxr-x.  6 oracle oinstall    55 Apr 17  2019 crs
drwxrwxr-x.  3 oracle oinstall    18 Apr 17  2019 css
drwxrwxr-x. 11 oracle oinstall  4096 Apr 17  2019 ctx
drwxrwxr-x.  7 oracle oinstall    71 Apr 17  2019 cv
drwxrwxr-x.  3 oracle oinstall    20 Apr 17  2019 data
drwxrwxr-x.  2 oracle oinstall  4096 Apr 16 23:14 dbs

[oracle@localhost dbhome_1]$ cd dbs
[oracle@localhost dbs]$ ll
total 10372
-rw-rw----. 1 oracle oinstall     1544 Apr 16 23:14 hc_orcl.dat
-rwxrwxr-x. 1 oracle oinstall     3079 May 14  2015 init.ora
-rw-r-----. 1 oracle oinstall       24 Mar 31 12:27 lkORCL
-rw-r-----. 1 oracle oinstall     2048 Mar 31 12:31 orapworcl
-rw-r-----. 1 oracle oinstall 10600448 Apr 20 12:48 snapcf_orcl.f
-rw-r-----. 1 oracle oinstall     3584 Apr 20 12:51 spfileorcl.ora

                                                                (NEW TERMINAL TO CREATE PFILE FROM SPFILE)
SQL> show parameter spfile;

NAME				     TYPE	 VALUE
------------------------------------ ----------- ------------------------------
spfile				     string	 /u01/app/oracle/product/19.0.0
						 /dbhome_1/dbs/spfileorcl.ora
SQL> create pfile='/u01/app/oracle/product/19.0.0/dbhome_1/dbs/initorcl.ora' from spfile;

File created.

                                                  (USE THE OLD TERMINAL TO CHECK WHETHER PFILE HAS BEEN CREATED OR NOT)

[oracle@localhost dbs]$ ll
total 10376
-rw-rw----. 1 oracle oinstall     1544 Apr 16 23:14 hc_orcl.dat
-rwxrwxr-x. 1 oracle oinstall     3079 May 14  2015 init.ora
-rw-r--r--. 1 oracle oinstall     1117 Apr 21 00:04 initorcl.ora
-rw-r-----. 1 oracle oinstall       24 Mar 31 12:27 lkORCL
-rw-r-----. 1 oracle oinstall     2048 Mar 31 12:31 orapworcl
-rw-r-----. 1 oracle oinstall 10600448 Apr 20 12:48 snapcf_orcl.f
-rw-r-----. 1 oracle oinstall     3584 Apr 20 12:51 spfileorcl.ora

                                                          COPY THE PFILE WITH NEW DATABASE NAME
[oracle@localhost dbs]$ cp initorcl.ora initprod.ora
[oracle@localhost dbs]$ ll
total 10380
-rw-rw----. 1 oracle oinstall     1544 Apr 16 23:14 hc_orcl.dat
-rwxrwxr-x. 1 oracle oinstall     3079 May 14  2015 init.ora
-rw-r--r--. 1 oracle oinstall     1117 Apr 21 00:04 initorcl.ora
-rw-r--r--. 1 oracle oinstall     1117 Apr 21 00:06 initprod.ora
-rw-r-----. 1 oracle oinstall       24 Mar 31 12:27 lkORCL
-rw-r-----. 1 oracle oinstall     2048 Mar 31 12:31 orapworcl
-rw-r-----. 1 oracle oinstall 10600448 Apr 20 12:48 snapcf_orcl.f
-rw-r-----. 1 oracle oinstall     3584 Apr 20 12:51 spfileorcl.ora

[oracle@localhost dbs]$ cat initprod.ora

                                           OPEN NEW FILE IN VI AND REPLACE OLD DATABASE NAME WITH NEW DATABASE NAME

[oracle@localhost dbs]$ vi initprod.ora

ESC - :%s/ORCL/PROD
      :%s/orcl/prod
on one place we have to change manually by pressing i
ESC :wq!

[oracle@localhost dbs]$ cat initprod.ora

                                               MOVE THIS FILE INTO THE SHARED FOLDER (/MEDIA/SF_SHARED_FOLDER/)

[oracle@localhost dbs]$ mv initprod.ora /media/sf_Shared_Folder/
mv: cannot stat ‘/media/sf_Shared_Folder/initprod.ora’: Permission denied
[oracle@localhost dbs]$ su root
Password: 
[root@localhost dbs]# mv initprod.ora /media/sf_Shared_Folder/

                           COPY THE PFILE WITH NEW DATABASE NAME , MOVE THIS FILE INTO THE SHARED FOLDER (/MEDIA/SF_SHARED_FOLDER/)

[root@localhost dbs]# cp orapworcl orapwprod
[root@localhost dbs]# ll
total 10380
-rw-rw----. 1 oracle oinstall     1544 Apr 16 23:14 hc_orcl.dat
-rwxrwxr-x. 1 oracle oinstall     3079 May 14  2015 init.ora
-rw-r--r--. 1 oracle oinstall     1117 Apr 21 00:04 initorcl.ora
-rw-r-----. 1 oracle oinstall       24 Mar 31 12:27 lkORCL
-rw-r-----. 1 oracle oinstall     2048 Mar 31 12:31 orapworcl
-rw-r-----. 1 root   root         2048 Apr 21 00:20 orapwprod
-rw-r-----. 1 oracle oinstall 10600448 Apr 20 12:48 snapcf_orcl.f
-rw-r-----. 1 oracle oinstall     3584 Apr 20 12:51 spfileorcl.ora
[root@localhost dbs]# mv orapwprod /media/sf_Shared_Folder/

                             OPEN NEW MACHINE AND COPY OR MOVE INITPROD.ORA OR PASSWORD FILE FROM SHARED FOLDER TO DBS LOCATION

[oracle@localhost ~]$ cat /etc/oratab 
#



# This file is used by ORACLE utilities.  It is created by root.sh
# and updated by either Database Configuration Assistant while creating
# a database or ASM Configuration Assistant while creating ASM instance.

# A colon, ':', is used as the field terminator.  A new line terminates
# the entry.  Lines beginning with a pound sign, '#', are comments.
#
# Entries are of the form:
#   $ORACLE_SID:$ORACLE_HOME:<N|Y>:
#
# The first and second fields are the system identifier and home
# directory of the database respectively.  The third field indicates
# to the dbstart utility that the database should , "Y", or should not,
# "N", be brought up at system boot time.
#
# Multiple entries with the same $ORACLE_SID are not allowed.
#
#
[oracle@localhost ~]$ su root
Password: 
[root@localhost oracle]# cd /media/sf_Shared_Folder/
[root@localhost sf_Shared_Folder]# ll
total 2988004
-rwxrwx---. 1 root vboxsf       1117 Apr 21 00:16 initprod.ora
-rwxrwx---. 1 root vboxsf 3059705302 Mar 28 01:01 LINUX.X64_193000_db_home.zip
-rwxrwx---. 1 root vboxsf       2048 Apr 21 00:20 orapwprod
[root@localhost sf_Shared_Folder]# cp initprod.ora /u01/app/oracle/product/19.0.0/dbhome_1/dbs/
[root@localhost sf_Shared_Folder]# cp orapwprod /u01/app/oracle/product/19.0.0/dbhome_1/dbs/
[root@localhost sf_Shared_Folder]# cd /u01/app/oracle/product/19.0.0/dbhome_1/dbs/
[root@localhost dbs]# ll
total 12
-rwxrwxr-x. 1 oracle oinstall 3079 May 14  2015 init.ora
-rwxr-x---. 1 root   root     1117 Apr 21 20:34 initprod.ora
-rwxr-x---. 1 root   root     2048 Apr 21 20:34 orapwprod

                                                   NOW CHANGE OWNER AND MODE OF DBS LOCATION

[root@localhost dbs]# chown -R oracle:oinstall /u01/app/oracle/product/19.0.0/dbhome_1/dbs
[root@localhost dbs]# chmod -R 775 /u01/app/oracle/product/19.0.0/dbhome_1/dbs
[root@localhost dbs]# 
[root@localhost dbs]# ll
total 12
-rwxrwxr-x. 1 oracle oinstall 3079 May 14  2015 init.ora
-rwxrwxr-x. 1 oracle oinstall 1117 Apr 21 20:34 initprod.ora
-rwxrwxr-x. 1 oracle oinstall 2048 Apr 21 20:34 orapwprod

                                  NOW SWITCH TO THE ORACLE USER AND EDIT /ETC/ORATAB USING VI TO ADD ENVIRONMENT DETAILS

[root@localhost dbs]# su oracle
[oracle@localhost dbs]$ vi /etc/oratab 

ESC + I -  NOW TYPE DETAILS - prod:/u01/app/oracle/product/19.0.0/dbhome_1:N
:WQ! FOR SAVE AND EXIT

[oracle@localhost dbs]$ cat /etc/oratab 

# This file is used by ORACLE utilities.  It is created by root.sh
# and updated by either Database Configuration Assistant while creating
# a database or ASM Configuration Assistant while creating ASM instance.

# A colon, ':', is used as the field terminator.  A new line terminates
# the entry.  Lines beginning with a pound sign, '#', are comments.
#
# Entries are of the form:
#   $ORACLE_SID:$ORACLE_HOME:<N|Y>:
#
# The first and second fields are the system identifier and home
# directory of the database respectively.  The third field indicates
# to the dbstart utility that the database should , "Y", or should not,
# "N", be brought up at system boot time.
#
# Multiple entries with the same $ORACLE_SID are not allowed.
#
#
prod:/u01/app/oracle/product/19.0.0/dbhome_1:N
(MAKE SURE YOU REMOVE # BEFORE ENTRING VALUES)

                                                CREATE THREE DIRECTORIES FOR CONTROL FILES (1 AND 2) AND ADUMP (CHANGE OWN AND MODE)

[oracle@localhost dbs]$ cat initprod.ora
prod.__data_transfer_cache_size=0
prod.__db_cache_size=671088640
prod.__inmemory_ext_roarea=0
prod.__inmemory_ext_rwarea=0
prod.__java_pool_size=33554432
prod.__large_pool_size=16777216
prod.__oracle_base='/u01/app/oracle'#ORACLE_BASE set from environment
prod.__pga_aggregate_target=754974720
prod.__sga_target=1107296256
prod.__shared_io_pool_size=50331648
prod.__shared_pool_size=318767104
prod.__streams_pool_size=0
prod.__unified_pga_pool_size=0
*.audit_file_dest='/u01/app/oracle/admin/prod/adump'
*.audit_trail='db'
*.compatible='19.0.0'
*.control_files='/u01/app/oracle/oradata/PROD/control01.ctl','/u01/app/oracle/fast_recovery_area/PROD/control02.ctl'
*.db_block_size=8192
*.db_name='prod'
*.db_recovery_file_dest='/u01/app/oracle/fast_recovery_area'
*.db_recovery_file_dest_size=8256m
*.diagnostic_dest='/u01/app/oracle'
*.dispatchers='(PROTOCOL=TCP) (SERVICE=prodXDB)'
*.log_archive_format='%t_%s_%r.dbf'
*.memory_target=1771m
*.nls_language='AMERICAN'
*.nls_territory='AMERICA'
*.open_cursors=300
*.processes=300
*.remote_login_passwordfile='EXCLUSIVE'
*.undo_retention=1800
*.undo_tablespace='UNDOTBS1'
[oracle@localhost dbs]$ mkdir -p /u01/app/oracle/admin/prod/adump
[oracle@localhost dbs]$ mkdir -p /u01/app/oracle/oradata/PROD
[oracle@localhost dbs]$ mkdir -p /u01/app/oracle/fast_recovery_area/PROD
[oracle@localhost dbs]$ cd /u01/app/oracle/
[oracle@localhost oracle]$ ll
total 4
drwxr-xr-x.  3 oracle oinstall   18 Apr 21 21:11 admin
drwxr-xr-x.  2 oracle oinstall    6 Apr 20 19:39 checkpoints
drwxrwxr-x. 23 oracle oinstall 4096 Apr 20 19:39 diag
drwxr-xr-x.  3 oracle oinstall   18 Apr 21 21:13 fast_recovery_area
drwxr-xr-x.  3 oracle oinstall   18 Apr 21 21:11 oradata
drwxrwxr-x.  3 oracle oinstall   20 Apr 20 01:49 product
[oracle@localhost oracle]$ chmod -R 775 /u01

                                                           CREATE ORACLE DATABASE CREATION SCRIPT (CHANGE OWNER/MODE)

[oracle@localhost oracle]$ cd /u01/app/oracle/product/19.0.0/dbhome_1/dbs/
[oracle@localhost dbs]$ ll
total 16
-rw-rw----. 1 oracle oinstall 1544 Apr 21 21:41 hc_prod.dat
-rwxrwxr-x. 1 oracle oinstall 3079 May 14  2015 init.ora
-rwxrwxr-x. 1 oracle oinstall 1117 Apr 21 20:34 initprod.ora
-rwxrwxr-x. 1 oracle oinstall 2048 Apr 21 20:34 orapwprod
[oracle@localhost dbs]$ vi createdbprod.sql

COPY PASTE THE SCRIPT AND CHANGE OLD NAME TO NEW NAME 
:%s/ORCL/PROD
:%s/orcl/prod
:WQ!

[oracle@localhost dbs]$ cat createdbprod.sql
CREATE DATABASE prod
   USER SYS IDENTIFIED BY sys_password
   USER SYSTEM IDENTIFIED BY system_password
   LOGFILE GROUP 1 ('/u01/app/oracle/oradata/PROD/redo01.log') SIZE 100M,
           GROUP 2 ('/u01/app/oracle/oradata/PROD/redo02.log') SIZE 100M,
           GROUP 3 ('/u01/app/oracle/oradata/PROD/redo03.log') SIZE 100M
   MAXLOGFILES 5
   MAXLOGMEMBERS 5
   MAXLOGHISTORY 1
   MAXDATAFILES 100
   CHARACTER SET US7ASCII
   NATIONAL CHARACTER SET AL16UTF16
   EXTENT MANAGEMENT LOCAL
   DATAFILE '/u01/app/oracle/oradata/PROD/system01.dbf' SIZE 325M REUSE
   SYSAUX DATAFILE '/u01/app/oracle/oradata/PROD/sysaux01.dbf' SIZE 325M REUSE
   DEFAULT TABLESPACE users
      DATAFILE '/u01/app/oracle/oradata/PROD/users01.dbf'
      SIZE 500M REUSE AUTOEXTEND ON MAXSIZE UNLIMITED
   DEFAULT TEMPORARY TABLESPACE tempts1
      TEMPFILE '/u01/app/oracle/oradata/PROD/temp01.dbf'
      SIZE 20M REUSE
   UNDO TABLESPACE UNDOTBS1
      DATAFILE '/u01/app/oracle/oradata/PROD/undotbs01.dbf'
      SIZE 200M REUSE AUTOEXTEND ON MAXSIZE UNLIMITED;

  [oracle@localhost dbs]$ ll
total 20
-rw-r--r--. 1 oracle oinstall 1042 Apr 21 22:00 createdbprod.sql
-rw-rw----. 1 oracle oinstall 1544 Apr 21 21:41 hc_prod.dat
-rwxrwxr-x. 1 oracle oinstall 3079 May 14  2015 init.ora
-rwxrwxr-x. 1 oracle oinstall 1117 Apr 21 20:34 initprod.ora
-rwxrwxr-x. 1 oracle oinstall 2048 Apr 21 20:34 orapwprod

[oracle@localhost dbs]$ chmod -R 775 /u01/app/oracle/product/19.0.0/dbhome_1/dbs
[oracle@localhost dbs]$ ll
total 20
-rwxrwxr-x. 1 oracle oinstall 1042 Apr 21 22:00 createdbprod.sql
-rwxrwxr-x. 1 oracle oinstall 1544 Apr 21 21:41 hc_prod.dat
-rwxrwxr-x. 1 oracle oinstall 3079 May 14  2015 init.ora
-rwxrwxr-x. 1 oracle oinstall 1117 Apr 21 20:34 initprod.ora
-rwxrwxr-x. 1 oracle oinstall 2048 Apr 21 20:34 orapwprod
                                                      
                                                              START THE DATABASE IN NOMOUNT STATE

SQL> startup nomount
ORACLE instance started.

Total System Global Area 1862268160 bytes
Fixed Size		    8897792 bytes
Variable Size		 1124073472 bytes
Database Buffers	  721420288 bytes
Redo Buffers		    7876608 bytes
SQL> 

                                                     RUN THE DATABASE CREATION SCRIPT (createdbprod.sql)


SQL> @/u01/app/oracle/product/19.0.0/dbhome_1/dbs/createdbprod.sql

Database created.

                    RUN THE CATALOG AND CATPROC SCRIPTS (CATALOG = DATA DICTIONARY SETUP/views, CATPROC = STORED PROCEDURES AND SYSTEM PERMISSIONS)


SQL> @?/rdbms/admin/catalog.sql	

SQL> @?/rdbms/admin/catproc.sql

SQL> select name,open_mode from v$database;

NAME      OPEN_MODE
--------- --------------------
PROD      READ WRITE

1 row selected.

