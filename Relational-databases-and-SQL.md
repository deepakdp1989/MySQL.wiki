1. ACID properties
Atomocity: "The entire transaction happens at once or doesn't happen at all"
Consistency: "The database must be consistent before and after the transaction"
Isolation: "Multiple transaction happen independently without interference"
Durability: "The changes of a successful transaction occurs even if the system failure occurs"

2. Normalization - 
1 nf:  
2 nf:
3 nf:
Codd's rules:

3. Indexes - clustered and non-clustered indexes, B tree

4. Primary keys, Foreign Keys, Unique keys, Composite keys

5. Find nth highest salary - with rank() and without rank(), LIMIT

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
) 
WHERE rn = N; `
/*N is the nth highest salary*/

Using DENSE_RANK

`SELECT * from(
SELECT ename, sal, dense_rank()
OVER(ORDER by sal DESC)r FROM Employee)
`WHERE r=&n;`
reference: https://www.geeksforgeeks.org/find-nth-highest-salary-table/

6. Find organization heirarchy

7. Delete duplicate rows in a table - with and without partition(), row_number

8. Joins - Self join, alias, Left join, Right join, sub queries, exists

7. Union, Union All, Full Union, Coalesce

8. Group by and then order by. Order by and then group by

9. Delete from multiple tables

10. Get last generated id. How and where to use it?

11. With statement

12. Transactions

13. Replace NULL

14. Stored procedures

15. Temporary tables. How and where to use it? Views vs temporary tables.

16. Views

17. Check version of database, information_schema, process list

18. Common Table Expression

19. Views, Triggers, Cursor

20. Derived tables

21. Alternative for Group by in MS SQL

22. Preventing SQL injection

23. Deadlock prevention and handling

24. Snapshots

25. Data Warehousing and Data Mining - Snowflake Schema and Star Schema.

26. Replication

27. Sharding

28. Clustering, Distributed databases

29. Horizontal scaling, Vertical scaling. Read/Write.

30. Control files:

31. Query Optimization:


Reference: 
https://www.pragimtech.com/courses/sql-server-tutorial-for-beginners/
https://www.youtube.com/user/kudvenkat/community
https://www.percona.com/blog/