We are always thrilled to receive pull requests, and do our best to process them as fast as possible. Not sure if that typo is worth a pull request? Do it! We will appreciate it.

# Getting Started

## Setup Your Lime Environment

Your first step should be getting a build running on your machine. See the [[Building]] wiki page for more information. Once you have a build running, check out [[Forking]] page to learn managing your fork within a Go project.

## Understanding the Codebase

See the [[Architectural Overview]] wiki page to get a better understanding of how the code base is organized.

## Writing code

Please follow the coding standards as mentioned in [Go Coding standards](https://github.com/golang/go/wiki/CodeReviewComments). This will help us to standardize our codebase with the Go community.

If you find any inconsistencies of the codebase with the coding standards, please send a PR.

## Pull requests

When you start working on some code change, please create a new branch from the latest master.

`git fetch origin`

`git branch fix-of-this-issue` Creates a local branch with the same code as master.

`git checkout fix-of-this-issue` Switches to the `fix-of-this-issue` branch.

*Add files, do commits.*

`git push remote fix-of-this-issue:fix-of-this-issue` Pushes the commits of `fix-of-this-issue` branch to the remote master.

Send a PR of the `fix-of-this-issue` branch with the master. 
By doing this, you won't be changing the master of your fork. It also adds to the readability of the PR.

# Where to Start

## Suggest tasks or finding inspiration

If you are better at putting others to work and have ideas on how others can use their skills, jump into [issue #250](https://github.com/limetext/lime/issues/250) and suggest them, or look for inspiration for something you can take on yourself!

## Easy fix label

We have created an [easy fix](https://github.com/limetext/lime/labels/easy%20fix) label so you can find easy issues to start with. These issues should be easy enough for you to get your feet wet with the code base. We have a [Gitter](https://gitter.im/limetext/lime) chat where you can ask questions about implementation details or get more information about a task. Our community is friendly and welcoming so please don't hesitate to ask questions.

## QML Frontend

If you've got some QT/QML experience or even some JS chops, you can help out with the QML frontend. Checkout the [QML Architecture and Development guide](https://github.com/limetext/lime/wiki/QML-Architecture-&-Development-Guide) for more info.

## Implementing a new command

Please see the [Implementing commands](https://github.com/limetext/lime/wiki/Implementing-commands) page.

## Expanding the test suite

Both the [lime repo](https://github.com/limetext/lime#readme) and the [gopy repo](https://github.com/limetext/gopy#readme) now display a test suite code coverage badge. If you want to get into writing [Go](http://tour.golang.org/#1) code, looking into writing [tests](http://golang.org/doc/code.html#Testing) for the non-covered code would be an excellent starting point.

For example clicking on the badge [![Coverage Status](https://coveralls.io/repos/github/limetext/lime/badge.svg?branch=master)](https://coveralls.io/github/limetext/lime?branch=master), then the latest build ([297](https://coveralls.io/builds/1087816) currently), and then selecting one of the .go files; for example build [297's backend/commands/find.go](https://coveralls.io/files/269127776) which has a 35.19% coverage and you can see the code that is [covered in green](https://coveralls.io/files/269127776#L32), and the code that is [not covered by the tests in red](https://coveralls.io/files/269127776#L39).

So the task at hand is to make all those red bits green by creating new tests or adding to the existing ones. Your effort in doing so will be immediately shown at the repositories main pages via the code coverage badges and the code required for a test is typically [not that many lines of code](https://github.com/limetext/lime/blob/22b6f822aef79e8e18775b2b4b15f2ce920aa5bd/backend/commands/find_test.go#L14), making it an ideal task to get started with. 