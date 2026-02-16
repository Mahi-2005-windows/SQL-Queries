# Employee & Department SQL Queries

## Tables
- EMPLOYEE
- DEPARTMENT

---

# PART 1 – Employee_Master Table Operations

### 1. Create Employee_master table with data
```sql
CREATE TABLE employee_master AS
SELECT * FROM employee;


2. Delete records whose DeptNo = 10

DELETE FROM employee_master
WHERE deptno = 10;

3. Update 10% salary increment for DeptNo 20

UPDATE employee_master
SET sal = sal + (sal * 0.10)
WHERE deptno = 20;

4. Alter SAL column to NUMBER(10,2)

ALTER TABLE employee_master
MODIFY sal NUMBER(10,2);

5. Drop Employee_master table

DROP TABLE employee_master;

PART 2 – Retrieving Data

1. List all distinct jobs

SELECT DISTINCT job FROM employee;

2. Employees in Dept 30

SELECT * FROM employee
WHERE deptno = 30;

3. Department number & name greater than 20


SELECT deptno, dname
FROM department
WHERE deptno > 20;

4. Managers & Clerks in Dept 30


SELECT *
FROM employee
WHERE deptno = 30
AND job IN ('MANAGER', 'CLERK');

5. Clerk name, empno, department

SELECT ename, empno, deptno
FROM employee
WHERE job = 'CLERK';

6. Managers not in Dept 30

SELECT *
FROM employee
WHERE job = 'MANAGER'
AND deptno <> 30;

7. Employees in Dept 10 not Manager/Clerk

SELECT *
FROM employee
WHERE deptno = 10
AND job NOT IN ('MANAGER', 'CLERK');

8. Employees earning between 1200 and 1400

SELECT ename, job
FROM employee
WHERE sal BETWEEN 1200 AND 1400;

9. Clerks, Analyst, Salesman

SELECT ename, deptno
FROM employee
WHERE job IN ('CLERK', 'ANALYST', 'SALESMAN');

10. Names starting with M

SELECT ename, deptno
FROM employee
WHERE ename LIKE 'M%';

PART 3

1. Employees in Dept 30 in descending salary

SELECT ename, job
FROM employee
WHERE deptno = 30
ORDER BY sal DESC;

2. Job & DeptNo (name 5 letters, A____N)

SELECT job, deptno
FROM employee
WHERE ename LIKE 'A___N';

3. Names starting with S

SELECT ename FROM employee
WHERE ename LIKE 'S%';

PART 2 – Retrieving Data

1. List all distinct jobs
SELECT DISTINCT job FROM employee;

2. Employees in Dept 30

SELECT * FROM employee
WHERE deptno = 30;

3. Department number & name greater than 20

SELECT deptno, dname
FROM department
WHERE deptno > 20;

4. Managers & Clerks in Dept 30

SELECT *
FROM employee
WHERE deptno = 30
AND job IN ('MANAGER', 'CLERK');

5. Clerk name, empno, department

SELECT ename, empno, deptno
FROM employee
WHERE job = 'CLERK';

6. Managers not in Dept 30

SELECT *
FROM employee
WHERE job = 'MANAGER'
AND deptno <> 30;

7. Employees in Dept 10 not Manager/Clerk

SELECT *
FROM employee
WHERE deptno = 10
AND job NOT IN ('MANAGER', 'CLERK');

8. Employees earning between 1200 and 1400

SELECT ename, job
FROM employee
WHERE sal BETWEEN 1200 AND 1400;

9. Clerks, Analyst, Salesman

SELECT ename, deptno
FROM employee
WHERE job IN ('CLERK', 'ANALYST', 'SALESMAN');

10. Names starting with M

SELECT ename, deptno
FROM employee
WHERE ename LIKE 'M%';

PART 3
1. Employees in Dept 30 in descending salary

SELECT ename, job
FROM employee
WHERE deptno = 30
ORDER BY sal DESC;

2. Job & DeptNo (name 5 letters, A____N)

SELECT job, deptno
FROM employee
WHERE ename LIKE 'A___N';

3. Names starting with S

SELECT ename FROM employee
WHERE ename LIKE 'S%';