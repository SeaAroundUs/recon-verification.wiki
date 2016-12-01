It is **essential** you use Google Chrome when integrating data via the recon tool to avoid some compatibility issues

[placeholder](https://github.com/SeaAroundUs/lore/wiki/Formatting-Reconstructions-for-Integration)


# Preparing the Database

* Connect to the production server and select the data set you wish to replace (if applicable):

```sql
select * from recon.raw_catch where reference_id=130;
```

* Write the results to a file to server as a back-up.

* Modify your select query for deletion:

```sql
delete from recon.raw_catch where reference_id=130;
```

# Uploading New Data