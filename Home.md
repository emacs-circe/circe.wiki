# Circe

Circe is a **C**lient for **IRC** in **E**macs. It's one of several
IRC clients for the versatile editor.

<img src="http://www.jorgenschaefer.de/images/circe.jpg"
     title="Circe Offering the Cup to Odysseus, John William Waterhouse (1849–1917); currently in the Oldham Art Gallery, Oldham, U.K."
     alt="">


## Documentation

* [[Manual]], the Circe user manual
* [[Lui]], the Linewise User Interface
* [[Features]], a quick list of features of the client


## Screenshot

It looks like Emacs. Except it has IRC.

<a href="images/circe-screenshot.png">
  <img src="images/circe-screenshot-thumb.png"
       title="Circe in a non-windowing Emacs"
       alt="Circe in a non-windowing Emacs">
</a>


## Installation

In a shell:

  mkdir -d ~/.emacs.d/lisp/
  cd ~/.emacs.d/lisp
  git clone git://github.com/jorgenschaefer/circe.git

Then add the following to your `.emacs` file:

```Lisp
(add-to-list 'load-path "~/.emacs.d/lisp/circe/lisp")
(require 'circe)
```

The next time you start your Emacs, you should be able to use
`M-x circe` to connect to IRC.


## Other Clients for Emacs

* [ERC](http://www.emacswiki.org/cgi-bin/wiki/EmacsIRCClient)
* [rcirc](http://www.emacswiki.org/emacs/rcirc)
