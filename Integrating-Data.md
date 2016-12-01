# Preparing the Data
It is **essential** you use Google Chrome when integrating data via the recon tool to avoid some compatibility issues

* In Chrome, navigate to recon: recon.seaaroundus.org

* Click on the Browse & Upload tab and download the current template. All data that will be integrated into the recon.raw_catch input table **must** match these headers and their order. Moreover,

  - [x] All **required** columns are populated (ie. not null) and are in the correct format (**case-sensitive**)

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
    - Layer 2 = Foreign. If fishing_entity_id <> is_home_eez_of_fishing_entity_id in the master.eez table, then layer should be 2. **Note** that sector **must** be Industrial in this case. 'High Seas' and 'Outside of EEZ' are always layer 2.
    - Layer 3 = Large pelagics. If sector = Industrial, and taxon_name appears in the master.layer3_taxon table, then layer should be 3. This should **not** be in the recon.raw_catch table.

  - sector (character)  
    - **must** exist in the master.sector_type table under the 'name' column
    - **must** be Layer 1 if sector = Recreational, Subsistence or Artisanal
    - **must** be Industrial if Layer = 2 or 3
    - **must** be Industrial if geo.eez_ccamlr_combo, geo.eez_ices_combo or eez_nafo_combo does not have inshore fishing area (IFA) = TRUE

  - catch_type (character) and reporting_status (character)
    - **must** exist in the master.catch_type table under the 'name' column
    - **must** exist in the master.reporting_status table under the 'name' column
    - Combinations: 
      - Landings / Reported
      - Landings / Unreported
      - Discards / Unreported
      - Discards / Reported (exists _only_ if input_type = CCAMLR)

  - year (numerical)  
    - **must** exist in the master.time table under the 'year' column.

  - taxon_name (character)
    - **exclude** mammals, amphibians, aquatic plants, sponges, corals, marine worms, etc.
    - **exclude** exclusively freshwater species unless they occur in the Baltic and **include** those that are brackish
    - **must** exist in the master.taxon table under the 'scientific_name' column.
    - **must not** have is_retired = TRUE in the master.taxon table.    
    - **must not** exist in the master.rare_taxon
    - **must** have a distribution in distribution.taxon_distribution
      - **Note:** If a taxon_key exists for a taxon that does not have a distribution, it is fine to use as long as it is present in the distribution.taxon_distribution_substitute table

  - amount (numerical)  
    - **must not** be negative or 0
    - **must** be in metric tons (not kg)

  - input_type (character)  
    - **must** exist in the master.input_type table under the 'name' column.
    - **must** be FAO, National, ICES or NAFO if catch_type = Landings and reporting_status = Reported
    - **must** be Reconstructed if catch_type = Landings / Discards and reporting_status = Unreported
    - ICES corresponds to FAO Area 27
    - NAFO corresponds to FAO Area 21
    - CCAMLR corresponds to FAO Areas 48, 58 and 88

  - [x] All **situational** columns are populated (ie. not null) and are in the correct format (**case-sensitive**)

  - ices_area (character)
    - **must** exist only if FAO Area = 27.
    - **must** exist in the recon.ices_area table under the 'ices_area' column.
    - **must** exist as a proper combo in the geo.eez_ices_combo table
      - **Note** that ices_area = 26 <> ices_area = 26.0 and should be formatted like the former

  - nafo_division (character)
    - **must** exist only if FAO Area = 21.
    - **must** exist in the recon.nafo table under the 'nafo_division' column.
    - **must** exist as a proper combo in the geo.eez_nafo_combo table
      - **Note** that nafo_division = 1 <> ices_area = 1.0 and should be formatted like the former

  - ccamlr_area (character)
    - **must** exist only if FAO Area = 48, 58 or 88.  
    - **must** exist as a proper combo in the geo.eez_ccamlr_combo table

  - [x] All **optional** columns are in the correct format

  - original_country_fishing (character)
    - may denote former fishing entities (ex. USSR, Yugoslavia, Netherlands Antilles, etc.) 
    - may denote re-flagging (including vessels that catch was landed by)

  - eez_sub_area (character)
    - spatial information on EEZs that span across multiple areas (ie. if you want to indicate that catch was specific to 'The Grenadines' for EEZ 'Saint Vincent & the Grenadines')
    - spatial information on the body of water (ex. Levant Sea, North Adriatic, North Tyrrhenian, etc.)

  - subregional_area (character)
    - direction, coordinates, etc. (ex. North, North Coast, 37.3.1a GFCM-22, etc.)

  - province_state (character)
    - constituent islands, provinces, areas etc. (ex. New Jersey, Rio Grande do Norte, Tongatapu, etc.)

  - original_sector (character)  
    - **must** exist in the master.sector_type table under the 'name' column
    - if a sector must be reassigned (particularly due to logic and rules), then add the sector here

  - original_taxon_name (character)
    - original taxa that do not have a taxon key, distribution or is retired
    - **should** be a single taxonomic entity (species, genus, family, etc.) 

  - original_fao_name (character)
    - to match the nomenclature of the reported source (ie. FAO, ICES, National, etc.)
    - **should** only be populated where input_type <> Reconstructed

  - adjustment_factor (numerical)
    - **must** be 0 < x < 1
    - amount / adjustment_factor = **original amount**    

  - gear_type (character)
    - _currently optional, but will eventually be required_
    - _will match the master.gear table_ 

  - forward_carry_rule (character)
    - **should** include only notes specific to what was done for the carry forward (ex. interpolations, proportions, etc.)

  - disaggregation_rule (character)
    - **should** include only notes specific to what was done to dis-aggregate spatial catch (ex. ICES not specified assigned to areas a, b, c, etc.)

  - layer_rule (character)
    - _currently not in use_

  - notes (character)
    - **should** only include important information that cannot go into any other column

  - taxon_notes (character)
    - **should** only include any other taxonomic information that cannot go into the original_taxon_name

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