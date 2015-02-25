## Overview

When you `go run main.go` it looks for a [`func main`](https://github.com/limetext/lime/blob/9cf49525ea67d92db8f09d5a9a214b2b294c97f4/frontend/html/main.go#L519) which then calls [t.loop](https://github.com/limetext/lime/blob/9cf49525ea67d92db8f09d5a9a214b2b294c97f4/frontend/html/main.go#L446), which starts an http server. The server runs on [http://localhost:8080](http://localhost:8080) by default.

## Developing

You can make changes to [frontend/html/index.html](https://github.com/limetext/lime/blob/9cf49525ea67d92db8f09d5a9a214b2b294c97f4/frontend/html/index.html), then just refresh your browser to see those changes. You shouldn't have to restart the go app every time.

### Logging & Log Level

We by default have a very loud log configuration turned on. To minimize it you can [set the log level](https://github.com/limetext/lime/blob/9cf49525ea67d92db8f09d5a9a214b2b294c97f4/frontend/html/main.go#L521) to `DEBUG` instead of `FINEST`