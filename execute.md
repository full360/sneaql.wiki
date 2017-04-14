#### Command: EXECUTE

**description:**

execute a SQL statement following the tag.

**parameters:**

* optional - variable name to store rows_affected

**behavior:**

* every sql_execute stores (and overwrites) 'last_statement_rows_affected' variable

**examples:**

     /*-execute-*/ 
     set session autocommit to off;
     
     /*-execute-*/ 
     set time zone to 'UTC';
     
     /*-execute-*/
     create table if not exists public.test(x integer);
     
     /*-execute first_insert-*/ --this example stores rows_affected in variable named 'first_insert'
     insert into public.test values (1);