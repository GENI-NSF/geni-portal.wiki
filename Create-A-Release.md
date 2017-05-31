# How to create a release

1. Update `geni-portal`, `geni-ch`, and `geni-ar` issues and pull requests so they are appropriately targeted for this milestone and closed
1. Ensure all feature branches are merged to `develop` with all changes described in the `CHANGES.md` file
1. Create a release branch for the new code changes and [name it by version](http://semver.org) (release-2.0, release-2.1, etc.)

        cd <geni-portal>
        git checkout master
        git fetch upstream -p
        git merge --ff-only upstream/master
        git checkout -b release-3.X master
        git push upstream release-3.X

        cd <geni-ch>
        git fetch upstream -p
        git merge --ff-only upstream/develop
        git checkout -b release-2.X develop
        git push upstream release-2.X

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
1. Test the pending changes on the staging system
1. Any required changes should be made to
   the [release branch(es)](http://nvie.com/posts/a-successful-git-branching-model/#release-branches)
   * These changes will be merged into develop later in the process
1. Updates are to be applied only during the weekly maintenance window: Wednesday 10am ET - 12pm ET
1. Tag the release

        cd <geni-portal>
        git checkout master
        git tag -a v3.X -m "Release 3.X" master
        git push upstream --tags

        cd <geni-ch>
        git checkout release-2.X
        git tag -a v2.X -m "Release 2.X"
        git push upstream --tags

1. Merge any fixes made on the release branch back on to `develop`

        cd <geni-ch>
        git checkout develop
        git fetch upstream -p
        git merge --ff-only upstream/develop
        git merge --no-ff release-2.X
        # Fix merge conflicts, if any

1. Merge release branch on to master

        cd <geni-ch>
        git checkout master
        git merge --ff-only upstream/master
        git merge --no-ff release-2.X

1. Delete the release branch

        cd <geni-ch>
        git branch -d release-2.X

1. Push to GitHub

        cd <geni-ch>
        git push upstream master develop
        git push upstream :release-2.X

1. Update GitHub milestones:
  * For each package in the release ([geni-portal](https://github.com/GENI-NSF/geni-portal), [geni-ch](https://github.com/GENI-NSF/geni-ch))
    * Close the current milestone
    * Create a new milestone for the next release
1. Create distribution tar files and build RPMs
  * For each package in the release ([geni-portal](https://github.com/GENI-NSF/geni-portal), [geni-ch](https://github.com/GENI-NSF/geni-ch)):
    * Create a distribution tar file using `make dist`
    * Create both RPM and SRPM packages following instructions in `README-packaging.md`
1. Create a GitHub release, upload the tar file and RPMs
  * For each package in the release ([geni-portal](https://github.com/GENI-NSF/geni-portal), [geni-ch](https://github.com/GENI-NSF/geni-ch)):
    * Create a release (Releases; Draft a new release)
    * Use the current tag
    * Name it "Major.Minor[.Patch]"
    * Paste in the headings bullets from CHANGES.md for this release
    * Upload the tar file (from make dist), the RPMs, and the documentation (from make pdf)
1. Bump the version numbers on the develop branches
  * _Note: Use the standard contribution process by submitting these changes via a pull request on your fork, not a direct push to the GENI-NSF repository_
  * For each package in the release ([geni-portal](https://github.com/GENI-NSF/geni-portal), [geni-ch](https://github.com/GENI-NSF/geni-ch)):
  * Add a new version line to `CHANGES.md`
  * Bump version number in `configure.ac`
  * Bump version number in the RPM spec file (`geni-xyz.spec`)
  * Update `INSTALL-centos.md` to reflect new RPM URL
