# Stage 1: Adding a Validation Rule

*   To view the current list of validation rules, execute: ```select * from recon.validation_rule order by rule_id;```

    - Notice the rule id numbering system. There are intentional ranges of IDs so that we can quickly group related rules together while also providing room to grow each range.

**Step 1**: Modify the integration-database (int-db)
*   Pull the latest updated version of the int-db repo from GIT.
*   Open populate_recon.sql in the int-db and add a new line for your rule.
*   At the top of populate_recon.sql, there is already a truncate statement. Copy the insert statement alongside your new rule(s) and execute the query. Alternatively, you can select the entire script (including the preceding truncate statement) to re-populate the entire table.
*   Execute: ```select * from recon.maintain_validation_result_partition;```

    - Run this helper function as soon as you create or delete a validation rule. This function uses the information in validation_rule to manage the child partitions for you. Remember to run this because each rule has its own partition for performance reasons.

*   Execute: ```select * from recon.refresh_validation_result_partition(i_rule_id)```

    - Run this helper function to populate the partition with data. To refresh all validation rules at once, you can also use data_pump.py sqlprocessor in the db-tools repo to kick off the script.

*   In the validation_rule table, focus on the new rule: ```select * from recon.validation_rule where rule_id=xxx;```
*   To create the underlying view, open view_recon.sql in the int-db repo and navigate to the section that corresponds with your new rule. Follow the template of previous views. Note that the name of the view should match the table name used in the populate_recon.sql file. Execute to entire create statement to add this view.

    - This query **must** be optimized as it will be run against databases that span millions of rows. Refer to 'Sample Exercise: Optimizing Queries' at the bottom of the wiki if required.

*   Open the warning_error.py file in the data_ingest sub-directory of the recon-verification repo. Follow the template of previous error views. Note that the message and view should match the populate_recon.sql file. Then, scroll to the bottom and add the class and its properties.

# Stage 2: Importing Tables
# Stage 3: Testing on Local DB
# Stage 4: Committing to QA
# Sample Exercise: Optimizing Queries

*  Copy the raw query behind the view and run explain on it, like this:

```
explain SELECT rc.taxon_key as id, sum(amount) 
  FROM recon.raw_catch rc 
 WHERE rc.taxon_key not in (select t.taxon_key from distribution.taxon_distribution t)
 GROUP BY rc.taxon_key 
HAVING sum(amount) > 1000;
```
*  You get these two lines in the explain output:

    - Note that the cost figures are pretty esoteric. Our focus will be the rows figure. It tells you how many rows that operation will be processing. Another indication of optimization is the run time of each executed query.

```
Seq Scan on raw_catch rc  (cost=0.00..1176654418039.36 rows=2724010 width=12)

Seq Scan on taxon_distribution t  (cost=0.00..266274.08 rows=14525508 width=4)
```

*  Currently, the table is being scanned sequentially from beginning to end. Somehow, we need a query that can make use of the existing taxon_key index in each of the two tables. First off, we know the number of distinct taxon_key is finite and relatively small (3000 or less). So, if we have a WITH clause to pre-compute the list of distinct taxon keys from the taxon_distribution table then we can use that distinct list to join up with the raw_catch table. We can use that distinct list to join up with the raw_catch table, essentially querying a 6.5 million row table join to a WITH table that only has 2000 rows or less.

    - Note how the raw_catch table is still fully scanned. This is because you are using the left join. For the left join, it has to pull all rows from raw_catch anyway. But, at least, this version does not return 14 million rows in the 
'not in ()' operation.

```
explain 

WITH distributions(taxon_key) 
  as (select distinct taxon_key from distribution.taxon_distribution)

SELECT rc.taxon_key as id, sum(amount) 
  FROM recon.raw_catch rc
  LEFT JOIN distributions d on (rc.taxon_key = d.taxon_key)
 WHERE d.taxon_key is null 
 GROUP BY rc.taxon_key 
HAVING sum(amount) > 1000;
```

*  Finally, we can create an index to the raw_catch table:

    - Ensure this is create statement is added to index_recon.sql in the int-db

```
CREATE INDEX raw_catch_taxon_key_amount_idx ON recon.raw_catch(taxon_key, amount);
```

*  With the index added to the raw_catch table, when you explain on the query, you now get this line in the output:

    - The db engine no longer needs to go to the raw_catch table itself to get the data to process this query. It only needs to use the new index and the new index only has two columns in it. One is an integer which take 4 bytes to store while the other is a float which takes 8 bytes to store. Remember, to get a row, the db engine will have to iterate from one row to the next. When the row size is large, there is a lot more space to traverse whether it be disk space or memory space.

```
Index Only Scan using raw_catch_taxon_key_amount_idx on raw_catch  (cost=0.43..216429.96 rows=6744321 width=12)
```
