There are a couple of dependencies required to build Lime on OS X.

## brew
Homebrew (often referred as just brew to resemble it's command) is a package manager for OS X. [This page](https://github.com/mxcl/homebrew/wiki/Installation) details how you can install Homebrew.  Make sure to run 'brew doctor' before installing anything.

## Installing dependencies
You will need to install the following. 
* [go](http://golang.org/), the language that Lime is written
* [cmake](http://www.cmake.org/).  
* [mercurial](http://mercurial.selenic.com/)

We can install all packages with one command (*after brew has been installed and working of course*).
```
$ brew install go cmake mercurial
```

All external dependencies are now installed.  Continue to the instructions on the [[Building]] page.