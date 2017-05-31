# Testing
1. [Optional] Mirror production clearinghouse to the staging clearinghouse
  - Shut down staging
  - Snapshot staging
  - Bring system back up
  - Copy DB
    * Export the database from the production server:

        ```shell
        pg_dump --clean -U portal -h localhost portal > prod-pre-2.X-dump.sql
        ```

    * Copy the database dump to the staging server
    * Modify the DB dump to ensure all UTF8 characters (the `idp_account_request` table has non utf8 characters):

        ```shell
        iconv -f iso8859-1 -t utf-8 < prod-pre-2.X-dump.sql > prod-pre-2.X-dump-utf-8.sql
        ```

    * Import the database dump into the staging database:

        ```shell
        import_database.py --dump_file prod-pre-2.X-dump-utf-8.sql \
            --old_hostname ch.geni.net --new_hostname ch.staging.geni.net \
            --old_authority ch.geni.net --new_authority ch.staging.geni.net
        ```

    * Update the iRODS server URL to use the test server, using `psql` on the staging server:

        ```sql
        update service_registry
          set service_url = 'https://geni-gimi.renci.org:8443/irods-rest-test/rest'
          where service_url = 'https://geni-gimi.renci.org:8443/irods-rest-0.0.1-SNAPSHOT/rest';
        ```

    * Load the GPO lab CA cert

        ```shell
        cd proto-ch/bin
        psql -U portal -h localhost -f add-dev-signer.sql portal
        ```

   * Test basic portal functions after import
1. Apply release branch to staging clearinghouse
   * rsync the release branches to the staging host(s)
   * Follow any update instructions in the CHANGES.md files.
