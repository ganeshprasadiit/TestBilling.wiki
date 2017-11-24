select * from employees

--Multi-row functions / aggregate functions
select count(*) from employees;

select MAX(salary) from employees;

select MIN(SALARY) from employees;

select AVG(SALARY) FROM EMPLOYEES;

-- detail of employee who draws maximum salary
select * from employees
where salary = (select max(salary) from employees);

--detail of employees who draw salary more than the average salary
select * from employees
where salary > (select avg(salary) from employees);

--GROUP BY
--Used to group sets of data within a dataset and apply aggregate functions
--Find out what is the maximum salary in each department

SELECT MAX(SALARY), DEPARTMENT_ID
FROM EMPLOYEES
GROUP BY DEPARTMENT_ID;

--How many records in each group
SELECT MAX(SALARY), DEPARTMENT_ID, COUNT(*)
FROM EMPLOYEES
GROUP BY DEPARTMENT_ID;

--Group by multiple columns
SELECT MAX(SALARY), DEPARTMENT_ID, MANAGER_ID, COUNT(*)
FROM EMPLOYEES
GROUP BY DEPARTMENT_ID, MANAGER_ID
ORDER BY DEPARTMENT_ID, MANAGER_ID;

--Normal Forms
--First Normal Form (1NF)
--Second Formal Form (2NF)
--Third Normal Form (3NF)

ALFRED PENNYWORTH   60  100000  BRUCE WAYNE




