There are a couple of dependencies required to build Lime on OS X.

## brew
Homebrew (often referred as just brew to resemble its command) is a package manager for OS X. [This page](https://github.com/mxcl/homebrew/wiki/Installation) details how you can install Homebrew.  Make sure to run 'brew doctor' before installing anything.

## Installing dependencies
We can install all packages with one command (*after brew has been installed and working of course*). 
```
$ brew install pkg-config go mercurial oniguruma python3 qt5
```
This always goes wrong when python3.rb is executed (installing Python3). Maybe downloading the DMG is a better choice. 
for osx 10.6 or later
```
$ curl -O https://www.python.org/ftp/python/3.4.1/python-3.4.1-macosx10.6.dmg
```
for osx 10.5
```
$ curl -O https://www.python.org/ftp/python/3.4.1/python-3.4.1-macosx10.5.dmg
```
Before building you will need to add the python3 and qt5 paths to your PKG_CONFIG_PATH.
```
$ export PKG_CONFIG_PATH=$(brew --prefix python3)/Frameworks/Python.framework/Versions/3.4/lib/pkgconfig:$(brew --prefix qt5)/lib/pkgconfig
````

All external dependencies are now installed.  Continue to the instructions on the [[Building]] page.