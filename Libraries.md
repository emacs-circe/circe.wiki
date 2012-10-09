# Libraries provided by Circe

Circe comes with a number of libraries useful to other Emacs
extensions as well.

## Lui, the Linewise User Interface

The user interface code of Circe is decoupled from the IRC backend and
handled entirely by `lui.el'. Other libraries can use Lui to create a
very similar interface to Circe, and re-use a lot of the features,
like highlighting, time stamps, tab completion, etc..

## tracking.el, a buffer tracking library

Lui comes with the ability to cycle through buffers with activity.
This is actually provided by another external library, `tracking.el`,
so you can hook other buffers and modes into the same functionality.
This will happily coexist with Circe and other modes using this
library.

## lcs.el, find largest common sequence and create diffs

A library ported from Gauche Scheme to Emacs Lisp. This library
provides functions to find the longest common sequence between two
sequences, and use that functionality to create unified diffs.

Circe uses this to display diffs between topic changes, but the
functionality can be useful elsewhere.
