Below are a list of normalizations the Recon tool uses:

### Warnings (non-blocking):
- Year greater than the max year
- Original taxon name is not null
- Original country fishing is not null
- Original sector is not null
- Catch amount greater than 15e6 for Peru
- Catch amount greater than 5e6 for others
- FAO is 27 and ICES is null
- FAO is 21 and NAFO is null
- Sector is subsistence and Layer is not 1
- Layer is 2 or 3 and sector is not industrial

### Errors (blocks commit):
- Layer is incorrect (determined by EEZ, Fishing Entity, and Taxon)
- Input type is reconstructed and Catch type is reported landings
- Input type is not reconstructed and Catch type not reported landings
- Layer is not 1, 2, or 3
- Catch amount is zero or negative
- Lookup table mismatch
- Missing required field
- Rare taxa should be excluded