# Employee Database Schema:
## Where the schema comes from:
The schema evolution of employee database is from paper [Managing and Querying Transaction-time Databases under
Schema Evolution](http://www.vldb.org/pvldb/1/1453952.pdf)

[Queries from prima paper](http://yellowstone.cs.ucla.edu/schema-evolution/documents/prima/empdb-queries.txt)


## Where the data set comes from:
The data set in MySql format is from https://github.com/datacharmer/test_db
## The syntax of table name:
- v[x]_[table name]: the table in version x
- v_[table name]: the table in variational database

## Schema:
- Plain database schema
  - schema version 1
    - v1_engineerpersonnel (empno, name, hiredate, title, deptname)
    - v1_otherpersonnel (empno, name, hiredate, title, deptname) 
    - job (title, salary)
  - schema version 2
    - v2_empacct (empno, name, hiredate, title, deptname)
    - job (title, salary) 
  - schema version 3
    - v3_empacct (empno, name, hiredate, title, deptno)
    - job (title, salary) 
    - dept (deptname, deptno, managerno)
  - schema version 4
    - v4_empacct (empno, hiredate, title, deptno)
    - job (title, salary)
    - dept (deptname, deptno, managerno) 
    - v4_empbio (empno, sex, birthdate, name)
  - schema version 5
    - v5_empacct (empno, hiredate, title, deptno, salary)
    - dept (deptname, deptno, managerno)
    - v5_empbio (empno, sex, birthdate, firstname, lastname)
- variational database
  - v_engineerpersonnel (empno, name, hiredate, title, deptname, presCond)
  - v_engineerpersonnel (empno, name, hiredate, title, deptname, presCond)
  - v_job (title, salary, presCond) 
  - v_empacct (empno, name, hiredate, title, deptname, deptno, salary, presCond)
  - v_dept (deptname, deptno, managerno, presCond)
  - v_empbio (empno, sex, birthdate, name,lastname,firstname, presCond)

## Example Plain Query upon different variant database
   - For version 1:
     ```
     SELECT empno, name, hiredate
     FROM   otherpersonnel
     ```
   - For version 2:
     ```
     SELECT empno, name, hiredate
     FROM   empacct
     ```
   - For version 3:
     ```
     SELECT empno, name, hiredate
     FROM   empacct
     ```
   - For version 4:
     ```
     SELECT empno, hiredate, name 
     FROM   empacct, empbio
     WHERE empacct.empno = empbio.empno 
     ```
   - For version 5:
     ```
     SELECT empno, firstname, lastname, hiredate 
     FROM   empacct, empbio
     WHERE empacct.empno = empbio.empno 
     ```
  
## NOTE:
The database is originally created in mySql, and converted to SQLite3 compatible dump by use tool [mysql2sqlite](https://github.com/dumblob/mysql2sqlite).
- The dump file is located in `./VDBMS/databases/employeeDB`
  - mySql dump file: `emp_vdb.sql`
  - sqlite3 dump file:`emp_vdb.db`