
## Oracle PL/SQL Conversion in Redshift -(Cursors)

Migrating your Oracle data warehouse to Amazon Redshift can substantially improve data load performance, increase scalability, and save costs and of course faster queries , however these are non-procedural queries means with no if then else, iterative logic like looping through recordset in a cursor.

So ,How do you implement PL/SQL functionality in Redshift? 
This is where open source product called "SneaQL" offered by Full360 can fill the gap.

Let’s take this use case with the following oracle stored procedure and run  
via simple to install SneaQL:
![](https://drive.google.com/file/d/0B957iBcemWUkRFduNlQwYUQ1TGs/view?usp=sharing)