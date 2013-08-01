# Circe

[[images/circe.jpg]]

Circe is a **C**lient for **IRC** in **E**macs.

It integrates well with the rest of the editor, using standard Emacs
key bindings and indicating activity in channels in the status bar so
it stays out of your way unless you want to use it.

_The picture shows "[Circe](http://en.wikipedia.org/wiki/Circe) Offering the Cup to Odysseus", by John William Waterhouse (1849–1917); currently in the Oldham Art Gallery, Oldham, U.K._

## Documentation

### User

* [[Introduction to IRC]], if you do not know what IRC is.
* [[Features]], a quick list of features of the client
* [[News]], user-visible changes between releases
* [[Manual]], the Circe user manual
* [[Configuration]], more elaborate configurations for Circe
* [[Commands]], an overview of Circe commands

### Programmer

* [[Hacking]], if you want to contribute to Circe
* [[Internals]], overview of Circe architecture

#### Libraries

The Circe repository is also home to a number of libraries that are
distributed separately and can be used in other programs.

* [[Lui]], the Linewise User Interface
* [[Tracking]], a buffer tracking library
* [[lcs]], find largest common sequence and create diffs

## Installation

In a shell:

```Shell
mkdir -d ~/.emacs.d/lisp/
cd ~/.emacs.d/lisp
git clone git://github.com/jorgenschaefer/circe.git
```

Then add the following to your `.emacs` file:

```Lisp
(add-to-list 'load-path "~/.emacs.d/lisp/circe/lisp")
(require 'circe)
```

The next time you start your Emacs, you should be able to use
`M-x circe` to connect to IRC.


## Screenshot

It looks like Emacs. Except it has IRC.

[[images/circe-screenshot-thumb.png]]

[Full size version](wiki/images/circe-screenshot.png)


## Other IRC Clients for Emacs

* [ERC](http://www.emacswiki.org/cgi-bin/wiki/EmacsIRCClient)
* [rcirc](http://www.emacswiki.org/emacs/rcirc)
* [weechat.el](https://github.com/the-kenny/weechat.el)


## Related Programs

* [efire](https://github.com/capitaomorte/efire), a Campfire client that uses lui and tracking.el.
