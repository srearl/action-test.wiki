##### start text  
some text  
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

```sql
-- constraint name and definition
SELECT
  conname,
  pg_catalog.pg_get_constraintdef(r.oid, true) as condef
FROM pg_catalog.pg_constraint r
WHERE r.conrelid in ('survey200.human_indicators'::regclass)
;
```

some text  
some text  
some text  
some text  
some text  
some text  
some text  
some text  
some text  
some text  
some text  
some text  
some text  
some text  
some text  
some text  
some text  
some text  
some text  
some text  
some text  
[[link to home|Home]]   <!-- links to Home -->

[[link to home md|Home.md]]    <!-- links to Home.md file -->

[[link to end|Home#end-text]]  <!-- links to end-text on Home page -->
