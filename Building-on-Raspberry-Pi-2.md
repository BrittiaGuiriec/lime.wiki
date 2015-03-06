
``See https://github.com/limetext/support/issues/1 for some discussion.``

##What's on the Pi
1. Python 2 and 3
1. A GUI (It's not UBUNTU or iOS but not totally unfamiliar)
1. a text editor
1. A WebKit based web browser (apparently outdated)
1. A Terminal (UXTerm - 100 times better than Windows' command line)

##Basic Steps:

- Compile and install the Go language. 
- Compile and install Python.
- Compile and Install Lime

##What you need:
- C compiler
- GIT
Raspbian comes with C and GIT preinstalled. 
But check. For C type this from the command prompt(terminal): ``gcc -v``. If you get `gcc: command not found`` you need to install C: ``sudo apt-get install gcc libc6-dev``
For Git type this from the command prompt(terminal): ``git``. Again, if you get a not found error, install it: ``apt-get install git``.
