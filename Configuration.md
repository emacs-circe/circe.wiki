# Configuration Examples

Circe and Lui both provide extensive configuration options using Emacs'
Customize interface. Take a look at `M-x customize-group RET circe RET`
and `M-x customize-group RET lui RET`.

The following more advanced examples should go into your `~/.emacs` file.


## Network Configuration

If you join the same networks regularly, you can configure the default
values easily.

```Lisp
(setq circe-network-options
      `(("Freenode"
         :nick "forcer"
         :channels ("#emacs" "#emacs-circe")
         :nickserv-password ,freenode-passwd
         )))
```

Once you have that, you can just use `M-x circe RET Freenode RET` to
connect to IRC.

Please note that the example uses password variables. It's usually a
good idea to keep your passwords out of your `.emacs`. I use a
`~/.private.el` file that just sets my passwords for me:

```Lisp
(setq freenode-password "top-secret-string")
```

Then I can just use `(load-file "~/.private.el")` before I use
passwords in my `.emacs`.


## Quick IRC Command

If you have a number of networks you use, it can be useful to have a
simple command to connect to them all.

```Lisp
(defun irc ()
  "Connect to IRC"
  (interactive)
  (circe "Freenode")
  (circe "Bitlbee")
  (circe "IRCnet"))
```


## Spell Checker

Circe's user interface, Lui, comes with spellchecking support. You can
configure per-channel dictionaries. The following example will enable
flyspell in Lui globally, and use the `american` dictionary by
default, except in the channel `#hamburg`, where it will use
`german8`.

```Lisp
  (setq lui-flyspell-p t
        lui-flyspell-alist '(("#hamburg" "german8")
                             (".*" "american"))
        )
```


## Hiding the Join/Part Spam

Say you don't want Circe to show `JOIN`, `PART` and `QUIT` messages.
You have two options.

First, Circe comes with a special feature to reduce such spam. If
enabled, Circe will hide `JOIN`, `PART` and `QUIT` messages. If a user
speaks, Circe will say that this is the first activity of this user,
and how long ago they joined. Once they have spoken up like this,
Circe will show `PART` and `QUIT` normally.

To enable this feature globally, simply add this to your `.emacs`:

```Lisp
(setq circe-reduce-joinpart-spam t)
```

Alternatively, you can pass `:reduce-joinpart-spam t` to your network
specification to enable this feature locally.


circe-format-server-topic "*** Topic change by {origin}: {topic-diff}"


## Hiding Other Messages

Let's say you don't want to see `JOIN` messages at all (this code
works for other IRC commands, too). You can do this by simply
installing a display handler for a command that does nothing.

```Lisp
(circe-set-display-handler "JOIN" (lambda (&rest ignored) nil))
```


## Logging

The logging module provides a history of chat conversations. Whenever
a logging enabled chat buffer is closed its contents will be saved in
a log file. When you enter the same chat again the log will be
inserted.

To enable logging, use `M-x enable-lui-logging` or add the following
to your `.emacs`:

```Lisp
(enable-lui-logging)
```


## Automatic Pasting

Circe (actually, lui) has the ability to intercept long pastes if it
is done in a single input. Lui will then ask if the user would prefer
to use a paste service.

```Lisp
(require 'lui-autopaste)
(add-hook 'circe-channel-mode-hook 'enable-lui-autopaste)
```


## Topic Diffs

Some channels have very long topics. When they change, it's difficult
to tell what of it exactly changed. Circe has a feature to actually
display a diff for a topic change. Try it!

```Lisp
(setq circe-format-server-topic "*** Topic change by {origin}: {topic-diff}")
```


## Spelling Training

Sometimes, there are typos you just do over and over again. You can
tell Circe (or rather, Lui) to simply not send lines containing those
misspellings.

```Lisp
(add-hook 'lui-pre-input-hook 'fc-there-is-no-wether)

(defun fc-there-is-no-wether ()
  "Throw an error when the buffer contains \\"wether\\".
Or other words I used repeatedly."
  (goto-char (point-min))
  (when (re-search-forward (regexp-opt '("wether"
                                         "occurence" "occurrance"
                                         "occurance"
                                         )
                                       'words)
                           nil t)
    (error "It's \\"whether\\" and \\"occurrence\\"!")))
```
