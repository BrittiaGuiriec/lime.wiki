# Implementing a command

The [Command interface](http://godoc.org/github.com/limetext/lime/backend#Command) describes the basic autonomy of a Command with specific interfaces for [TextCommand](http://godoc.org/github.com/limetext/lime/backend#TextCommand)s, [WindowCommand](http://godoc.org/github.com/limetext/lime/backend#WindowCommand)s and [ApplicationCommand](http://godoc.org/github.com/limetext/lime/backend#ApplicationCommand)s.

The most important method to implement here are the different Run methods (depending on the specific type of command) which will be called to actually execute whatever the command is supposed to be doing. If the default implementation provided by the [DefaultCommand](http://godoc.org/github.com/limetext/lime/backend#DefaultCommand) type is ok for your particular command, the Run method will then be the only method you'll need to write any code for if your command's type [embeds](http://golang.org/doc/effective_go.html#embedding) DefaultCommand. 

# Testing your command

Go comes with [unit testing](http://golang.org/doc/code.html#Testing) functionality built in and every command should implement a test (or more) to ensure that it is functioning as expected and to prevent any regressions.

See the [*_test.go](https://github.com/limetext/lime/tree/master/backend/commands) files for a couple of examples of how commands can be tested.

# Other references

* [Lime Command interface Api Documentation](http://godoc.org/github.com/limetext/lime/backend#Command)
* Go code for a couple of commands [lime/backend/commands](https://github.com/limetext/lime/tree/master/backend/commands)
* Sublime Text 3 unofficial (and [open source](https://github.com/guillermooo/sublime-undocs/)!) [Command documentation](http://docs.sublimetext.info/en/sublime-text-3/extensibility/commands.html)