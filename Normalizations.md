Recon data upload [template](https://github.com/SeaAroundUs/recon-verification/blob/master/reconstruction_verification/static/template.xlsx) allow users to upload catch data in the more flexible text format for most data fields (taxon name, fishing entity name, etc.) to the raw_catch table. But for down-line processes, the associated IDs columns in the raw_catch table need to be assigned the primary key values corresponding to each of the input text fields. The primary key lookup and assignment process is what's referred to as normalization in recon-verification. A more theoretical review of database normalization is also available [here](https://en.wikipedia.org/wiki/Database_normalization)

Below are a list of normalizations the Recon tool uses and the views that power these checks:

### Warnings (non-blocking):
- Year greater than the max year
    - `v_raw_catch_year_max`, `v_catch_year_max`
- Original taxon name is not null
    - `v_raw_catch_original_taxon_not_null`, `v_catch_original_taxon_not_null`
- Original country fishing is not null
    - `v_raw_catch_original_country_fishing_not_null`, `v_catch_original_country_fishing_not_null`
- Original sector is not null
    - `v_raw_catch_original_sector_not_null`, `v_catch_original_sector_not_null`
- Catch amount greater than 15e6 for Peru
    - `v_raw_catch_peru_catch_amount_greater_than_threshold`, `v_catch_peru_catch_amount_greater_than_threshold`
- Catch amount greater than 5e6 for others
    - `v_raw_catch_amount_greater_than_threshold`, `v_catch_amount_greater_than_threshold`
- FAO is 27 and ICES is null
    - `v_raw_catch_fao_27_ices_null`, `v_catch_fao_27_ices_null`
- FAO is 21 and NAFO is null
    - `v_raw_catch_fao_21_nafo_null`, `v_catch_fao_21_nafo_null`
- Sector is subsistence and Layer is not 1
    - `v_raw_catch_subsistence_and_layer_not_1`, `v_catch_subsistence_and_layer_not_1`
- Layer is 2 or 3 and sector is not industrial
    - `v_raw_catch_layer_2_or_3_and_sector_not_industrial`, `v_catch_layer_2_or_3_and_sector_not_industrial`

### Errors (blocks commit):
- Layer is incorrect (determined by EEZ, Fishing Entity, and Taxon)
    - `v_raw_catch_fishing_entity_and_eez_not_aligned`, `v_catch_fishing_entity_and_eez_not_aligned`
- Input type is reconstructed and Reporting Status is reported
    - `v_raw_catch_input_reconstructed_reporting_status_reported`, `v_catch_input_reconstructed_reporting_status_reported`
- Input type is not reconstructed and Reporting Status not reported
    - `v_raw_catch_input_not_reconstructed_reporting_staus_unreported`, `v_catch_input_not_reconstructed_reporting_status_unreported`
- Layer is not 1, 2, or 3
    - `v_raw_catch_layer_not_in_range`, `v_catch_layer_not_in_range`
- Catch amount is zero or negative
    - `v_raw_catch_amount_zero_or_negative`, `v_catch_amount_zero_or_negative`
- Lookup table mismatch
    - `v_raw_catch_lookup_mismatch`, (no equivalent for `catch`)
- Missing required field
    - `v_raw_catch_missing_required_field`, (no equivalent for `catch`)
- Rare taxa should be excluded
    - `v_raw_catch_taxa_is_rare`, `v_catch_taxa_is_rare`