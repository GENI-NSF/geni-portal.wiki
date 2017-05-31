# Overview

This page covers the update process. There are also pages for
[testing](https://github.com/GENI-NSF/geni-portal/wiki/Testing) and for
[creating a release](https://github.com/GENI-NSF/geni-portal/wiki/Create-A-Release).

1. [Schedule Update](#schedule-update)
3. [Update](#update)
4. [Notify Others](#notify-others)

# Schedule Update

1. Check the [GMOC Calendar](http://tick.globalnoc.iu.edu/public_tools/cals/public/gmoc/www/month.php?cal[]=Scheduled) for conflicts
1. <a href="mailto:gmoc@grnoc.iu.edu?cc=gpo-infra@geni.net,gpo-sw-dev@geni.net,help@geni.net,gpo-expt-support@geni.net">Email GMOC notifying them that we intend to use our maintenance window</a>
   * Include the GMOC ticket number from the appropriate maintenance event on the GMOC calendar (see above)
   * Include the phrase "please notify GENI-Ops.  This outage affects GENI experimenters, so please also notify experimenter-ops@grnoc.iu.edu." in the email so a notification goes to the response team email list
1. Invoke maintenance mode on the portal to display a message about the upcoming maintenance window

   ```shell
   sudo geni-manage-maintenance --set-alert \
        "The GENI Portal and Clearinghouse will be down for maintenance on Wednesday, September 11, 2016 at 2:00 p.m. UTC"
   ```

# Update

1. Set maintenance mode on the portal to prevent users from accessing the portal & clearinghouse during upgrade

   ```shell
   sudo geni-manage-maintenance --set-outage \
        "31-May-2017 2:00 p.m. UTC: The GENI Portal is down for scheduled maintenance."
   sudo geni-manage-maintenance --clear-alert
   ```

1. Snapshot the host so that it can be rolled back if problems are encountered
1. Perform any pre-update steps (e.g. OS & similar updates)
1. Install the software via RPM

   _N.B. The link in the example below may not be the latest RPM.
   You can find the URL of the latest RPM at_
   https://github.com/GENI-NSF/geni-portal/releases/latest

   ```shell
   sudo yum install -y \
        https://github.com/GENI-NSF/geni-portal/releases/download/v3.24/geni-portal-3.24-1.el7.centos.noarch.rpm
   ```

1. Apply any special changes listed in the
   [CHANGES.md](https://github.com/GENI-NSF/geni-portal/blob/master/CHANGES.md) file
1. Check logs for startup errors

   ```shell
   sudo geni-check-errors
   
   sudo tail /var/log/apache2/portal_error.log
   ```

1. Do basic testing
   * Focus on testing fixes and new features listed in
     [CHANGES.md](https://github.com/GENI-NSF/geni-portal/blob/master/CHANGES.md)
   * Log in
   * View each tab
   * Optional: Edit project membership
   * Create a slice
   * Renew a slice
   * Optional: Edit slice membership
   * Add slice resources to a slice with multiple members
   * Get sliver status
     * Hit 'Get Details'
     * Try to log in to the sliver using the SSH command presented
     * Look at the authorized keys file and the users who have accounts, to ensure it matches slice membership as expected
   * Delete sliver
   * Test external tools:
     * Wireless
     * iRODS
     * GENI Desktop (OpenID)
     * Map on home page
     * Map on slice page
   * Test Omni
     * Download an omni bundle
     * Run `listmyslices`
1. If issues are encountered, roll back to snapshot
1. Clear the outage maintenance mode

   ```shell
   sudo geni-manage-maintenance --clear-outage
   ```

# Notify Others

1. <a href="mailto:gmoc@grnoc.iu.edu?cc=gpo-infra@geni.net,gpo-sw-dev@geni.net,help@geni.net,gpo-expt-support@geni.net">Email GMOC that maintenance is complete</a>
1. Notify the ORBIT Lab via problems@orbit-lab.org that the portal host
   was rebooted and they should remove cached OpenID nonces on by running
   the following command on their host:

        rm /tmp/mod_auth_openid.db
