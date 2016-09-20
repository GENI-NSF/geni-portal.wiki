1. Check the [GMOC Calendar](http://tick.globalnoc.iu.edu/public_tools/cals/public/gmoc/www/month.php?cal[]=Scheduled) for conflicts
1. <a href="mailto:gmoc@grnoc.iu.edu?cc=gpo-infra@geni.net,gpo-sw-dev@geni.net,help@geni.net,gpo-expt-support@geni.net">Email GMOC notifying them that we intend to use our maintenance window</a>
  - Include the GMOC ticket number from the appropriate maintenance event on the GMOC calendar (see above)
  - Include the phrase "please notify GENI-Ops.  This outage affects GENI experimenters, so please also notify experimenter-ops@grnoc.iu.edu." in the email so a notification goes to the response team email list
1. Invoke maintenance mode on the portal to display a message about the upcoming maintenance window

        sudo geni-manage-maintenance --set-alert "The GENI Portal and Clearinghouse will be down for maintenance on Wednesday, September 11, 2016 at 2:00 p.m. UTC"

1. Update `geni-portal`, `geni-ch`, and `geni-ar` issues and pull requests so they are appropriately targeted for this milestone and closed
1. Ensure all feature branches are merged to `develop` with all changes described in the `CHANGES.md` file
1. Create a release branch for the new code changes and [name it by version](http://semver.org) (release-2.0, release-2.1, etc.)

        cd <geni-portal>
        git fetch upstream -p
        git merge --ff-only upstream/develop
        git checkout -b release-3.X develop
        git push upstream release-3.X

        cd <geni-ch>
        git fetch upstream -p
        git merge --ff-only upstream/develop
        git checkout -b release-2.X develop
        git push upstream release-2.X

1. Mirror production clearinghouse to the staging clearinghouse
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

  - Test basic portal functions after import
1. Apply release branch to staging clearinghouse
 - sync the 2 release branches to the staging clearinghouse
 - Follow update instructions as on ticket. Any deviations required, note them on the ticket
1. Test the pending changes on the staging system
 - Be sure to test having a new user try to log in to the system
1. When the changes have been successfully tested, they may be deployed
 - Small issues encountered may be fixed immediately:
  - Open a ticket
  - Make changes on the release branch
  - Then push
 - Large issues may require postponing the update: merge any changes on release back on the `develop`, delete the branch, and close the release ticket
1. Updates are to be applied only during the weekly maintenance window: Wednesday 10am ET - 12pm ET
1. Release window starts here...
1. Tag the release

        cd <geni-portal>
        git checkout release-3.X
        git tag -a v3.X -m "Release 3.X"
        git push upstream --tags

        cd <geni-ch>
        git checkout release-2.X
        git tag -a v2.X -m "Release 2.X"
        git push upstream --tags

1. Merge any fixes made on the release branch back on to `develop`

        cd <geni-portal>
        git checkout develop
        git fetch upstream -p
        git merge --ff-only upstream/develop
        git merge --no-ff release-3.X
        # Fix merge conflicts, if any

        cd <geni-ch>
        git checkout develop
        git fetch upstream -p
        git merge --ff-only upstream/develop
        git merge --no-ff release-2.X
        # Fix merge conflicts, if any

1. Merge release branch on to master

        cd <geni-portal>
        git checkout master
        git merge --ff-only upstream/master
        git merge --no-ff release-3.X

        cd <geni-ch>
        git checkout master
        git merge --ff-only upstream/master
        git merge --no-ff release-2.X

1. Delete the release branch

        cd <geni-portal>
        git branch -d release-3.X
        cd <geni-ch>
        git branch -d release-2.X

1. Push to GitHub

        cd <geni-portal>
        git push upstream master develop
        git push upstream :release-3.X

        cd <geni-ch>
        git push upstream master develop
        git push upstream :release-2.X

1. Set maintenance mode on the portal to prevent users from accessing the portal & clearinghouse during upgrade

        sudo geni-manage-maintenance --set-outage "11-Sep-2015 2:00 p.m. UTC: The GENI Portal is down for scheduled maintenance."
        sudo geni-manage-maintenance --clear-alert

1. Shut down the system to take a clean snapshot

        sudo shutdown -h now

1. Perform any pre-update steps (e.g. OS & similar updates)
1. rsync the files onto production:

        cd <proto-ch>
        # Note: this will generate a "detached head" warning from git. It's ok, it's really what you want.
        git checkout v3.X
        make RSYNC='/usr/bin/rsync --delete --delete-excluded' -f Makefile.sync syncn

        cd <chapi>
        # Note: this will generate a "detached head" warning from git. It's ok, it's really what you want.
        git checkout v2.X
        make RSYNC='/usr/bin/rsync --delete --delete-excluded' -f Makefile.sync syncn

1. Apply and install the code

    ```shell
    ~/geni-portal/bin/geni-portal-install
    ~/geni-ch/bin/geni-ch-install
    ```

1. Apply any special changes
 - Specific instructions should be in the CHANGES.md file
1. Check logs for startup errors

    ```shell
    sudo geni-check-errors

    sudo tail /var/log/apache2/portal_error.log
    ```

1. Do basic testing
  - If possible, test a new user registering with the portal
  - Basic Tests
    - Log in
    - View each tab
    - Optional: Edit project membership
    - Create a slice
    - Renew a slice
    - Optional: Edit slice membership
    - Add slice resources to a slice with multiple members
    - Get sliver status
      - Hit 'Get Details'
      - Try to log in to the sliver using the SSH command presented
      - Look at the authorized keys file and the users who have accounts, to ensure it matches slice membership as expected
    - Delete sliver
    - Test external tools:
      - Wireless
      - iRODS
      - GENI Desktop (OpenID)
      - Map on home page
      - Map on slice page
    - Test Omni
      - Download an omni bundle
      - Run `listmyslices`
  - Small issues encountered may be fixed immediately:
    - Open a ticket
    - Make changes on a new hotfix branch (see below)
    - Then push
  - Large issues require rolling back, if possible
    - Revert to snapshot
    - Note issues on release ticket
    - `master` will be out of sync with the production system until we get the right fix
1. Last minute small issues, require a [hotfix](http://nvie.com/posts/a-successful-git-branching-model/#hotfix-branches) branch.
1. Clear the outage maintenance mode

        sudo geni-manage-maintenance --clear-outage

1. <a href="mailto:gmoc@grnoc.iu.edu?cc=gpo-infra@geni.net,gpo-sw-dev@geni.net,help@geni.net,gpo-expt-support@geni.net">Email GMOC that maintenance is complete</a>
1. Notify Rutgers/ORBIT via problems@orbit-lab.org that the portal host rebooted and they should remove cached OpenID nonces on by running the following command on their host:

        rm /tmp/mod_auth_openid.db

1. Update GitHub milestones:
  * For each package in the release ([geni-portal](https://github.com/GENI-NSF/geni-portal), [geni-ch](https://github.com/GENI-NSF/geni-ch), [geni-ar](https://github.com/GENI-NSF/geni-ar))
    * Close the current milestone
    * Create a new milestone for the next release
1. Bump the version numbers on the develop branches
  * _Note: Use the standard contribution process by submitting these changes via a pull request on your fork, not a direct push to the GENI-NSF repository_
  * For each package in the release ([geni-portal](https://github.com/GENI-NSF/geni-portal), [geni-ch](https://github.com/GENI-NSF/geni-ch), [geni-ar](https://github.com/GENI-NSF/geni-ar)):
    * Add a new version line to `CHANGES.md`
    * Bump version number in `configure.ac`
    * Bump version number in the RPM spec file (`geni-xyz.spec`)
1. Create distribution tar files and build RPMs
  * For each package in the release ([geni-portal](https://github.com/GENI-NSF/geni-portal), [geni-ch](https://github.com/GENI-NSF/geni-ch), [geni-ar](https://github.com/GENI-NSF/geni-ar)):
    * Create a distribution tar file using `make dist`
    * Create both RPM and SRPM packages following instructions in `README-packaging.md`
1. Create a GitHub release, upload the tar file and RPMs
  * For each package in the release ([geni-portal](https://github.com/GENI-NSF/geni-portal), [geni-ch](https://github.com/GENI-NSF/geni-ch), [geni-ar](https://github.com/GENI-NSF/geni-ar)):
    * Create a release (Releases; Draft a new release)
    * Use the current tag
    * Name it "Major.Minor[.Patch]"
    * Paste in the headings bullets from CHANGES.md for this release
    * Upload the tar file (from make dist), the RPMs, and the documentation (from make pdf)
1. All developers should update their local git repository:

    ```shell
    cd <geni-portal>
    git checkout master

    # delete the release branch locally
    git branch -d release-2.X

    # get the latest branches
    git fetch upstream -p

    # update master and develop
    git checkout master
    git merge --ff-only upstream/master
    git checkout develop
    git merge --ff-only upstream/develop

    #for each local feature branch in process, update it with the latest from develop
    git checkout tkt-5-checkargs
    git merge develop

    cd <geni-ch>
    git checkout master

    # delete the release branch locally
    git branch -d release-2.X

    # get the latest branches
    git fetch upstream -p

    # update master and develop
    git checkout master
    git merge --ff-only upstream/master
    git checkout develop
    git merge --ff-only upstream/develop

    #for each local feature branch in process, update it with the latest from develop
    git checkout tkt-5-checkargs
    git merge develop
    ```
