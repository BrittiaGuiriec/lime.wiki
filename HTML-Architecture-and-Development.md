## Overview 

When you go run main.go it looks for a func main which then calls t.loop, which starts an http server.

The server runs on http://localhost:8080 which you can open in your browser of choice, just like normal web development. I haven't actually worked on the html frontend but I would assume you can make changes to frontend/html/index.html, then just refresh your browser to see those changes. You shouldn't have to restart the go app every time.

## Logging

We by default have a very loud log configuration turned on. To minimize it you can set the log level to DEBUG instead of FINEST