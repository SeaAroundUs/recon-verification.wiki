# Summary

- [x] Change code
- [x] Test on local
- [x] Commit/push code to GIT (migration script) for testing
- [x] Run migration script on QA
- [x] Test on QA
- [x] Run migration script on Prod
- [x] Test on prod

Note that steps can re-iterate too. For instance, if everything passes up to step 6 then fails, you will need to tweak and repeat some prior steps again until it is perfect.

# Stage 1: Adding a Validation Rule

**You will need to create an evolving migration script during this process as the changes to the code below will be run in QA (and again in prod). A migration script is used to describe incremental changes to be made to a live database (a bread-crumb trail). For example: [Sample Migration Script] (https://github.com/SeaAroundUs/integration-database/blob/master/migration/2016-08-26_Validation_Rules_batch.sql)**

*   To view the current list of validation rules, execute: ```select * from recon.validation_rule order by rule_id;```

    - Notice the rule id numbering system. There are intentional ranges of IDs so that we can quickly group related rules together while also providing room to grow each range.

**Step 1**: Modify the integration-database (int-db)
*   Pull the latest updated version of the int-db repo from GIT.
*   Open populate_recon.sql in the int-db and add a new line for your rule.
*   At the top of populate_recon.sql, there is already a truncate statement. Copy the insert statement alongside your new rule(s) and execute the query. Alternatively, you can select the entire script (including the preceding truncate statement) to re-populate the entire table.
*   Execute: ```select * from recon.maintain_validation_result_partition();```

    - Run this helper function as soon as you create or delete a validation rule. This function uses the information in validation_rule to manage the child partitions for you. Remember to run this because each rule has its own partition for performance reasons.

*   Execute: ```select * from recon.refresh_validation_result_partition(i_rule_id)```

    - Run this helper function to populate the partition with data. To refresh all validation rules at once, you can also use data_pump.py sqlprocessor in the db-tools repo to kick off the script.

*   In the validation_rule table, focus on the new rule: ```select * from recon.validation_rule where rule_id=xxx;```
*   To create the underlying view, open view_recon.sql in the int-db repo and navigate to the section that corresponds with your new rule. Follow the template of previous views. Note that the name of the view should match the table name used in the populate_recon.sql file. Execute to entire create statement to add this view.

    - This query **must** be optimized as it will be run against databases that span millions of rows. Refer to: [Optimizing Queries] (https://github.com/SeaAroundUs/recon-verification/wiki/Optimizing-Queries).

*   Open the warning_error.py file in the data_ingest sub-directory of the recon-verification repo. Follow the template of previous error views. Note that the message and view should match the populate_recon.sql file. Then, scroll to the bottom and add the class and its properties.

# Stage 2: Testing on Local DB

Refer to: [Setting up a sandbox environment] (https://github.com/SeaAroundUs/lore/wiki/Setting-up-a-sandbox-environment)  
Refer to: [Importing tables from different servers] (https://github.com/SeaAroundUs/lore/wiki/How-to-Import-Data-between-Different-Servers-on-Postgres)  

*   Ideally, start with a small sample size to ensure that the validation rule is flagging only the errors that you expect it to find. Connect to your local recon tool and refresh your new validation rule. It should flag all errors.

*   Apply your fixes and refresh the validation rule. It should flag less (or no) errors.

*   Once you are sure that your validation rule behaves correctly, induce a stress test. Execute the query on a larger sample size; remember, the current input data totals millions of rows that your query will be run against. The target here is to ensure that the page does not timeout when refreshing validation rules.

# Stage 3: Committing to QA and Prod

*   Commit and push your migration script to GIT in the correct repo. Other members of the team need to review and test the changes that have been proposed.

    - Note that scripts in the migration directory can be hooked to a jenkins build and executed via jenkins as well

*   Open your migration script and run it against the QA server.

    - cd to the location of the migration script then run:  `psql -h (server) -f (.sql migration file) (user) (database)`

*   Commit all of your changes to code as well as your running migration script to GIT.

    - In summary, we made three changes: A) populate_recon.sql in the int-db; B) view_recon.sql in the int-db; and C) warning_error.py in the data_ingest subdir of recon-verification

*   Connect to the QA recon tool and test.

*   Once everything is working as expected, re-run the migration script against the prod server and continue testing.