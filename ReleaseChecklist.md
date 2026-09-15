Goby Release Checklist:

* Merge all relevant pull requests into version branch (e.g. 3.0)
* Check build and unit tests
* Update version, release date (and soversion, if relevant) in `CMakeLists.txt` and `src/python/goby/_version.py`
* Update release notes in release.txt
* Run `goby3/scripts/update_copyright.sh`
* Commit
* Tag with version (e.g. git tag 3.0.1)
* Push with tags (git push && git push --tags)
* Click "Draft a new release" at https://github.com/GobySoft/goby3/releases