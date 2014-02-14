This is based on the discussion in
[#154](http://github.com/limetext/lime/issues/154).

### Why is lime not `go get`-able?

Unfortunately we have to integrate some C libraries (python via gopy and
oniguruma via rubex), therefore we have to generate directives for `cgo` with
the correct paths, compiler and linker flags.

Furthermore we need a custom Python built (with `sigaltstack` disabled) on unix
platforms (see [#107](http://github.com/limetext/lime/issues/107)). If there was no need for the custom python built we could
simply use `cgo pkg-config` directives.

That's why the imports look like `import "lime/..."` instead of the usual
`import "github.com/limetext/lime/..."`. It clearly states: "This is not `go
get`-able".

### GOPATH?

[Here](http://www.ryanday.net/2012/10/01/installing-go-and-gopath/) is a good
blog post about the GOPATH.

### Further Go resources

- [go command](http://golang.org/doc/articles/go_command.html)
- [go doc](http://golang.org/doc/)
- [cgo](http://golang.org/cmd/cgo/)
