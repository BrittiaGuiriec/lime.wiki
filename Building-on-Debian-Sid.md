**Note:** I was not able to make it work with neither go 1.3 from Debian's package nor go1.3.linux-amd64.tar.gz.

Installation of backend and termbox frontend:
```bash
export LIMETEXT_DIRECTORY=$HOME/limetext
mkdir $LIMETEXT_DIRECTORY
cd $LIMETEXT_DIRECTORY
wget http://golang.org/dl/go1.2.2.linux-amd64.tar.gz
tar xf go1.2.2.linux-amd64.tar.gz
echo "export GOROOT=$LIMETEXT_DIRECTORY/go" >> ~/.bashrc
echo "export GOPATH=$LIMETEXT_DIRECTORY" >> ~/.bashrc
echo "export PATH=\$GOPATH/bin:\$GOROOT/bin:\$PATH" >> ~/.bashrc
source ~/.bashrc
sudo apt-get install libonig-dev python3.4-dev
go get github.com/limetext/lime/backend
go get github.com/limetext/lime/frontend/termbox
cd $LIMETEXT_DIRECTORY/src/github.com/limetext/lime
git submodule update --init
```
For qml frontend:
```bash
sudo apt-get install qml-module-qtgraphicaleffects libqt5opengl5-dev qtbase5-private-dev qtdeclarative5-dev # some dependencies could be missing
go get github.com/limetext/lime/frontend/qml
cd $LIMETEXT_DIRECTORY/src/github.com/limetext/lime/frontend/qml
$LIMETEXT_DIRECTORY/bin/qml
```
