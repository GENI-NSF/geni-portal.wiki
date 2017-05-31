# How to create a release

1. Update [issues](https://github.com/GENI-NSF/geni-portal/issues) and
   [pull requests](https://github.com/GENI-NSF/geni-portal/pulls) so they are appropriately
   targeted for this milestone and closed
1. Ensure all changes are described in the
   [CHANGES.md](https://github.com/GENI-NSF/geni-portal/blob/master/CHANGES.md) file
1. [Test the pending changes on a staging system](https://github.com/GENI-NSF/geni-portal/wiki/Testing)
1. Tag the release using [semantic versioning](http://semver.org)

       ```shell
       cd <geni-portal>
       git checkout master
       git tag -a v3.X -m "Release 3.X" master
       git push upstream --tags
       ```

1. Update GitHub [milestones](https://github.com/GENI-NSF/geni-portal/milestones)
   * Close the current milestone
   * Create a new milestone for the next release
1. Create distribution tar files and build RPMs
   * Create a distribution tar file using `make dist`
   * Create both RPM and SRPM packages following instructions in
     [README-packaging.md](https://github.com/GENI-NSF/geni-portal/blob/master/README-packaging.md)
1. Create a GitHub release, upload the tar file and RPMs
   * [Create a release](https://github.com/GENI-NSF/geni-portal/releases/new) (Releases; Draft a new release)
   * Use the current tag
   * Name it "Major.Minor[.Patch]"
   * Paste in the headings bullets from CHANGES.md for this release
   * Upload the tar file (from `make dist`), the RPMs, and the documentation (from `make pdf`)
1. Bump the version numbers on the develop branches
   * _Note: Use the standard contribution process by submitting these changes via a pull request on your fork, not a direct push to the GENI-NSF repository_
   * Add a new version line to `CHANGES.md`
   * Bump version number in `configure.ac`
   * Bump version number in the RPM spec file (`geni-xyz.spec`)
   * Update `INSTALL-centos.md` to reflect new RPM URL
