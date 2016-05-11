# Bioconductor release cycle: Post release maintenance

_This is just a sketch for now_

Whenever Bioconductor puts out a new release, the following tasks need to be done for this package:

## Bioc release version
1. Create new `bioc-svn/release-3.X` branch, e.g. `git branch -c bioc-svn/release-3.3`.
2. Synchronize GitHub `bioc-svn/release-3.X` branch with the Bioc release SVN repository, i.e. `COMMAND?`
3. Update NEWS to mention the new Bioconductor versions.
4. Tag the commit with the bumped package version, e.g. `git tag 1.32.0`.
4. Push to GitHub.
5. Commit to Bioc release SVN repository.


## Bioc devel version
1. Synchronize GitHub `master` branch with the Bioc devel SVN repository, i.e. `COMMAND?`
2. Merge `master` into `develop` branch, i.e. `git merge master develop`.
3. In `develop`, update NEWS to mention the new Bioconductor versions.
4. Tag the commit with the bumped package version, e.g. `git tag 1.33.0`.
5. Push to GitHub.
6. Merge `develop` into `master`.
7. Commit to Bioc devel SVN repository.
