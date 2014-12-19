# Important
this page needs to get polished. For the moment I'm just dumping my notes here.

# Essential tools
```
sudo apt-get install build-essential fakeroot devscripts
```

# Get the sources
If you followed the setup guide this will pick the source packages from http://ppa.launchpad.net/cartodb/gis/ubuntu/
```
apt-get source gdal
apt-get source ogr2ogr2-static-bin
```
note you can also pick the sources from their repositories. But debian source packages are meant to let you reproduce a build of a binary package.

# Get the build dependencies
```
sudo apt-get build-dep gdal
sudo apt-get build-dep ogr2ogr2-static-bin
```


# Building and more
## Build
```
cd gdal-1.10.1/
fakeroot debian/rules binary
```

## Create a patch for the package
```
quilt push -a # ensure all patches are applied
quilt new blah_blah
quilt edit filename.c
```

##Update changelog
```
dch -n
```

## Build the modified package
```
fakeroot debian/rules binary
```
or
```
DEB_BUILD_OPTIONS=nostrip,noopt fakeroot debian/rules binary
```

## Make the patch (?)
```
quilt refresh
```

## Remove all patches
```
quilt pop -a
```

## Build the source package
```
debuild -us -uc
```

## Get the differences with the previous source package
debdiff package-blabla.dsc package-blabla.1.dsc > another_debdiff.diff



# Links
- https://wiki.debian.org/DebugPackage
- https://wiki.debian.org/BuildingAPackage
