# Preparing the Data

* [How to format recon.raw_catch input data](https://github.com/SeaAroundUs/lore/wiki/Formatting-Reconstructions-for-Integration)


# Preparing the Database

* Connect to the production server and select the data set you wish to replace (if applicable):

```sql
select * from recon.raw_catch where reference_id=130;
```

* Write the results to a file to serve as a back-up.

* Modify your select query for deletion:

```sql
delete from recon.raw_catch where reference_id=130;
```

# DB Maintenance

If you are integrating large sets of data, ensure that the raw_catch table does not exceed maximum capacity. To do this, 

1. keep track: `select * from schema_v('recon');`
2. run vacuums to reclaim storage : `vacuum full analyze recon.raw_catch;`

# Uploading New Data

It is **essential** you use Google Chrome when integrating data via the recon tool to avoid some compatibility issues

* Navigate to http://recon.seaaroundus.org/data_ingest/browse-upload/

  - Open the Developer Tools debug screen in chrome by pressing F12 and switch to the 'Network' tab. In the event that a file does not upload, this will provide information on the type of errors that prevented integration.

  - Under the 'Reference' drop-down menu, select the correct report to assign a corresponding reference_id to the data you are about to upload. There is a references table specifically for this in the Lookup Tables tab on recon.

  - Click the green Select data file button and browse to the document you need to upload.

  - Once selected, you will see the ‘Upload a new file’ change to ‘Uploading file.’ When it returns to the ‘Upload a new file’ state, then your data has successfully uploaded. If the file fails to upload, [troubleshoot](https://github.com/SeaAroundUs/lore/wiki/Integration-Errors) accordingly.

    - The source_file_id can be tracked in the recon.file_upload table. When a file fails to upload, the system still creates a source file entry:  

```sql 
select * from recon.file_upload where id=25; 
delete from recon.file_upload where id=25;
```

* Below there is a Normalize uploaded source file section. In the drop down menu, select your newly uploaded file and click the blue Normalize source file button. Depending on the size of your file, it may take some time to fully normalize. You can track this by running a select query on the database for your imported data: 

```sql
select * from recon.raw_catch where source_file_id=25;
```

* Alternatively, for very large data sets, you can normalize via the following query:

```sql
select recon.normalize_raw_catch_by_ids(array_agg(id)) from recon.raw_catch where source_file_id = 25;
```

# Troubleshooting

In the event that the integration fails, refer to the [troubleshoot](https://github.com/SeaAroundUs/lore/wiki/Integration-Errors) document.

# Reviewing Uploaded Data

* Navigate to the Health tab: http://qa1.recon.seaaroundus.org/data_ingest/health/

  - You can refresh each error individually by clicking on the time stamp or you can refresh all validation rules with the [SQL Processor Tool](https://github.com/SeaAroundUs/db-tools/wiki/SQL-Processor)

  - On the Raw Catch and Catch tabs, you can generate a list of ids with errors by clicking on the row number. On the Distribution tab, you can generate a list of taxon keys with errors by clicking on the row number. You can also generate a working set on Raw Catch by clicking on the description of the error

    - Errors than encompass only a few rows can be fixed by generating a working set directly from the Health page or as sub sets on the Browse and Upload tab.

    - Errors that encompass many rows can be fixed directly onto the data base with `update` or `delete` queries.

    - **Regardless of the method, you must remember to normalize any data that you have modified.**

  - As you implement fixes, refresh the validation rules until there are 0 errors.
