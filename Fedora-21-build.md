## Prerequisites

Use go from the latest source: [https://golang.org/doc/install](https://golang.org/doc/install)

1. mkdir limetext
1. cd limetext
1. wget https://storage.googleapis.com/golang/go1.4.1.src.tar.gz
1. cd go/src
1. bash build.bash
1. cd ..
1. sh setup.sh

## Quick Script for Fedora21


`#!/bin/sh`

`sudo yum install oniguruma-devel`

`#sudo yum install qt5-qtquick1-devel`

`export GOROOT=$PWD/go`

`export PATH=$GOROOT/bin:$PATH`

`export GOPATH=$PWD`

`go get -u github.com/nsf/termbox-go`

`go get -u github.com/limetext/rubex`

`go get -u github.com/limetext/lime/backend`

`go get -u github.com/limetext/lime/frontend/termbox`

`#go get -u github.com/limetext/lime/frontend/qml`

`cd $GOPATH/src/github.com/limetext/lime`

`git submodule update --init`

`cd $GOPATH/src/github.com/limetext/lime/frontend/termbox`

`go build main.go`

`#`

`# Assime you can make a link to this from /usr/bin`

`#`

`./main`

`#cd $GOPATH/src/github.com/limetext/lime/frontend/qml`

`#go build`

