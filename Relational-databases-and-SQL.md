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

3. **Indexes **- clustered and non-clustered indexes, B tree, heap data structure.

Difference between **Clustered and NonClustered Index**:
1. **Only one clustered index per table**, where as you can have more than one non clustered index
2. **Clustered index is faster than a non clustered index**, because, the non-clustered index has to refer back to the table, if the selected column is not present in the index.
3. **Clustered index determines the storage order of rows in the table**, and hence doesn't require additional disk space, but where as a Non Clustered index is stored seperately from the table, additional storage space is required.
Non-clustered index creates an object and points 

4. Primary keys, Foreign Keys, Unique keys, Composite keys / index

5.  **Query Optmization**:
Explain plan
All columns in Group By to be selected

6. Database engines:
MySQL: iSAM,  
MSQL:  
Oracle:  

7. Find nth highest salary - with rank() and without rank(), LIMIT

Using LIMIT in MySQL:

nth highest:
`SELECT salary FROM Employee ORDER BY salary DESC LIMIT N-1, 1;`
2nd highest:
`SELECT salary FROM Employee ORDER BY salary DESC LIMIT 1,1;`
3rd highest:
`SELECT salary FROM Employee ORDER BY salary DESC LIMIT 1,1;`

Using ROW_NUMBER() in Oracle:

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

6. Find organization heirarchy

7. Delete duplicate rows in a table - with and without partition(), row_number  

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

Using:  
`WITH EmployeesCTE As  `
`(  `
`SELECT *, ROW_NUMBER() OVER (PARTITION BY ID ORDER BY ID) AS RowNumber`
`FROM Employees`
`)`
`DELETE FROM EmployeesCTE WHERE RowNumber > 1;`



8. Joins - Self join, alias, Left join, Right join, sub queries, exists

7. Union, Union All, Full Union, Coalesce

8. Group by and then order by. Order by and then group by

9. Delete from multiple tables

10. Get last generated id. How and where to use it?

11. With statement

12. Transactions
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


13. Replace NULL

14. Stored procedures

15. Temporary variables and tables. How and where to use it? Views vs temporary tables.  

https://www.c-sharpcorner.com/article/difference-among-cte-derived-table-temp-table-sub-query/

By default, all temporary tables are removed by MySQL when the connection is closed. However, if you develop an application that uses connection pools (commonly in Web applications) or persistent connections (commonly in desktop applications), then there is no guarantee that the temporary tables will be removed automatically when your business logic is executed, because the database connection may be still physically open.

Therefore, a best practice is to always remove temporary tables manually when the business logic doesn’t use them. This practice will avoid conflicts when serving different requests that use a temporary table and the application uses persistent connections because the temporary tables live while the connection is still open.

If the temporary table is created inside the stored procedure, it gets dropped automatically upon the completion of stored procedure execution.

16. Views

17. Check version of database, information_schema, process list

18. Common Table Expression

19. Views, Triggers, Cursor(can be replaced with UPDATE CASE WHEN )

20. Derived tables

21. Alternative for Group by in MS SQL

22. Preventing SQL injection

23. Deadlock prevention and handling

24. Snapshots

25. Data Warehousing and Data Mining - Snowflake Schema and Star Schema.

26. Replication

27. Sharding

28. Database Clustering, Distributed databases

29. Horizontal scaling, Vertical scaling. Read/Write.

30. Control files:

31. Query Optimization:


Reference: 
https://www.pragimtech.com/courses/sql-server-tutorial-for-beginners/
https://www.youtube.com/user/kudvenkat/community
https://www.percona.com/blog/

Alternative for Pivot in MySQL:
https://www.tarynpivots.com/post/how-to-rotate-rows-into-columns-in-mysql/
https://dba.stackexchange.com/questions/164711/how-to-pivot-rows-into-columns-mysql

Alternative for RANK in MySQL:
https://codingsight.com/pivot-tables-in-mysql/