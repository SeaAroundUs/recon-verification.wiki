Normalization assigns primary key to IDs columns in the recon.raw_catch table only. We next need to push data from the recon.raw_catch table to the recon.catch table. It is the data in the recon.catch table what we would send to Merlin for allocation. The Recon's Edit&Normalize page provides the "Commit Page" functionality to push data to the recon.catch table. 

Below are brief summaries of the normalization and commit workflows:

### Normalization workflow
A brief summary of the normalization and error/warning steps:

1. Walk through each text field with a corresponding ID field, ex: `EEZ` and `EEZ_ID`
2. If a corresponding row is found, enter that ID into the ID field
3. If a corresponding row is NOT found, enter 0 into that field
    - Exception: for `EEZ_ID` 0 is a legit value, so we use NULL instead
4. Save all changes to the database
5. Use the warning/error views to check for warnings/errors in the updated set of data
    - We do this by selecting from the views where the raw_catch_id is part of our working set

### Commit workflow
A brief summary of the commit workflow:

1. For a given set of ids, grab the corresponding rows from `raw_catch`
    - In general these are id fields. The text fields brought over don't have corresponding ID fields
2. If a row has been committed before, update the changed fields
3. If a row has not been committed before, create a new row and associate it with the `raw_catch` row via the `raw_catch_id` field on the `catch` table
    - This `raw_catch_id` field is how we detect if this is an update vs. an insert
4. Update the `last_committed` field on the `raw_catch` field
    - This is how we detect if the latest changes on `raw_catch` have been committed. If the `last_modified` value is later than the `last_committed` field then we know there are uncommitted changes