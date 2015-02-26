## Overview

QML supports [JavaScript expressions](http://doc.qt.io/qt-5/qtqml-javascript-expressions.html) so if you know a little bit of JavaScript you'll be able to contribute more than you thought!

## Developing

### Getting Started

First, `cd` into the `frontend/qml` directory. From there run `go build && ./qml`. This will compile and launch the QML frontend.

### Debugging

`console.log` is available to help debug QML logic.

QML supports a version of the [console.log api](http://doc.qt.io/qt-5/qtquick-debugging.html), which also provides some other goodies like tracing, timing and profiling.

### Logging & Log Level

We by default have a very loud log configuration turned on. To minimize it you can set the log level to `DEBUG` instead of `FINEST` inside the `main.go` `main` function.

## View Architecture

### LimeView.qml

The green lines in the following screenshot represent the top level `Item` object `id: viewItem`.

![Green lines represent the bounding box for the top level limeview qml object.](https://cloud.githubusercontent.com/assets/7358/6317504/56d4eeba-ba1c-11e4-8976-e8ee02521784.png)

The red lines in the following screenshot represent the `Item` > `ListView` `id: view` object.
. Notice that each line of source code is rendered in one of the ListItem child views.

![Green lines represent the bounding box for the top level limeview qml object.](https://cloud.githubusercontent.com/assets/7358/6317509/bd7b0726-ba1c-11e4-91cd-0cefccca4050.png)