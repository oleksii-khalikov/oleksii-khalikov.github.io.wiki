Щоб створити базу даних з ім'ям "IVA", необхідно внести відповідні зміни до файлу `initiva.ora` та SQL-команд для створення бази даних.

Ось покроковий процес:

1. **Створіть файл `initiva.ora`** з наступним вмістом:

```ora
db_name='IVA'
memory_target=1024M
processes=150
audit_file_dest='C:\OracleXE\21c\admin\IVA\adump'
audit_trail='db'
compatible='21.0.0'
control_files='C:\OracleXE\21c\oradata\IVA\control01.ctl'
db_block_size=8192
db_domain=''
db_recovery_file_dest='C:\OracleXE\21c\fast_recovery_area'
db_recovery_file_dest_size=2G
diagnostic_dest='C:\OracleXE\21c'
dispatchers='(PROTOCOL=TCP) (SERVICE=IVAXDB)'
open_cursors=300
remote_login_passwordfile='EXCLUSIVE'
undo_tablespace='UNDOTBS1'
log_archive_dest_1='LOCATION=C:\OracleXE\21c\archivelog'
log_archive_format='%t_%s_%r.dbf'
```

2. **Запустіть SQL*Plus та підключіться як sysdba**:

```sh
sqlplus / as sysdba
```

3. **Запустіть інстанцію Oracle у режимі NOMOUNT**:

```sql
STARTUP NOMOUNT PFILE='C:\OracleXE\21c\admin\IVA\pfile\initiva.ora';
```

4. **Виконайте команду для створення бази даних "IVA"**:

```sql
CREATE DATABASE IVA
   USER SYS IDENTIFIED BY your_password
   USER SYSTEM IDENTIFIED BY your_password
   LOGFILE GROUP 1 ('C:\OracleXE\21c\oradata\IVA\redo01.log') SIZE 50M,
           GROUP 2 ('C:\OracleXE\21c\oradata\IVA\redo02.log') SIZE 50M,
           GROUP 3 ('C:\OracleXE\21c\oradata\IVA\redo03.log') SIZE 50M
   MAXLOGFILES 5
   MAXLOGMEMBERS 5
   MAXLOGHISTORY 1
   MAXDATAFILES 100
   CHARACTER SET AL32UTF8
   NATIONAL CHARACTER SET AL16UTF16
   EXTENT MANAGEMENT LOCAL
   DATAFILE 'C:\OracleXE\21c\oradata\IVA\system01.dbf' SIZE 700M REUSE
   SYSAUX DATAFILE 'C:\OracleXE\21c\oradata\IVA\sysaux01.dbf' SIZE 550M REUSE
   DEFAULT TABLESPACE users
      DATAFILE 'C:\OracleXE\21c\oradata\IVA\users01.dbf' SIZE 100M REUSE
   DEFAULT TEMPORARY TABLESPACE temp
      TEMPFILE 'C:\OracleXE\21c\oradata\IVA\temp01.dbf' SIZE 20M REUSE
   UNDO TABLESPACE undotbs1
      DATAFILE 'C:\OracleXE\21c\oradata\IVA\undotbs01.dbf' SIZE 200M REUSE;
```

5. **Після створення бази даних виконайте скрипти для налаштування словника даних та інших об'єктів**:

```sql
@%ORACLE_HOME%\rdbms\admin\catalog.sql
@%ORACLE_HOME%\rdbms\admin\catproc.sql
```

6. **Перезапустіть базу даних у режимі MOUNT, а потім відкрийте її**:

```sql
SHUTDOWN IMMEDIATE;
STARTUP MOUNT;
ALTER DATABASE OPEN;
```

Ці кроки допоможуть вам створити нову базу даних з іменем "IVA" у зазначеному вами каталозі `ORACLE_HOME`. Переконайтеся, що вказані шляхи коректні і що у вас є необхідні права доступу до цих каталогів.

## variant 2

Помилка ORA-65008 вказує на те, що створення бази даних потребує вказання SEED бази даних для Oracle Multitenant архітектури. У Oracle Database 21c Express Edition використовується архітектура контейнерних баз даних (CDB), яка потребує вказання контейнера бази даних (CDB) і як мінімум одного підлеглого контейнера (PDB).

Ось оновлений сценарій для створення бази даних із використанням контейнера CDB:

1. **Створіть файл `initiva.ora`** з наступним вмістом:

```ora
db_name='IVA'
memory_target=1024M
processes=150
audit_file_dest='C:\OracleXE\21c\admin\IVA\adump'
audit_trail='db'
compatible='21.0.0'
control_files='C:\OracleXE\21c\oradata\IVA\control01.ctl'
db_block_size=8192
db_domain=''
db_recovery_file_dest='C:\OracleXE\21c\fast_recovery_area'
db_recovery_file_dest_size=2G
diagnostic_dest='C:\OracleXE\21c'
dispatchers='(PROTOCOL=TCP) (SERVICE=IVAXDB)'
open_cursors=300
remote_login_passwordfile='EXCLUSIVE'
undo_tablespace='UNDOTBS1'
log_archive_dest_1='LOCATION=C:\OracleXE\21c\archivelog'
log_archive_format='%t_%s_%r.dbf'
enable_pluggable_database=true
```

2. **Запустіть SQL*Plus та підключіться як sysdba**:

```sh
sqlplus / as sysdba
```

3. **Запустіть інстанцію Oracle у режимі NOMOUNT**:

```sql
STARTUP NOMOUNT PFILE='C:\OracleXE\21c\admin\IVA\pfile\initiva.ora';
```

4. **Виконайте команду для створення CDB бази даних "IVA" з підлеглим контейнером PDB**:

```sql
CREATE DATABASE IVA
   USER SYS IDENTIFIED BY your_password
   USER SYSTEM IDENTIFIED BY your_password
   LOGFILE GROUP 1 ('C:\OracleXE\21c\oradata\IVA\redo01.log') SIZE 50M,
           GROUP 2 ('C:\OracleXE\21c\oradata\IVA\redo02.log') SIZE 50M,
           GROUP 3 ('C:\OracleXE\21c\oradata\IVA\redo03.log') SIZE 50M
   MAXLOGFILES 5
   MAXLOGMEMBERS 5
   MAXLOGHISTORY 1
   MAXDATAFILES 100
   CHARACTER SET AL32UTF8
   NATIONAL CHARACTER SET AL16UTF16
   EXTENT MANAGEMENT LOCAL
   DATAFILE 'C:\OracleXE\21c\oradata\IVA\system01.dbf' SIZE 700M REUSE
   SYSAUX DATAFILE 'C:\OracleXE\21c\oradata\IVA\sysaux01.dbf' SIZE 550M REUSE
   DEFAULT TABLESPACE users
      DATAFILE 'C:\OracleXE\21c\oradata\IVA\users01.dbf' SIZE 100M REUSE
   DEFAULT TEMPORARY TABLESPACE temp
      TEMPFILE 'C:\OracleXE\21c\oradata\IVA\temp01.dbf' SIZE 20M REUSE
   UNDO TABLESPACE undotbs1
      DATAFILE 'C:\OracleXE\21c\oradata\IVA\undotbs01.dbf' SIZE 200M REUSE
   ENABLE PLUGGABLE DATABASE
   SEED
      FILE_NAME_CONVERT = ('C:\OracleXE\21c\oradata\IVA\pdbseed', 'C:\OracleXE\21c\oradata\IVA\pdb1')
   USER DATAFILE 'C:\OracleXE\21c\oradata\IVA\pdb1\users01.dbf' SIZE 100M REUSE;
```

5. **Після створення бази даних виконайте скрипти для налаштування словника даних та інших об'єктів**:

```sql
@%ORACLE_HOME%\rdbms\admin\catalog.sql
@%ORACLE_HOME%\rdbms\admin\catproc.sql
```

6. **Перезапустіть базу даних у режимі MOUNT, а потім відкрийте її**:

```sql
SHUTDOWN IMMEDIATE;
STARTUP MOUNT;
ALTER DATABASE OPEN;
ALTER PLUGGABLE DATABASE ALL OPEN;
```

Ці кроки дозволять вам створити нову контейнерну базу даних (CDB) з іменем "IVA" та підлеглим контейнером (PDB). Якщо у вас виникнуть додаткові питання або проблеми, будь ласка, дайте знати.

## control_file

Значення `(ora_control)` у параметрі `control_files` може вказувати на те, що це символічне посилання або скорочене позначення, яке використовується у файлі конфігурації Oracle. Однак, Oracle зазвичай вимагає явного шляху до файлу контрольних файлів, а не символічних посилань. Тому таке значення може спричинити помилку ORA-00205, якщо Oracle не може знайти або відкрити файл за цим іменем.

Для правильного налаштування параметра `control_files` вам потрібно вказати явний шлях до файлів керування. 

Припустимо, що ви хочете використовувати файл керування з ім'ям `control01.ctl`, розташований у директорії `C:\OracleXE\21c\oradata\IVA`. У цьому випадку ваш параметр `control_files` повинен виглядати так:

```ora
control_files='C:\OracleXE\21c\oradata\IVA\control01.ctl'
```

Якщо ви хочете використовувати кілька файлів керування для підвищення надійності, ви можете вказати їх через кому:

```ora
control_files='C:\OracleXE\21c\oradata\IVA\control01.ctl', 'C:\OracleXE\21c\oradata\IVA\control02.ctl'
```

Ось як це можна перевірити та виправити:

1. **Переконайтеся, що у вашому файлі `initiva.ora` вказаний правильний шлях до файлу контрольних файлів**:

```ora
db_name='IVA'
memory_target=1024M
processes=150
audit_file_dest='C:\OracleXE\21c\admin\IVA\adump'
audit_trail='db'
compatible='21.0.0'
control_files='C:\OracleXE\21c\oradata\IVA\control01.ctl'
db_block_size=8192
db_domain=''
db_recovery_file_dest='C:\OracleXE\21c\fast_recovery_area'
db_recovery_file_dest_size=2G
diagnostic_dest='C:\OracleXE\21c'
dispatchers='(PROTOCOL=TCP) (SERVICE=IVAXDB)'
open_cursors=300
remote_login_passwordfile='EXCLUSIVE'
undo_tablespace='UNDOTBS1'
log_archive_dest_1='LOCATION=C:\OracleXE\21c\archivelog'
log_archive_format='%t_%s_%r.dbf'
enable_pluggable_database=true
```

2. **Переконайтеся, що файл `control01.ctl` дійсно існує за вказаним шляхом**. Якщо файл не існує, вам потрібно створити новий файл керування.

3. **Запустіть інстанцію Oracle у режимі NOMOUNT**:

```sql
STARTUP NOMOUNT PFILE='C:\OracleXE\21c\admin\IVA\pfile\initiva.ora';
```

4. **Створіть новий файл керування, якщо необхідно**:

```sql
CREATE CONTROLFILE REUSE DATABASE "IVA" RESETLOGS ARCHIVELOG
    MAXLOGFILES 5
    MAXLOGMEMBERS 5
    MAXDATAFILES 100
    MAXINSTANCES 1
    MAXLOGHISTORY 1
LOGFILE
  GROUP 1 'C:\OracleXE\21c\oradata\IVA\redo01.log' SIZE 50M,
  GROUP 2 'C:\OracleXE\21c\oradata\IVA\redo02.log' SIZE 50M,
  GROUP 3 'C:\OracleXE\21c\oradata\IVA\redo03.log' SIZE 50M
DATAFILE
  'C:\OracleXE\21c\oradata\IVA\system01.dbf',
  'C:\OracleXE\21c\oradata\IVA\sysaux01.dbf',
  'C:\OracleXE\21c\oradata\IVA\undotbs01.dbf',
  'C:\OracleXE\21c\oradata\IVA\users01.dbf';
```

Якщо у вас ще залишилися питання або виникли інші проблеми, будь ласка, повідомте.