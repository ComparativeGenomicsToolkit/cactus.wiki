The latest stable release of cactus can always be found at: [https://github.com/ComparativeGenomicsToolkit/cactus/releases](https://github.com/ComparativeGenomicsToolkit/cactus/releases).

### Versioning
Cactus currently does not implement semantic versioning. We do try
to minimize breaking changes but there are no guarantees in place.

We do try to maintain a semantic-like naming scheme for releases (e.g.
the major release after 1.7.0 is 1.8.0).

### Docker
Currently, every commit in a PR or master gets its own docker image on quay.io.  Each release will correspond to a commit, which will be noted in the release notes.  
These live at [https://quay.io/repository/comparative-genomics-toolkit/cactus?tab=tags](https://quay.io/repository/comparative-genomics-toolkit/cactus?tab=tags).

Todo: Tag Docker images with release number

### Before a release
1. Check that all unit and integration tests (both Travis and GitLab) have been ran.
2. Make note of any breaking changes (e.g. deprecated functions, new submodules, additional dependencies, etc)
in the release issue.

### Release process
To cut a new release:  
1. [ ] Create a new release [on Github](https://github.com/ComparativeGenomicsToolkit/cactus/releases/new)
    1. [ ] Look up the next release [number](https://github.com/ComparativeGenomicsToolkit/cactus/releases) 
    2. [ ] Tag it  **vX.Y.Z**
    3. [ ] Title it **Cactus X.Y.Z**
    4. [ ] Mark it as a prerelease
    5. [ ] Publish it (which tags the commit and hopefully kicks off the Docker build on Quay)
2. [ ] Produce a buildable source tarball, containing code for `cactus` and all submodules, and upload it to the release.
    ```
    mkdir source-tarball
    cd source-tarball
    git clone --recursive https://github.com/ComparativeGenomicsToolkit/cactus.git
    cd cactus
    git fetch --tags origin
    LATEST_TAG="$(git describe --tags `git rev-list --tags --max-count=1`)"
    git checkout "${LATEST_TAG}"
    git submodule update --init --recursive
    find submodules -name ".git" -exec rm -Rf "{}" \;
    cd ..
    mv cactus "cactus-${LATEST_TAG}"
    tar -czf "cactus-${LATEST_TAG}.tar.gz" "cactus-${LATEST_TAG}"
    rm -Rf "cactus-${LATEST_TAG}"
    ```         
3. [ ] Build and upload a static Linux binary package (`/bin/` files and python wheels needed to `pip install` cactus) for the release
    ```
    mkdir bin-tarball
    cd bin-tarball
    git clone --recursive https://github.com/ComparativeGenomicsToolkit/cactus.git
    cd cactus
    git fetch --tags origin
    LATEST_TAG="$(git describe --tags `git rev-list --tags --max-count=1`)"
    git checkout "${LATEST_TAG}"
    git submodule update --init --recursive
    #TODO: use `march=nehalem` for building to increase portability!
    make -j $(nproc) static
    rm -rf binary-package
    mkdir binary-package
    cd binary-package
    virtualenv -p python3.6 venv
    deactivate
    . venv/bin/activate
    mkdir wheels
    cd wheels
    pip3 install -U pip && pip3 wheel ../..
    cd ..
    deactivate
    rm -rf venv
    cp -r ../bin ../src ../examples .
    cp ../*.md ../*.py ../*.txt .
    # TODO: needed for `pip install`, would be nice to clean:
    mkdir submodules; cp -r ../submodules/sonLib submodules/; cp -r ../.git .
    strip -d bin/* 2> /dev/null
    cd ..
    mv binary-package "cactus-bin-${LATEST_TAG}"
    tar -czf "cactus-bin-${LATEST_TAG}.tar.gz" "cactus-bin-${LATEST_TAG}"
    rm -Rf "cactus-bin-${LATEST_TAG}"
    ```
    Update the release notes with a description of how to install the binary package. (TODO: it would probably helpful to include a file with these instructions in the release.)
    ```
    tar -xzf "cactus-bin-${LATEST_TAG}.tar.gz"
    cd "cactus-bin-${LATEST_TAG}"
    virtualenv -p python3.6 venv
    . venv/bin/activate
    pip install -U setuptools pip
    pip install -U -r ./toil-requirement.txt -f ./wheels
    pip install -U . -f ./wheels
    export PATH=$(pwd)/bin:$PATH
    # test:
    cactus ./js ./examples/evolverMammals.txt ./evolverMammals.hal --realTimeLogging
    ```
4. [ ] In the new release describe:
    1. [ ] Any breaking changes (e.g. a change in HAL format)
    2. [ ] Any new dependencies.
    3. [ ] Any updated or new submodules
    It may help to consult the log of commits since the last release.
8. [ ] Edit the release and mark it as no longer a pre-release, to make it the latest stable release.

### References
* [Information on tag finding with Git](https://stackoverflow.com/a/22857288)
* Most of this page shamelessly copied from [vg](https://github.com/vgteam/vg/wiki/Releases)