# Building command-line frontend: termbox

Install required libraries
```
sudo apt-get install libonig-dev python3-dev
```

Download termbox
```
export PKG_CONFIG_PATH=$GOPATH/src/github.com/limetext/rubex  
go get -u github.com/limetext/lime/frontend/termbox  
cd $GOPATH/src/github.com/limetext/lime  
git submodule update --init
```

Build and run termbox
```
cd $GOPATH/src/github.com/limetext/lime/frontend/termbox  
go run main.go
```

# Building QML frontend: qml

Install required libraries
```
sudo apt-get install libqt5qml-graphicaleffects libqt5opengl5-dev qtbase5-private-dev qtdeclarative5-dev qtdeclarative5-controls-plugin qtdeclarative5-quicklayouts-plugin
```

Download qml
```
export PKG_CONFIG_PATH=$GOPATH/src/github.com/limetext/rubex  
go get -u github.com/limetext/lime/frontend/qml  
cd $GOPATH/src/github.com/limetext/lime  
git submodule update --init
```

Build and run qml
```
cd $GOPATH/src/github.com/limetext/lime/frontend/qml  
go run main.go
```