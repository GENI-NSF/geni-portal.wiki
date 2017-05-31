# Mirroring the database

1. Export the database from the production server:

   ```shell
   pg_dump --clean -U portal -h localhost portal > prod-pre-2.X-dump.sql
   ```

1. Copy the database dump to the staging server
1. (_Is this still necessary?_) Modify the DB dump to ensure all
   UTF8 characters (the `idp_account_request` table has non utf8 characters):

   ```shell
   iconv -f iso8859-1 -t utf-8 < prod-pre-2.X-dump.sql > prod-pre-2.X-dump-utf-8.sql
   ```

1. Import the database dump into the staging database

   ```shell
   import_database.py --dump_file prod-pre-2.X-dump-utf-8.sql \
       --old_hostname ch.geni.net --new_hostname ch.staging.geni.net \
       --old_authority ch.geni.net --new_authority ch.staging.geni.net
   ```

1. Update the iRODS server URL to use the test server, using `psql` on the staging server:

   ```sql
   update service_registry
       set service_url = 'https://geni-gimi.renci.org:8443/irods-rest-test/rest'
       where service_url = 'https://geni-gimi.renci.org:8443/irods-rest-0.0.1-SNAPSHOT/rest';
   ```

1. Load the staging/dev CA cert

   ```shell
   cd geni-portal/bin
   psql -U portal -h localhost -f add-dev-signer.sql portal
   ```

1. Test basic portal functions after import, and before software update
1. Apply any pre-update steps (OS updates, dependency updates)
1. Apply release branch to staging clearinghouse

   ```shell
   cd <geni-portal>
   bin/geni-portal-install
   ```
1. Follow any post-update instructions in the CHANGES.md files