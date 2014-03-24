There are a couple of dependencies required to build Lime on OS X.

## brew
Homebrew (often referred as just brew to resemble its command) is a package manager for OS X. [This page](https://github.com/mxcl/homebrew/wiki/Installation) details how you can install Homebrew.  Make sure to run 'brew doctor' before installing anything.

## Installing dependencies
We can install all packages with one command (*after brew has been installed and working of course*). 
```
$ brew install go mercurial oniguruma https://raw.githubusercontent.com/Homebrew/homebrew/fedb343ec37249200232766bf7c9c57ce865b751/Library/Formula/python3.rb
```

Before building you will need to add the python3 path to your PKG_CONFIG_PATH.
```
$ export PKG_CONFIG_PATH=$(brew --prefix python3)/Frameworks/Python.framework/Versions/3.3/lib/pkgconfig
````

All external dependencies are now installed.  Continue to the instructions on the [[Building]] page.