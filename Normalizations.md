Below are a list of normalizations the Recon tool uses:

### Warnings (non-blocking):
- Fishing entity matches EEZ (via _is_home_eez_of_fishing_entity_id_) and Layer is 1
- Fishing entity does not match EEZ (via _is_home_eez_of_fishing_entity_id_) and Layer is 2
- Input type is _FAO_ and Catch type is _Unreported_
- Year > 2010

### Errors (blocks commit):
- Input type is _Reconstructed_ and Catch type is _reported landings_
- Input type is _FAO_, _ICES_, _NAFO_, or _CCAMLR_ and Catch type is NOT _reported landings_
- Layer is not 1, 2 or 3
- Year is not in the Year table
- Lookup table mismatch (taxon_key to Taxon table, eez_id to EEZ table, etc)
- Missing required field (fishing_entity, eez, fao_area, layer, sector, catch_type, year, taxon_name, amount, input_type)
