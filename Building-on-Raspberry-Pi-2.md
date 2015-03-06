
``See https://github.com/limetext/support/issues/1 for some discussion.``

##What's on the Pi
1. Python 2 and 3 (You will need 3.4)
1. A GUI. 
1. A text editor.
1. A WebKit based web browser (apparently outdated) I recommend installing Chromium
1. A Terminal (UXTerm - 100 times better than Windows' command line)

##Prerequisites:
- C compiler (preinstalled, but check)
- GIT (preinstalled, but check)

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
cd go/src
sudo ./all.bash ```
https://golang.org/doc/install/source


## Installing Python 3.4

