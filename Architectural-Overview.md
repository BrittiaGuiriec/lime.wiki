## Frontends

[HTML Architecture and Development Guide](https://github.com/limetext/lime/wiki/HTML-Architecture-and-Development-Guide)

[QML Architecture and Development Guide](https://github.com/limetext/lime/wiki/QML-Architecture-&-Development-Guide)

## Backend Responsibilities

> "backend talks to frontend mostly through [Frontend interface](http://godoc.org/github.com/limetext/lime/backend#Frontend) (IMO it's not completed yet) and somehow the registered events but currently the frontend is free to import and use exported api of backend packages There are some discussions on [#281](https://github.com/limetext/lime/pull/281#issuecomment-4320265) about the api and other stuff."

> -zoli

See also http://godoc.org/github.com/limetext/lime/backend, http://godoc.org/github.com/limetext/lime

### Color Schemes

> "the color schemes it's mainly done in backend/textmate and backend/render and IMO frontend is responsible for showing the scheme and handling some interactions rendering and parsing is backend job"

> -zoli