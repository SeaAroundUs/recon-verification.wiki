A brief summary of the normalization and error/warning steps:

1. Walk through each text field with a corresponding ID field, ex: EEZ and EEZ_ID
2. If a corresponding row is found, enter that ID into the ID field
3. If a corresponding row is NOT found, enter 0 into that field
    - Exception: for EEZ 0 is a legit value, so we use NULL instead
4. Save all changes to the database
5. Use the warning/error views to check for warnings/errors in the updated set of data
    - We do this by selecting form the views where the raw_catch_id is part of our working set

Normalization is an important part of database management, read more about it here:
https://en.wikipedia.org/wiki/Database_normalization