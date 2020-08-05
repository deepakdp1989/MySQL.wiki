1. **ACID** properties   

**Atomocity**: "The entire transaction happens at once or doesn't happen at all"   

**Consistency**: "The database must be consistent before and after the transaction"   

**Isolation**: "Multiple transaction happen independently without interference"   

**Durability**: "The changes of a successful transaction occurs even if the system failure occurs"   


2. **Normalization**   

1 nf: Columns have values in smallest breakable unit.  
2 nf: Remove redundancy and Create relationship between the tables using foreign keys.  
3 nf: Does not contain columns (attributes) that are not fully dependent upon the primary key

Codd's rules:

3. **Indexes** clustered and non-clustered indexes, B tree, heap data structure.

Difference between **Clustered and NonClustered Index**:
--> **Only one clustered index per table**, where as you can have more than one non clustered index
--> **Clustered index is faster than a non clustered index**, because, the non-clustered index has to refer back to the table, if the selected column is not present in the index.
--> **Clustered index determines the storage order of rows in the table**, and hence doesn't require additional disk space, but where as a Non Clustered index is stored seperately from the table, additional storage space is required.
Non-clustered index creates an object and points 

4. Primary keys, Foreign Keys, Unique keys, Composite keys / index

5.  **Query Optmization**:
Explain plan  
All columns in Group By to be selected with the SELECT clause.  
Check and use indexes wisely.

6. **Database engines**:
MySQL: MyISAM,innoDB  
iSAM is the default engine.  

**innoDB** supports referential integrity and foreign keys including cascaded deletes and updates.  MyISAM doesn't support referential integrity.  
MyISAM does not support transactions whereas InnoDb does.  
InnoDB supports auto-recovery and rollback of changes.

7. Find nth highest salary - with rank() and without rank(), LIMIT, TOP

Using LIMIT in MySQL:

nth highest:
`SELECT salary FROM Employee ORDER BY salary DESC LIMIT N-1, 1;`
2nd highest:
`SELECT salary FROM Employee ORDER BY salary DESC LIMIT 1,1;`
3rd highest:
`SELECT salary FROM Employee ORDER BY salary DESC LIMIT 1,1;`

Using ROW_NUMBER(): This query will only work well if there are no duplicates    

`SELECT * FROM 
(
SELECT e.*, ROW_NUMBER() OVER (ORDER BY salary DESC) rn 
FROM Employee e 
)WHERE rn = N;`
/*N is the nth highest salary*/

Using DENSE_RANK

`SELECT * from(
SELECT ename, sal, dense_rank()
OVER(ORDER by sal DESC)r FROM Employee)
WHERE r=&n;`
reference: https://www.geeksforgeeks.org/find-nth-highest-salary-table/

8. Find organization heirarchy  
For input as an employee id, the result set would be the employee and manager in a record and then the manager in the previous record as employee and its manager in the other record and so on.    

Solution: Using recursive CTE

9. Delete duplicate rows in a table - with and without partition(), row_number  

Using Max():
`DELETE FROM [SampleDB].[dbo].[Employee]`
    `WHERE ID NOT IN`
    `(`
        `SELECT MAX(ID) AS MaxRecordID`
        `FROM [SampleDB].[dbo].[Employee]`
        `GROUP BY [FirstName], `
                 `[LastName], `
                 `[Country]`
    `);`

Using CTE:  
`WITH EmployeesCTE As  `
`(  `
`SELECT *, ROW_NUMBER() OVER (PARTITION BY ID ORDER BY ID) AS RowNumber`
`FROM Employees`
`)`
`DELETE FROM EmployeesCTE WHERE RowNumber > 1;`


10. Joins - Self join, alias, Left join, Right join, sub queries, exists

[MySQL Joins](https://stevestedman.com/wp-content/uploads/MySqlJoinTypesThumbnail-774x1024.png)  

SELF JOIN  - All rows in a table  
INNER JOIN / JOIN  - Rows from both the tables having matching values for the joining column  
LEFT OUTER JOIN / LEFT JOIN  - All rows from the left table  
LEFT JOIN with exclusion  - All rows from left table except the rows having matching values for the joining column  
RIGHT OUTER JOIN / RIGHT JOIN   - All rows from the right table  
EXISTS - semi join  - Similar to inner join  

`SELECT *`
`FROM Table1 t1`
`WHERE EXISTS (SELECT 1`
`FROM Table2 t2`
`WHERE t1.fk = t2.id`
`);  `

NOT EXISTS - anti semi join  - Similar to left join with exclusion  

`SELECT *`
`FROM Table1 t1`
`WHERE NOT EXISTS (SELECT 1`
`FROM Table2 t2`
`WHERE t1.fk = t2.id`
`);`

Joins with three tables: INNER JOIN to SELECT, LEFT JOIN to exclude the other   

FULL OUTER JOIN: All records from two tables.

`SELECT * FROM Table1 t1`
`LEFT OUTER JOIN Table2 t2`
`ON t1.fk = t2.id`
`UNION`
`SELECT * FROM Table1 t1`
`RIGHT OUTER JOIN Table2 t2`
`ON t1.fk = t2.id;`

FULL OUTER JOIN with exclusion: All records from the two tables except the common ones as per the joining column.

`SELECT * FROM Table1 t1`
`LEFT OUTER JOIN Table2 t2`
`ON t1.fk = t2.id`
`WHERE t2.id IS NOT NULL`
`UNION`
`SELECT * FROM Table1 t1`
`RIGHT OUTER JOIN Table2 t2`
`ON t1.fk = t2.id`
`WHERE t1.ID IS NOT NULL;`

11. Union, Union All

UNION of two tables gets all the records from the tables after eliminating the duplicates.  
UNION ALL of two tables gets all the records from the tables without eliminating the duplicates.

12. GROUP BY and then ORDER BY. ORDER BY and then GROUP BY  

group by first and then order by can be done.
Use sub query for order by first and then group by.

13. Delete from multiple tables

`DELETE A.*, B.* FROM  `
`A INNER JOIN B USING (A.id = B.id)  `
`WHERE <<condition>>`

14. Get last generated id. How and where to use it?
It is important to store this metric.

15. With statement

16. Transactions
Concurrency:
https://csharp-video-tutorials.blogspot.com/2015/08/sql-server-concurrent-transactions.html
Dirty Read:
https://csharp-video-tutorials.blogspot.com/2015/08/sql-server-dirty-read-example.html
Lost Update:
https://csharp-video-tutorials.blogspot.com/2015/08/sql-server-lost-update-problem.html
Non repeatable read:
https://csharp-video-tutorials.blogspot.com/2015/08/non-repeatable-read-example-in-sql.html
Phantom read:
https://csharp-video-tutorials.blogspot.com/2015/08/phantom-reads-example-in-sql-server.html


17. Replace NULL  
COALESCE statement , CASE WHEN, ISNULL.

18. Stored procedures  
Importance of stored procedures:  
Reusability,   less transfer over network as only the procedure call is transferred and not the entire query.


`DELIMITER //`
`CREATE PROCEDURE country_hos`
`(IN con CHAR(20))`
`BEGIN`
  `SELECT Name, HeadOfState FROM Country`
  `WHERE Continent = con;`
`END //`
`DELIMITER ;`   

CALL country_hos('Europe');

19. Temporary variables and tables. How and where to use it? Views vs temporary tables.  

https://www.c-sharpcorner.com/article/difference-among-cte-derived-table-temp-table-sub-query/

By default, all temporary tables are removed by MySQL when the connection is closed. However, if you develop an application that uses connection pools (commonly in Web applications) or persistent connections (commonly in desktop applications), then there is no guarantee that the temporary tables will be removed automatically when your business logic is executed, because the database connection may be still physically open.

Therefore, a best practice is to always remove temporary tables manually when the business logic doesn’t use them. This practice will avoid conflicts when serving different requests that use a temporary table and the application uses persistent connections because the temporary tables live while the connection is still open.

If the temporary table is created inside the stored procedure, it gets dropped automatically upon the completion of stored procedure execution.

20. Views

21. Check version of database, information_schema, process list, date

22. Common Table Expression  
WITH statement  

23. Views, Triggers, Cursor(can be replaced with UPDATE CASE WHEN )

24. Derived tables

25. Alternative for GROUP_CONCAT in MS SQL

26. Preventing SQL injection  

To avoid SQL injection:  
Use parameterized queries or  
use stored procedures.

27. Deadlock prevention and handling    

https://dev.mysql.com/doc/refman/5.7/en/innodb-deadlocks-handling.html  
https://dev.mysql.com/doc/refman/5.7/en/innodb-deadlocks.html  
https://www.percona.com/blog/2014/10/28/how-to-deal-with-mysql-deadlocks/  
https://vladmihalcea.com/database-deadlock/  

28. Snapshots  
Data snapshots in data replication  

29. Data Warehousing and Data Mining - Snowflake Schema and Star Schema.

30. Replication  

If the master database contains existing data it is necessary to copy this data to each slave. There are different ways to dump the data from the master database.  
It is usual to provide a connection in the application code with the write access for delete/update/insert which immediately closes on doing the work needed and another connection to SELECT from the database.
The connection to SELECT is over slave and can be switched to the master on lag of the sync between master and slave.  One can explore ProxySQL.

31. Sharding  
https://www.digitalocean.com/community/tutorials/understanding-database-sharding  
Helps with horizontal scaling

32. Database Clustering, Distributed databases  
Database Clustering is the process of combining more than one servers or instances connecting a single database.  

33. Horizontal scaling, Vertical scaling. Read/Write.  


34. Control files  


Reference: 
https://www.pragimtech.com/courses/sql-server-tutorial-for-beginners/
https://www.youtube.com/user/kudvenkat/community
https://www.percona.com/blog/

Alternative for Pivot in MySQL:
https://www.tarynpivots.com/post/how-to-rotate-rows-into-columns-in-mysql/
https://dba.stackexchange.com/questions/164711/how-to-pivot-rows-into-columns-mysql

Alternative for RANK in MySQL:
https://codingsight.com/pivot-tables-in-mysql/

https://towardsdatascience.com/high-availability-mysql-cluster-with-load-balancing-using-haproxy-and-heartbeat-40a16e134691