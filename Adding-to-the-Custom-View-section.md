The [Custom View](http://recon.seaaroundus.org/data_ingest/custom/) section of the site is driven by database views. To add additional entries to the Custom View section, create a new view in the `recon` schema that starts like this: `v_custom_`. Example below:

```sql
CREATE OR REPLACE VIEW recon.v_custom_eez_with_fishing_entity AS
  SELECT
    eez."eez_id" AS "EEZ ID",
    eez."name" AS "EEZ name",
    fishing_entity."fishing_entity_id" AS "Fishing entity ID",
    fishing_entity."name" AS "Fishing entity name"
  FROM master.eez
  LEFT JOIN master.fishing_entity
    ON (eez."is_home_eez_of_fishing_entity_id" = fishing_entity."fishing_entity_id")
  ORDER BY eez."eez_id" ASC;
```

