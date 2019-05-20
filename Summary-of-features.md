The DbShare system is a web server for sharing tabular data sets.

# Database features

* The data is organized in tables in databases.
* The underlying database engine is Sqlite3.
* A user may create any number of databases, as long as the total size in bytes is below the quota set for the user.
* The name of a database must be unique among all databases on the web server.
* A user may set a database as `private` (the default) or `public`.
* A database may be set as `read-write` or `read-only`.
* The databases are independent of each other.
* It is possible to make SQL queries of the data in a database.
* It is possible to create a SQL view of a query; this is essentially a hard-coded query that can be used in other queries as if it were a table.
* Databases can be cloned and deleted very easily.
* A database can be downloaded as an Sqlite3 file.
* A table can be download or accessed as CSV or JSON.
* Scripts on other web sites can use the DbShare system as the source of data.

# API features

* A user can create an API key to be used as authentication for scripts interacting with DbShare.
* All operations allowed by the web browser interface can also be done via API calls (some operations have not yet been implemented).

# Visualization features

* A visualization of the data in table or view columns can be created using Vega or Vega-Lite specifications.
* There are visualization templates which simplify the process.
* A template is a pre-packaged visualization which only needs information on which columns in a table or view to map to which variables in the template.
* Templates can be created by any user and set to `public` for sharing.