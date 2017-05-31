# Overview

1. [Schedule Update](#schedule-update)
2. [Create Release](#create-release)
3. [Update](#update)
4. [Notify Others](#notify-others)

# Schedule Update

1. Check the [GMOC Calendar](http://tick.globalnoc.iu.edu/public_tools/cals/public/gmoc/www/month.php?cal[]=Scheduled) for conflicts
1. <a href="mailto:gmoc@grnoc.iu.edu?cc=gpo-infra@geni.net,gpo-sw-dev@geni.net,help@geni.net,gpo-expt-support@geni.net">Email GMOC notifying them that we intend to use our maintenance window</a>
  - Include the GMOC ticket number from the appropriate maintenance event on the GMOC calendar (see above)
  - Include the phrase "please notify GENI-Ops.  This outage affects GENI experimenters, so please also notify experimenter-ops@grnoc.iu.edu." in the email so a notification goes to the response team email list
1. Invoke maintenance mode on the portal to display a message about the upcoming maintenance window

        sudo geni-manage-maintenance --set-alert \
            "The GENI Portal and Clearinghouse will be down for maintenance on Wednesday, September 11, 2016 at 2:00 p.m. UTC"

# Create Release


# Update

1. Set maintenance mode on the portal to prevent users from accessing the portal & clearinghouse during upgrade

        sudo geni-manage-maintenance --set-outage \
            "11-Sep-2015 2:00 p.m. UTC: The GENI Portal is down for scheduled maintenance."
        sudo geni-manage-maintenance --clear-alert

1. Shut down the system to take a clean snapshot

        sudo shutdown -h now

1. Perform any pre-update steps (e.g. OS & similar updates)
1. rsync the files onto production:

        cd <geni-portal>
        # Note: this will generate a "detached head" warning from git. It's ok, it's really what you want.
        git checkout v3.X
        make RSYNC='/usr/bin/rsync --delete --delete-excluded' -f Makefile.sync syncn

        cd <geni-ch>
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
1. Last minute small issues should be made on a
   [hotfix](http://nvie.com/posts/a-successful-git-branching-model/#hotfix-branches) branch.
1. Clear the outage maintenance mode

        sudo geni-manage-maintenance --clear-outage

# Notify Others

1. <a href="mailto:gmoc@grnoc.iu.edu?cc=gpo-infra@geni.net,gpo-sw-dev@geni.net,help@geni.net,gpo-expt-support@geni.net">Email GMOC that maintenance is complete</a>
1. Notify the ORBIT Lab via problems@orbit-lab.org that the portal host
   was rebooted and they should remove cached OpenID nonces on by running
   the following command on their host:

        rm /tmp/mod_auth_openid.db
