# Data migration

In order to create a portal-only database export from a combined database
generate a list of tables with `-t` flags to use with `pg_dump`:

````
find . -name 'schema.sql' -exec grep -i '^create table' {} \; | \
    sed -e 's/CREATE TABLE/  -t/gI' | sed -e 's/($/\\/g'
````

Then run `pg_dump` with that list of tables, something like this:

````
pg_dump --clean -U portal -h localhost portal -f portal-db-dump.sql \
    -t km_asserted_attribute \
    -t km_email_confirm \
    -t schema_version \
    -t rspec \
    -t last_seen \
    -t speaks_for \
    -t lead_request \
    -t user_preferences
````


Then do the same for the clearinghouse database, running the find
command in the `geni-ch` directory instead of the `geni-portal`
directory. (See https://github.com/GENI-NSF/geni-ch/wiki/Data-Migration)
