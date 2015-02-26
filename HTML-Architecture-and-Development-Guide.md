## Overview

The HTML frontend runs a web server on [http://localhost:8080](http://localhost:8080). Load this in your browser of choice and you will see the application running.

## Developing

You can make changes to [frontend/html/index.html](https://github.com/limetext/lime/blob/9cf49525ea67d92db8f09d5a9a214b2b294c97f4/frontend/html/index.html), then just refresh your browser.

### Getting Started

Run `go run main.go` from the `frontend/html` directory to start the web server.

#### Under the Hood

The first thing `go` does when running `main.go` is it looks for a [`func main`](https://github.com/limetext/lime/blob/9cf49525ea67d92db8f09d5a9a214b2b294c97f4/frontend/html/main.go#L519). `main()` then calls [t.loop](https://github.com/limetext/lime/blob/9cf49525ea67d92db8f09d5a9a214b2b294c97f4/frontend/html/main.go#L446), which starts the http server.

### Logging & Log Level

We by default have a very loud log configuration turned on. To minimize it you can [set the log level](https://github.com/limetext/lime/blob/9cf49525ea67d92db8f09d5a9a214b2b294c97f4/frontend/html/main.go#L521) to `DEBUG` instead of `FINEST`