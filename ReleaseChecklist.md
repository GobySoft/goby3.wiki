Goby Release Checklist:

* Merge all relevant pull requests into version branch (e.g. 3.0)
* Check build and unit tests
* Update version, release date (and soversion, if relevant) in `CMakeLists.txt`
* Update release notes in release.txt
* Run `goby3/scripts/update_copyright.sh`
* Commit
* Tag with version (e.g. git tag 3.0.1)
* Push with tags (git push && git push --tags)
* Click "Draft a new release" at https://github.com/GobySoft/goby3/releases

(optionally for PPA, after CircleCI finishes)

 * Fetch source from packages.gobysoft.org:

        cd ~/deb/src
        apt-get source goby3

 * Build the Debian source package	
       	
        cd goby3-3.0.1
        cd debian	
        # edit release notes for one of the Ubuntu LTS releases	
        emacs changelog
        debuild -S -sa	

 * Edit changelog for the other Ubuntu LTS releases	

        emacs changelog 	
        # change release name and release distro	
        debuild -S -sd	

 * Upload to PPA	

         dput ppa:goby-dev/ppa goby3_*.changes	
