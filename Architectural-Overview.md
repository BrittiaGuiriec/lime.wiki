## Start with the Go Docs



The best place to start for understanding the LimeText architecture are the [limetext godocs](https://godoc.org/github.com/limetext/lime-backend). As these docs are generated from source, it will continue to be the most up to date resource.

[![GoDoc](https://godoc.org/github.com/limetext/lime?status.svg)](https://godoc.org/github.com/limetext/lime-backend)

## Frontends

[[HTML Architecture & Development Guide|HTML Architecture and Development Guide]]

[[QML Architecture & Development Guide | QML Architecture & Development Guide]]

## Backend

### Getting Started

Your first resource for understanding the lime backend should be the [godoc for the backend package](http://godoc.org/github.com/limetext/lime-backend/lib).

> "backend talks to frontend mostly through [Frontend interface](https://godoc.org/github.com/limetext/lime-backend/lib#Frontend) (IMO it's not completed yet) and somehow the registered events but currently the frontend is free to import and use exported api of backend packages There are some discussions on [#281](https://github.com/limetext/lime/pull/281#issuecomment-4320265) about the api and other stuff."

> -zoli

### Color Schemes

> "the color schemes it's mainly done in backend/textmate and backend/render and IMO frontend is responsible for showing the scheme and handling some interactions rendering and parsing is backend job"

> -zoli