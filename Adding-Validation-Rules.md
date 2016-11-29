# Stage 1: Adding a Validation Rule

*   To view the current list of validation rules, execute: ```select * from recon.validation_rule order by rule_id;```

    - Notice the rule id numbering system. There are intentional ranges of IDs so that we can quickly group related rules together while also providing room to grow each range.

**Step 1**: Modify the integration-database (int-db)
*   Pull the latest updated version of the int-db repo from GIT.
*   Open populate_recon.sql in the int-db and add a new line for your rule.
*   At the top of populate_recon.sql, there is already a truncate statement. Copy the insert statement alongside your new rule(s) and execute the query. Alternatively, you can select the entire script (including the preceding truncate statement) to re-populate the entire table.
*   Execute: ```select * from recon.maintain_validation_result_partition;```

    - Run this helper function as soon as you create or delete a validation rule. This function uses the information in validation_rule to manage the child partitions for you. Remember to run this because each rule has its own partition for performance reasons.