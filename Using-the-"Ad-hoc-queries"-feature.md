## Ad hoc queries

[TODO IMAGE]

This section is meant to allow users to run SQL queries to update and delete rows in a controlled, recorded manner. Ad hoc queries are not meant for `SELECT` queries, please use the [Custom views](http://recon.seaaroundus.org/data_ingest/custom/) feature for this.

### Adding a new query
New queries are stored in the database. You can use the link found under the page header [TODO IMAGE] or navigate to the [Queries](http://localhost:8000/admin/catch/adhocquery/) section of the "Lookup tables" tool.

[TODO IMAGE]

The form for a new query has fields for the query itself, a notes field intended for a plain text description of the query (and any other pertinent information), and an "active" checkbox. 

_NOTE: instead of deleting old queries, please uncheck the "active" checkbox instead so historical data can be tracked._

_ANOTHER NOTE: the form does not check the syntax or validity of the query. The responsibility for this is on the author and the reviewer of the query._

### Approving a query
A query must be "approved" by a superuser before it can be run by any user.

To approve a query: the superuser navigates to the appropriate query page, reviews the query for syntax and appropriate usage, and presses the "Approve query" button.

[TODO IMAGE]

### Authorizing a query for use
Once a query is approved for use it can be run by any superuser. Normal users can be authorized to run a query by a superuser.

To authorize a query for user by a specific user: the superuser navigates to the appropriate query page, selects the user he or she wishes to authorize from the dropdown, and presses the "Authorize user" button.

### Running a query
TODO