# Hacking on Circe

This is not very well done yet. Basically some contents from the old
Texinfo manual. Would need some work.


## Extension Modules

To extend Circe for other purposes than those features in the core you
have to write an extension module.

There are only few requirements for extension modules. A hypothetical
`grovel` module should be provided in a `circe-grovel.el`
file. This file needs to provide the `circe-grovel` feature, and
two commands, named `enable-circe-grovel` and
`disable-circe-grovel`. What those commands do is up to you.

It is also advisable that the enable function be annotated with an
autoloads line.


## Design Decisions

The basic design decision behind Circe is the separation of the
frontend or user interface from the backend. The frontend is now
called Lui, the Linewise User Interface, which provides all user
interface related functions behind a clean abstraction layer. The next
step is to separate an IRC library from the rest of Circe, so that
Circe only needs to provide the communication layer between the two.

Circe does not try to find old server or channel buffers when a new
connection attempt is done. Instead, new buffers are created all the
time. If you need to reconnect to a server, use the `M-x
circe-reconnect` command. In the future, it might be possible to find a
suitable old server buffer which is currently not connected, and use it
to connect to IRC.

The extension modules should not use minor modes. When a number of
modules are loaded, any major mode help buffer is croweded with those
useless minor modes which add no information. The enable/disable
convention of Circe does not clutter the minor mode list.
