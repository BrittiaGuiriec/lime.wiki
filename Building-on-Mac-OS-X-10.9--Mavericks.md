before you can build on mavericks as explained at the [[Building]] page you need to do some additional work. 

See [Issue 140](https://github.com/limetext/lime/issues/140)!

(please help updating this page)

### brew

Brew is a package manager for OS X. [This page](https://github.com/mxcl/homebrew/wiki/Installation) details how you can install Brew.

**go version**

It seems make does not install go on Mac!

	brew install go --devel

This will install go version 1.2rc* (1.2rc5 at the moment this was written)!

### export gopath
	export GOPATH=/<your>/<path>/code/go

back to [[Building]]