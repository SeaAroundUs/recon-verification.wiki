# Preparing the Data
It is **essential** you use Google Chrome when integrating data via the recon tool to avoid some compatibility issues

* In Chrome, navigate to recon: recon.seaaroundus.org

* Click on the Browse & Upload tab and download the current template. All data that will be integrated into the recon.raw_catch input table **must** match these headers and their order. Moreover,

  - [x] All required columns are populated (ie. not null) and are in the correct format (**case-sensitive**)

  - fishing_entity (character)  
    - **must** exist in the master.fishing_entity table under the 'name' column
    - Note that 'Fishing Country Unknown' (223) should be used for layer 1 and 2 only while 'Unknown Fishing Country' (213) should be used for layer 3 only

  - eez (character)  
    - **must** exist in the master.eez table under the 'name' column

  - fao_area (character)
    - **must** exist in the master.fao_area table under the 'name' column

  - layer (numerical)
    - **must** exist in the master.data_layer table under the 'data_layer_id' column
    - Layer 1 = Domestic. If fishing_entity_id = is_home_eez_of_fishing_entity_id in the master.eez table, then layer should be 1.
    - Layer 2 = Foreign. If fishing_entity_id <> is_home_eez_of_fishing_entity_id in the master.eez table, then layer should be 2. **Note** that sector **must** be Industrial in this case.
    - Layer 3 = Large pelagics. If sector = Industrial, and taxon_name appears in the master.layer3_taxon table, then layer should be 3. This should **not** be in the recon.raw_catch table.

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