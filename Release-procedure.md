# Release procedure

* First check if all issues are solved for this release. If not fix or assign them to next release.
* Update version number in `CMakeLists.txt` in the root
* If ABI changed (it probably did if you incremented the minor version), increment `PROJECT_SOVERSION` by 1 in `CMakeLists.txt`. See https://github.com/casacore/casacore/issues/969
* Update `CHANGES` file in project root with a small summary of the most important changes in this release. Optionally with issues ID. Good idea to keep discussions related to the issue on the issue page.
* If everything is OK, draft a new release: https://github.com/casacore/casacore/releases/new
* Use the format v2.0.0
* Download the tarball, make sure that everything works properly.
* Announce the release! Let people know we have a new release.

## Update python-casacore

Part of this procedure could go to continuous integration / Github Actions, but it hasn't been done yet.

After the casacore release:

* If they are not built automatically, build the docker images `py*.docker` by running `docker/make_images.sh` in the casacore repository.
* Update the version of python-casacore in its file `casacore/__init__.py`.
* Build the docker images `py*binary_wheel.docker` in the python-casacore repository, under `.github/workflows`
* Extract the binary wheels from those docker images, upload them to pypi, e.g. using `twine`.
* Download the wheel artefact from the OS X github actions job, and upload it to pypi.
* Tag a python-casacore release.
* Make a source release from the tagged python-casacore version with `python setup.py sdist` and upload it pypi.