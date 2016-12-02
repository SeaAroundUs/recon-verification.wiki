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

# Uploading New Data

It is **essential** you use Google Chrome when integrating data via the recon tool to avoid some compatibility issues

* Navigate to http://recon.seaaroundus.org/data_ingest/browse-upload/

  - Open the Developer Tools debug screen in chrome by pressing F12 and switch to the 'Network' tab. In the event that a file does not upload, this will provide information on the type of errors that prevented integration.

  - Under the 'Reference' drop-down menu, select the correct report to assign a corresponding reference_id to the data you are about to upload. There is a references table specifically for this in the Lookup Tables tab on recon.

  - Click the green Select data file button and browse to the document you need to upload.

  - Once selected, you will see the ‘Upload a new file’ change to ‘Uploading file.’ When it returns to the ‘Upload a new file’ state, then your data has successfully uploaded.