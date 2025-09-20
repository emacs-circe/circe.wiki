# Circe Features

Circe supports most standard features one would expect of an IRC
client, like per-channel and per-query windows, nick highlighting,
flood protection, etc. Some of the less common features include:

* Channel activity is tracked in the mode line. `C-c C-SPC` cycles
  through channels with activity, and back to the buffer you came
  from.
* A fools list complements the ignore list. Lines from fools are by
  default hidden, but can be shown temporarily with a keyboard
  command. This makes it possible to ignore some annoying person, but
  still figure out what is going on in case someone starts talking
  with them.
* Both the ignore and fool features do not only ignore people, but try
  to be smart about also ignoring those who address the ignored
  person.
* Special netsplit handling to avoid the resulting flood.</li>
* Time stamps do not get copied when chat text is copied using Emacs
  commands.
* Lines sent to the server are split automatically to keep them below
  the maximum line length for IRC. This splitting happens at word
  boundaries.

## IRCv3 support

* [capability-negotiation](https://ircv3.net/specs/extensions/capability-negotiation) (unversioned)
* [chghost](https://ircv3.net/specs/extensions/chghost)
* [extended-join](https://ircv3.net/specs/extensions/extended-join)
* [message-tags](https://ircv3.net/specs/extensions/message-tags)
* [sasl-3.1](https://ircv3.net/specs/extensions/sasl-3.1) (PLAIN with unencrypted username/password, EXTERNAL with client certificate)
* [setname](https://ircv3.net/specs/extensions/setname)
* [server-time](https://ircv3.net/specs/extensions/server-time)
* [standard-replies](https://ircv3.net/specs/extensions/standard-replies)

## Lacking Features

* DCC has not been implemented.
