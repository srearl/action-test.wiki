##### start text  
some text  
some text  
some text  
some text  
some text  
some text  

```sql
-- constraint name only
SELECT *
FROM information_schema.table_constraints
WHERE table_name = 'human_indicators'
;
```

some text

```sql
-- constraint name and definition
SELECT
  conname,
  pg_catalog.pg_get_constraintdef(r.oid, true) as condef
FROM pg_catalog.pg_constraint r
WHERE r.conrelid in ('survey200.human_indicators'::regclass)
;
```


```sql
-- tables and views

SELECT
  tablename
FROM
  pg_catalog.pg_tables
WHERE
  pg_tables.schemaname = 'survey200'
ORDER BY
  tablename
;

SELECT * FROM pg_catalog.pg_views WHERE pg_views.schemaname = 'survey200' ;
```


some text  
some text  
some text  
some text  
some text  
some text  

[[link to home|Home]]   <!-- links to Home -->

[[link to home md|Home.md]]    <!-- links to Home.md file -->

[[link to end|Home#end-text]]  <!-- links to end-text on Home page -->