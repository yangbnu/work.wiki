* run HSQL for unit-test

D:\src\DB\hsqldb\hsqldb-2.4.1\hsqldb\bin


 * check the define of view

 select DBMS_METADATA.get_ddl('VIEW','视图名字') txt from dual;

***


* grant execute on 存储过程名字 to XXX_user;

* grant select on XXX.表名 to XXX_user;

*  CREATE OR REPLACE  SYNONYM XXX_user.表名 FOR XXX.表名;


* Where do I check the timezone of oracle pl/sql developer

select systimestamp from dual;

***

* oracle pl/sql developer date format

Go to Tools> Preferences > Database > NLS and set the Date Format as:

YYYY-MM-DD HH24:MI:SS

DD-MON-RR HH.MI.SSXFF AM

YYYY-MM-DD HH24.MI.SSXFF TZR

Language:English

***
* check  sequence exists  in  DB

SELECT *
FROM user_sequences 
WHERE sequence_name = 'the value of sequenceName';


***

grant select on sequence-Name to username;

***

* Data Modeler

File -> Data Modeler -> Import -> Data Dictionary to open the Data Dictionary Import wizard.

***

* check table def

 SELECT DBMS_METADATA.GET_DDL('TABLE','RESOURCE_SCHEDULE') FROM DUAL;
