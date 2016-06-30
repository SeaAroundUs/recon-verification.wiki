Recon data upload [template](https://github.com/SeaAroundUs/recon-verification/blob/master/reconstruction_verification/static/template.xlsx) allow users to upload catch data in the more flexible text format for most data fields (taxon name, fishing entity name, etc.) to the raw_catch table. But for down-line processes, the associated IDs columns in the raw_catch table need to be assigned the primary key values corresponding to each of the input text fields. The primary key lookup and assignment process is what's referred to as normalization in recon-verification. A more theoretical review of database normalization is also available [here](https://en.wikipedia.org/wiki/Database_normalization)

Below are a list of columns the Recon tool's normalization process update:
```
fishing_entity_id,
original_country_fishing_id, 
eez_id,
fao_area_id,
sector_type_id,
input_type_id,
catch_type_id,
reporting_status_id,
nafo_division_id, 
taxon_key, 
original_taxon_name_id,
original_fao_name_id,
ices_area_id,
last_modified
```
