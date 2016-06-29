### Frequently Asked Questions

**Q** If I upload the same data twice, will it overwrite the rows or append them?

**A** Every row of each uploaded file is _always appended_ to the `raw_catch` table. If you wish to re-upload a set of data as an update delete the old data from `raw_catch` before re-uploading the file.

**Q** What is the difference between the qa1.recon.seaaroundus.org and recon.seaaroundus.org sites?

**A** The url with qa1 prefix is configured to access the QA integration database. It is purely for testing and experimentation only. Any data files uploaded to the qa1.recon site will not be made available to the Merlin or web database databases. In contrast, the recon.seaaroundus.org site will be considered permanent and will eventually be shared with the Merlin and web databases. This also applied equally to taxon extent uploads as well as any changes made via the lookup tables on each site.

**Q** If no updates and data uploads to the qa1.recon.seaaroundus.org site will be made on a consistent basis, if I want to experiment with real production data in the qa1.recon environment, is there way I can pull the data from the production integration db down to populate the QA integration database to run my experiments?

**A** Well, yes in fact! There's a jenkins build that provided to do exactly this. Enter this url into your browser:
```
http://tools.seaaroundus.org/job/sau-prod-integration-sync-to-qa-db/
```
Then just click the 'Build Now' button on that build page. Wait till the build completes before running your experiments in the QA environment. This build does take some minutes to deliver and prep all the data between the 2 environments.

**Q** When pulling up raw_catch data for viewing/tweaking, if I use the source_file_id value of 1, I always end up with a large number of records to handle? Why?

**A** Back when we started the process to move recon from its early stage to be production ready, we needed to seed the integration database with a baseline dataset. And since at that point, V41 was the latest dataset, we loaded the integration db with the entire V41 dataset. But, since recon was not in a state that would allow us to load this data effectively, we opted to load this data via a backdoor method. We created scripts to transfer V41 data from Merlin input tables to the integration db and insert that data directly into the recon.raw_catch table in the integration db. Of course, we needed to come up with source_file_id for this data load operation. A single source_file_id record was created and assigned the value 1. Over the next 2 releases, some of that initial V41 data were extracted, adjusted and re-uploaded under different source_file_id because by then we have the recon's upload GUI working as expected. But, all those fixes still cover only a relative smaller subset of the original V41 dataset. So, the bulk of the V41 data is still assigned to source_file_id 1.
