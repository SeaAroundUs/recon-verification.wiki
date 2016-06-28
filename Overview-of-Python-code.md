Here is a brief file-by-file breakdown of what each file in the project does:

### Catch module:
- `catch/migrations/__init__.py`: placeholder file, do not touch

- `catch/templates/home.html`: template for the home page, http://recon.seaaroundus.org/

- `catch/__init__.py`: placeholder file, do not touch

- `catch/admin.py`: configuration for the Lookup Tables section, http://recon.seaaroundus.org/admin/

- `catch/logging.py`: used to record table edits made in the Lookup Tables section

- `catch/models.py`: models representing tables in the database

- `catch/urls.py`: homepage url pattern

- `catch/views.py`: homepage view 


### Data ingest module
- `data_ingest/migrations/__init__.py`: placeholder file, do not touch

- `data_ingest/template/browse_upload.html`: template for Browse & Upload page, http://recon.seaaroundus.org/data_ingest/browse-upload/

- `data_ingest/template/custom.html`: template for the Custom Views page, http://recon.seaaroundus.org/data_ingest/custom/

- `data_ingest/template/edit_normalize.html`: template for the Edit & Normalize page (the page with the javascript editor for data)

- `data_ingest/template/health.html`: template for the Health reports page, recon.seaaroundus.org/data_ingest/health/

- `data_ingest/__init__.py`: placeholder file, do not touch

- `data_ingest/custom.py`: logic to drive the Custom Views page

- `data_ingest/forms.py`: file upload form, used for uploading spreadsheets

- `data_ingest/ingest.py`: most of the logic to drive committing, normalization, and error checking lives here

- `data_ingest/models.py`: models representing the file upload and raw_catch tables, all other models are in `catch/models.py`

- `data_ingest/urls.py`: url patterns for all the main pages of the side

- `data_ingest/util.py`: helper classes for a number of random pieces of logic

- `data_ingest/views.py`: views that handle exposing business logic to the templates via url patterns found in `data_ingest/urls.py`

- `data_ingest/warning_error.py`: models representing all the database views that drive the error and warning logic


### Distribution module
- `distribution/templates/distribution.html`: template for the distribution page

- `distribution/__init__.py`: placeholder file, do not touch

- `distribution/aquamaps.py`: contains get_map(genus, species) which returns an html fragment consisting of a linked image of the aquamaps distribution of the given genus and species.

- `distribution/urls.py`: routes distribution urls

- `distribution/views.py`: contains view logic for distribution page

### Reconstruction verification module
- `reconstruction_verification/static/css`: css for the front end pages

- `reconstruction_verification/static/js`: vendor and project javascript for the front end

- `reconstruction_verification/templates/_includes/nav_bar.html`: template for the nav bar used on every page

- `reconstruction_verification/templates/_layouts/base.html`: base template all other templates are added to. the head tag used for every html file is in here

- `reconstruction_verification/__init__.py`: placeholder file, do not touch

- `reconstruction_verification/local_settings.py`: this file is where sensitive pieces of configuration belong. this file should NEVER be commit to git and is in the `.gitignore` file. Repeat **DO NOT** ever commit this to source control.

- `reconstruction_verification/local_settings_template.py`: template to create the `reconstruction_verification/local_settings.py` file. Copy and rename to `reconstruction_verification/local_settings.py` as part of a deploy or when running locally

- `reconstruction_verification/settings.py`: global settings for the app. **DO NOT** put any sensitive information in here like database connection info, secret keys, etc

- `reconstruction_verification/urls.py`: base url patterns file that uses all the other `urls.py` file

- `reconstruction_verification/wsgi.py`: WSGI settings, used by the web server to run the application

