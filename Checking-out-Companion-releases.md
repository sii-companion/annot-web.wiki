Releases of Companion now use [semantic versioning](http://semver.org/). Rather than using the master branch on the servers, we should be checking out the latest release from now on.

    su companion
    cd ~/annot-nf
    git fetch --all --tags
    git stash
    git checkout tags/vX.X.X -b vX.X.X
    git stash pop

Later might be worth exploring release candidate / pre-release tags for companion-build / new companion-dev to check out for integration testing.
