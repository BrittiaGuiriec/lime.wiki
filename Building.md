* [[Building-on-Windows]]
* [[Building-on-Mac-OS-X-10.9--Mavericks]]
* [[Building-on-Vagrant]]

### Install required components

- [cmake](http://cmake.org/)
- Some form of build system that cmake can create a build system for (ninja, make, visual studio)
- Git
- Mercurial
- Other required components will be downloaded as needed
- Ideally you should have Go 1.2 installed and some familiarity with writing code in Go. The build system *can* in some instances download and install go if an installation isn't found, it will not however detect that any existing go installation is up to date. At the time of writing this Go version 1.1 is required, but this might be bumped up to a later Go release if new features are used.

### Download the needed repositories

	export GOPATH=$HOME/code/go
	mkdir -p $GOPATH/src
	cd $GOPATH/src
	git clone --recursive https://github.com/limetext/lime.git lime

__IMPORTANT__:
  1. The `src` directory is necessary (as part of the GOPATH, see
     [GOPATH](https://code.google.com/p/go-wiki/wiki/GOPATH)).
  2. Make sure to use `--recursive`, otherwise building fails
     with `undefined: rubex.Regexp`.
  3. If you have your PYTHONPATH environment variable set. Unset it before building.
     ```
     $ unset PYTHONPATH
     ```

### Compile lime

	cd $GOPATH/src/lime/build
	cmake ..  # or use the cmake gui to create a build system suitable for you
	make      # presuming you told cmake to generate makefiles
	make test # To run all tests

Done!

### Common build errors and solutions
#### /xxx/github.com/quarnster/util/text/settings.go:69: method s.onChange is not an expression, must be called
You are building using Go 1.0, please update to the newest Go release.

#### clang: error: argument unused during compilation: '-fno-eliminate-unused-debug-types'
You are using a version of Go < 1.2. Please update to the newest Go release. If you have a proper gcc installed (not just an alias for clang), you can also try setting the environment variable ```CC``` to ```gcc```.

#### ../backend/textmate/language.go:26: undefined: rubex.Regexp
You didn't do a recursive clone or the recursive clone failed. Please ```rm -rf $GOPATH/src/lime``` and start again from the beginning.

# To use termbox frontend

	cd $GOPATH/src/lime/build
	make termbox # again presuming using a makefile based cmake target
	cd ../frontend/termbox
	./termbox

Press Ctrl+Q to exit.

# To use qml frontend

Presuming [qml](https://github.com/niemeyer/qml/#installation) is already installed:

	cd ../frontend/qml
	go run main.go