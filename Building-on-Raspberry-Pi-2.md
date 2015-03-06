Many people installing on the RPi2 are new to Linux, and might have gotten here from a search so a little background: The Pi has an ARM processor. So most software made for other CPUs has to be recompiled from source.
This Guide is an attempt to recompile Lime for the ARM on the Pi (ARM7)

##What's on the Pi
1. Python 2 and 3 (But you will need 3.4, that is why you see it installed below)
1. A GUI. If not already on the GUI log in with `startx`.
1. A text editor.
1. A WebKit based web browser (apparently outdated) I recommend installing Chromium
1. A Terminal (UXTerm - 100 times better than Windows' command line)

##Prerequisites:
- C compiler (pre-installed, but check)
- GIT (pre-installed, but check)

**Checking for C** Type ``gcc -v`` into terminal. If you get ``gcc: command not found`` you need to install C: ``sudo apt-get install gcc libc6-dev``

**Checking for Git** type ``git`` into terminal. Again, if you get a not found error, install it: ``apt-get install git``.

##Steps Overview:

- Compile and install the Go language. 
- Compile and install Python.
- Compile and Install Lime.

##Installing GO
```
cd ~/
git clone https://go.googlesource.com/go
cd go
git checkout go1.4.1
cd src
sudo ./all.bash
```
That last command will take about an hour. RPi2 seems to loose its' Ethernet connection when it sleeps, so stick around.

[GO Source install reference](https://golang.org/doc/install/source)


## Installing Python 3.4

This is where I am. Having some issues with some missing dependencies it appears.

[Check out this thread on github.com/limetext/support/issues/](https://github.com/limetext/support/issues/1#issuecomment-77384697)

...to be continued
