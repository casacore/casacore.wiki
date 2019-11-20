# Release procedure

* First check if all issues are solved for this release. If not fix or assign them to next release.
* Update version number in `CMakeLists.txt` in the root
* If ABI changed (it probably did if you incremented the minor version), increment `PROJECT_SOVERSION` by 1 in `CMakeLists.txt`. See https://github.com/casacore/casacore/issues/969
* Update `CHANGES` file in project root with a small summary of the most important changes in this release. Optionally with issues ID. Good idea to keep discussions related to the issue on the issue page.
* If everything is OK, draft a new release: https://github.com/casacore/casacore/releases/new
* Use the format v2.0.0
* Download the tarball, make sure that everything works properly.
* Announce the release! Let people know we have a new release.