* [[Building-on-Windows]]
* [[Building-on-Mac-OS-X-10.9--Mavericks]]

### Install required components

- [cmake](http://cmake.org/)
- Some form of build system that cmake can create a build system for (ninja, make, visual studio)
- Git
- Mercurial
- Other required components will be downloaded as needed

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

### Compile lime

	cd code/go/src/lime/build
	cmake ..  # or use the cmake gui to create a build system suitable for you
	make      # presuming you told cmake to generate makefiles
	make test # To run all tests

Done!

# To use termbox frontend

	cd code/go/src/lime/build
	make termbox # again presuming using a makefile based cmake target
	cd ../frontend/termbox
	./termbox

Press Ctrl+Q to exit.

# To use qml frontend

Presuming [qml](https://github.com/niemeyer/qml/#installation) is already installed:

	cd ../frontend/qml
	go run main.go