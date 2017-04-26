
## Oracle PL/SQL Conversion in Redshift -(Cursors)

Migrating your Oracle data warehouse to Amazon Redshift can substantially improve data load performance, increase scalability, and save costs and of course faster queries , however these are non-procedural queries means with no if then else, iterative logic like looping through recordset in a cursor.

So ,How do you implement PL/SQL functionality in Redshift? 
This is where open source product called "SneaQL" offered by Full360 can fill the gap.

Let’s take this use case with the following oracle stored procedure and run  
via simple to install SneaQL:

<img src="https://raw.githubusercontent.com/full360/sneaql/master/Images/3B_DEMO_ORA_SP.png" alt="PL/SQL Proc" width="1100">

I have migrated an oracle table called demo_user into redshift (viewing in SQL Workbench/J)

<img src="https://raw.githubusercontent.com/full360/sneaql/master/Images/oracle-table-blog.png" alt="PL/SQL Table" width="900">

I wish to move records from here to another table called demo_experts as a result of executing the above oracle stored procedure.
This stored Procedure creates a cursor to get all records starting with zip code 7,then it loops through each record and moves it into another table called demo_experts only if  good_tipper attribute is true.
There are two  SQL query in this stored procedure which Redshift can just run in a blink of an eye and also there are two Redshift limitations as well , first creating a cursor , second looping through the cursor.

Let me walk you through how SneaQL will overcome this limitation with 2 simple instruction tags.And this is not a tested stored procedure .The focus here is not about PL SQL syntax but how SneaQL executes the procedural code in Redshift. 

Lets copy these two sql queries into a file ,say demo.sql in a folder say 'Sneaql-Demo'
```
/*-recordset rs-*/
  SELECT id,first_name ,last_name ,case when good_tipper = true then 'true' else 'false$
      FROM beer.demo_user where zip_code like '7%';

/*-iterate rs include good_tipper = true -*/
insert into beer.demo_experts(   id,first_name ,last_name,good_tipper ,zip_code )
           values(:rs.id,':rs.first_name' ,':rs.last_name' ,':rs.good_tipper'::boolean $
```
