Goby Release Checklist:

* Merge all relevant pull requests into version branch (e.g. 3.0)
* Check build and unit tests
* Update version, release date (and soversion, if relevant) in `CMakeLists.txt`
* Update release notes in release.txt
* Commit and push updated version, etc.
* Click "Draft a new release" at https://github.com/GobySoft/goby3/releases
* Grab the source tarball for the release using `git archive`:

        TAG=3.0.0_alpha3
        RELEASE=$(echo $TAG | sed 's/_/~/')
        git archive --prefix=goby3-$RELEASE/ -o goby3-$RELEASE.tar.gz $TAG

* Build the Debian source package
       
        mv goby3-$RELEASE.tar.gz ~/deb/src/goby3_$RELEASE.orig.tar.gz
        cd ~/deb/src
        tar xfz goby3_$RELEASE.orig.tar.gz 
        cd goby3-$RELEASE
        git clone https://github.com/GobySoft/goby-debian.git -b 3.0 debian
        cd debian
        dch -i
        # edit release notes for one of the Ubuntu LTS releases
        debuild -S -sa
        
* Edit changelog for the other Ubuntu LTS releases
     
        emacs changelog 
        # change release name and release distro
        debuild -S -sd

* Upload to PPA

        dput ppa:goby-dev/ppa goby3_*.changes