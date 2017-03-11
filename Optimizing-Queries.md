# Sample Exercise: Optimizing Queries

1. Copy the raw query behind the view and run explain on it, like this:

  ```sql
  explain SELECT rc.taxon_key as id, sum(amount) 
   FROM recon.raw_catch rc 
   WHERE rc.taxon_key not in (select t.taxon_key from distribution.taxon_distribution t)
   GROUP BY rc.taxon_key 
  HAVING sum(amount) > 1000;
  ```

2.  You get these two lines in the explain output:

    ```
    Seq Scan on raw_catch rc  (cost=0.00..1176654418039.36 rows=2724010 width=12)

    Seq Scan on taxon_distribution t  (cost=0.00..266274.08 rows=14525508 width=4)
    ```

    - Note that the cost figures are pretty esoteric. Our focus will be the rows figure. It tells you how many rows that operation will be processing. Another indication of optimization is the run time of each executed query. When the UI makes a call to the middle-tier (MT) API to get data for each page, if the MT does not return in a pre-determined timeout threshold, the UI will present you with a gateway timeout error (which is approximately two minutes).

3.  Currently, the table is being scanned sequentially from beginning to end. Somehow, we need a query that can make use of the existing taxon_key index in each of the two tables. First off, we know the number of distinct taxon_key is finite and relatively small (3000 or less). So, if we have a WITH clause to pre-compute the list of distinct taxon keys from the taxon_distribution table then we can use that distinct list to join up with the raw_catch table. We can use that distinct list to join up with the raw_catch table, essentially querying a 6.5 million row table join to a WITH table that only has 2000 rows or less.

    - Note how the raw_catch table is still fully scanned. This is because you are using the left join. For the left join, it has to pull all rows from raw_catch anyway. But, at least, this version does not return 14 million rows in the 'not in ()' operation.
<br><br>

   ```sql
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

4.  Finally, we can create an index to the raw_catch table:

    - Ensure this is create statement is added to index_recon.sql in the int-db
<br><br>

  ```sql
  CREATE INDEX raw_catch_taxon_key_amount_idx ON recon.raw_catch(taxon_key, amount);
  ```

5.  With the index added to the raw_catch table, when you explain on the query, you now get this line in the output:

    - The db engine no longer needs to go to the raw_catch table itself to get the data to process this query. It only needs to use the new index and the new index only has two columns in it. One is an integer which take 4 bytes to store while the other is a float which takes 8 bytes to store. Remember, to get a row, the db engine will have to iterate from one row to the next. When the row size is large, there is a lot more space to traverse whether it be disk space or memory space.
<br><br>

  ```
  Index Only Scan using raw_catch_taxon_key_amount_idx on raw_catch  (cost=0.43..216429.96 rows=6744321 width=12)
  ```

---
## Remember, the goals: <br><br>1) to create or make use of pre-existing indexes <br><br> 2) to reduce the number of rows each operation processes <br><br> 3) to reduce the run time below the timeout threshold
---