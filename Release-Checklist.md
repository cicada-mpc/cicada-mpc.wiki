* Set `cicada.__version__` to the correct release version number "X.Y.Z" in `cicada/__init__.py`, using semantic versioning.
* Update `docs/release-notes.rst`.
* Run `python regression.py` to ensure all tests pass.
* Run `make clean; make html` in the `docs` directory to ensure all documentation is up-to-date.
* Update the classifiers and description in `setup.py`.
* Commit the release changes with commit message "Cicada version X.Y.Z".
* Push the release commit.
* Tag the release commit with `git tag -a vX.Y.Z -m "Cicada version X.Y.Z"`
* Push the release tag with `git push origin vX.Y.Z`
* Add release notes in github.
* Build the new source release: `python setup.py sdist`
* Upload the source release to PyPi: `python -m twine upload --repository pypi dist/cicada-X.Y.Z.tar.gz`
* Bump `cicada.__version__` to a new development version number "X.Y.Z-dev".
* Remove any features that were deprecated in the new release.
* Post details to Zulip.