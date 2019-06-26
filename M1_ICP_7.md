This is the wiki page for ICP-7.

# Name: Sudheer Nimmagadda
## Class ID:21
### Team ID:5

Given in the question first we need to create a keyspace and perform the queries.

1. List the empno,ename,jobtitle,and hiredate of employee from the employee table.

First I created a keyspace "test" and then the query is shown below,

![](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M1_ICP7/Documentation/cql_q1.JPG)

Here we created a table emp with ID as primary key and inserted records into it.

2. List the name,salary of the employees who are clerks.

![](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M1_ICP7/Documentation/cql_q2.JPG)

Here I used ALTER command and added the salary and updated the records with salary as well as clerk in job title.

3. List the name,job,salary of every employee joined on ‘december 17,1980’.

![](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M1_ICP7/Documentation/cql_q3.JPG)

Here we select the hiredate particular to december 17, 1980.

4. List name and annual salary of all the employees.

![](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M1_ICP7/Documentation/cql_q4.JPG)

5. List the department name & deptno for departments having deptno.>=20

![](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M1_ICP7/Documentation/cql_query_5.JPG)

![](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M1_ICP7/Documentation/cql_query_5_2.JPG)

Here I updated the table with the department number column as well as the values and retrieved records with dept_no>=20.

6. Display employees’ names, salary and manager values of those employees whose salary is 50000 from EMP table using SELECT statement.

![](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M1_ICP7/Documentation/cql_query_6.JPG)

Here I selected the persons with salary equal to 50,000.

### Bonus:

2. Import any data from the given data set and apply the commands given.

So, I imported employees as well as courses data and performed some queries.

Employees-

![](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M1_ICP7/Documentation/cql_Bonus_Q1.JPG)

![](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M1_ICP7/Documentation/cql_Bonus_Q2.JPG)

![](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M1_ICP7/Documentation/cql_Bonus_Q3.JPG)

![](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M1_ICP7/Documentation/cql_Bonus_Q4.JPG)

Courses-

![](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M1_ICP7/Documentation/cql_courses_1.JPG)

![](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M1_ICP7/Documentation/cql_courses_2.JPG)

![](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M1_ICP7/Documentation/cql_courses_3.JPG)

![](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M1_ICP7/Documentation/cql_courses_4.JPG)

![](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M1_ICP7/Documentation/cql_courses_5.JPG)

![](https://github.com/nimms9/2019_Summer_CSEE5590_Big_Data_Programming/blob/master/M1_ICP7/Documentation/cql_courses_6.JPG)

These are some queries performed like update and select with specific condition on employees and courses tables.


