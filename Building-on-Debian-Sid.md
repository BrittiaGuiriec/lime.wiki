**Note:** I was not able to make it working with go 1.3 from debian package or go1.3.linux-amd64.tar.gz.

Installation of backend and termbox frontend:
```
export LIMETEXT_DIRECTORY=$HOME/limetext
mkdir $LIMETEXT_DIRECTORY
cd $LIMETEXT_DIRECTORY
wget http://golang.org/dl/go1.2.2.linux-amd64.tar.gz
tar xf http://golang.org/dl/go1.2.2.linux-amd64.tar.gz
echo "export GOROOT=$LIMETEXT_DIRECTORY/go" >> ~/.bashrc
echo "export GOPATH=$LIMETEXT_DIRECTORY" >> ~/.bashrc
echo "export PATH=\$GOPATH/bin:\$GOROOT/bin:\$PATH" >> ~/.bashrc
sudo apt-get install libonig-dev python3.4-dev
go get github.com/limetext/lime/backend
go get github.com/limetext/lime/frontend/termbox // it will fail, so apply https://gist.github.com/2d1e4c652b12e53b0f8c.git
cd $LIMETEXT_DIRECTORY/src/github.com/limetext/gopy
wget https://gist.github.com/damienrg/2d1e4c652b12e53b0f8c/raw/a8e6139f889eb0d9710e863e2dbc515bd790ac66/gopy-python3.4.patch -O gopy-python3.4.patch
git apply gopy-python3.4.patch
go get github.com/limetext/lime/frontend/termbox
cd $LIMETEXT/src/github.com/limetext/lime
git submodule update --init
```
For qml frontend:
```
sudo apt-get install qml-module-qtgraphicaleffects libqt5opengl5-dev qtbase5-private-dev qtdeclarative5-dev // some dependencies could be missing
go get github.com/limetext/lime/frontend/qml
cd $LIMETEXT_DIRECTORY/src/github.com/limetext/lime/frontend/qml
$LIMETEXT_DIRECTORY/bin/qml
```
