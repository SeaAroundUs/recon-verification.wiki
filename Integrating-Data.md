# Preparing the Data
It is **essential** you use Google Chrome when integrating data via the recon tool to avoid some compatibility issues

* In Chrome, navigate to recon: recon.seaaroundus.org

* Click on the Browse & Upload tab and download the current template. Any data that you upload **must** match these headers.

  - [x] All required columns are populated (ie. not null) and are in the correct format

  - fishing_entity (character)  
  - eez (character)  
  - fao_area (character)  
  - layer (numerical)  
  - sector (character)  
  - catch_type (character)  
  - reporting_status (character)  
  - year (numerical)  
  - taxon_name (character)  
  - amount (numerical)  
  - input_type (character)  

  - [x] 
  - [x] 
  - [x] 
  - [x] 
  - [x] 
  - [x] 
  - [x] 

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