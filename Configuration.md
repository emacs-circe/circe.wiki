# Configuration Examples

These examples should go into your `.emacs` file.


## Quick IRC Command

If you have your regular network(s), it can be useful to have a simple
command to connect to them all.

```Lisp
(defun irc ()
  "Connect to IRC"
  (interactive)
  (circe "irc.freenode.net" 6667 "freenode")
  )
```

You can add as many lines similar to the `circe` line there as you
like. The first argument is the server, the second the port, and the
third the network this connects to – this is important for other
configurations below.


## Auto-Join Channels

Circe can join channels for you.

```Lisp
(setq circe-server-auto-join-channels '(("^freenode$"
                                         "#emacs" "#emacs-circe")))
```

This will automatically join the channels `#emacs` and `#emacs-circe`
if yource `circe` command specified the `"freenode"` network.


## Nickserv

Nickserv is a service for registering nicks on IRC. It requires a
password, and it's usually a good idea to keep your passwords out of
your `.emacs`. I use a `~/.private.el` file that just sets my
passwords for me:

```Lisp
(setq freenode-password "top-secret-string"
      bitlbee-password "another-one")
```

Then the following in your `.emacs` works:

```Lisp
(load-file "~/.private.el")

(setq circe-nickserv-auth-info
      `(("freenode" "freenode" "FreenodeNick" ,freenode-password)
        ("bitlbee" "bitlbee" "BitlbeeNick" ,bitlbee-password)))
```

This tells Circe that on the network `"freenode"` (your choice when
issuing the `circe` command), using the Nickserv style `"freenode"`
(specified in the `circe-nickserv-style-list` variable), Circe will
identify with NickServ as FreenodeNick with the password specified in
your `~/.private.el`.


## Highlight all nicks

You activate the module by typing `M-x
enable-circe-highlight-all-nicks`. If you want nick-highlighting as
default behavior add this line to your `.emacs`.

```Lisp
(enable-circe-highlight-all-nicks)
```


## Logging

The logging module provides a history of chat conversations. Whenever
a logging enabled chat buffer is closed its contents will be saved in
a log file. When you enter the same chat again the log will be
inserted.

To enable logging add

```Lisp
(enable-circe-log)
```

into your `.emacs` or enable it manually with `M-x enable-circe-log`.
