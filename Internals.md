# Internals

This article gives an overview of Circe's architecture — in other words, what calls what in Circe's key subsystems.

## Incoming Message System

The main part of what Circe does consists of its handling of incoming IRC messages.  As with any Emacs application that talks to another process or network, it all starts in a process-filter function, in this case in a Circe server buffer.  We don't much care about the details of how this works; suffice it to say that the process filter function receives IRC messages from the IRC server, and calls `circe-server-handler` with each complete message.

### circe-server-handler

Circe-server-handler is our central dispatcher of IRC messages.  It parses them and routes every message down three paths, in this order:

  - `circe-server-display-message`
  - `circe-server-handle-message`
  - `circe-server-handle-message-internal`

User customizations will normally involve one or both of the first two of these functions.  They can be viewed as a pair, with a division of labor between _displaying_ and _handling_.  Handling is kind of a catch-all term for everything that isn't displaying, such as automated replies, maintaining state, etc; in some cases, the boundary between these concerns is a little bit fuzzy.

The third function (`circe-server-handle-message-internal`) is a lower sort of troll, not normally used for user customizations.  Let's look at that one first.

#### circe-server-handle-message-internal

You could think of this function as handling _protocol level_ bookkeeping.  It watches messages of various command types and keeps the client state in sync with the server.  This includes connection status, keeping track of your nickname, what channels you are on, opening buffers for newly joined channels, and managing user lists for each channel.

These handlers are run even when a user customization causes an error or other unexpected things happen. This is meant only for the most important parts of Circe that should not be overridden by users no matter what.

#### circe-server-handle-message

This is the incoming message dispatcher for non-display features, many built in to circe, some provided by extensions, and of course, user customizations as well.  Each message that come into `circe-server-handle-message` gets passed on to two dispatches:

  - Message handlers

    Message handlers are functions that have been registered to handle a certain message command type, by `circe-add-message-handler`.  There can be more than one message handler for any given command.  This is the more commonly used of the two dispatches.

  - Functions in `circe-receive-message-functions`

    This hook is for extensions to conveniently enable and disable themselves (see e.g. circe-lagmon) or for when a single handler needs to respond to more than one message type.

    Strictly speaking, this is the legacy way of handling messages, as it is a subset of the message handlers and predates the existence of the individual handlers. It’s still supported and useful at times.

#### circe-server-display-message

This is the incoming message dispatcher for display-oriented features.  The display branch of the incoming message system has slightly different conventions from the general-purpose handler branch described in the previous section.

  - a display handler can be either a function, or a shorthand form, which is a list of two elements: (TARGET FORMAT-STRING)
  - for any given command, there can be only one display handler
  - if no display handler is found for an incoming message, the message is displayed with a default display handler.

Display handlers are set with `circe-set-display-handler`.  See the docstring of that function for more detailed information about display handlers.

A display handler's job is basically to determine what buffer (or buffers) to display the incoming message in, and then call `circe-display` in that buffer, passing an appropriate format string and arguments.  For server messages, `circe-server-message` can be used instead of `circe-display`.

The main semantic difference between message handling and display handling is that there is exactly one display handler per message (Circe provides a default if there is none configured), but there can be any number of message handlers.


## Outgoing Message System

The outgoing message system is pretty simple, and there is not a lot to be said about it.  Messages can be sent interactively from the Circe prompt line, or non-interactively from code.  Ultimately, the interactive case uses the primitives of the non-interactive case, so let's quickly go over the interactive case first.

### Interactive

Circe is built on Lui, and Lui provides a special binding for the return key that invokes special processing if the point is after the prompt.  Circe has registered the procedure `circe-chat-input` with Lui as the function to perform this processing.

#### circe-chat-input

This function is called by Lui with user input that may consist of one or more lines of text.  It decides whether the input is an IRC slash command, or whether it is ordinary text to be sent as a message to the target of the current buffer (an IRC channel or user).  Such messages are split on newlines and then passed to `circe-command-SAY`.  If the text is an IRC command, then the proper function for sending that command is looked up and called.  This brings us to the non-interactive case.

### Non-interactive

Non-interactive message sending all goes through the procedure `circe-server-send`.  This procedure takes a properly formatted IRC message, encodes it with the proper coding system for the server (if necessary), appends a newline, and sends it off.

For most purposes though, you won't have to call `circe-server-send` and concern yourself with IRC message formatting, because Circe contains a lot of utilities that do this low-level stuff for you.  They are the IRC slash-command procedures, named in the pattern, `circe-command-FOO`, where FOO, in all uppercase letters, names the slash-command that the procedure handles.  If you are writing a bit of code for Circe and you want to send a message to the target of a certain buffer, you just switch to that buffer and call `circe-command-SAY`.  To join a channel, `circe-command-JOIN`.  To send a CTCP command, `circe-command-CTCP`.  Et cetera.  If what you want to do is not already encapsulated by one of these command procedures, then go ahead and use `circe-server-send`.  It doesn't bite.

And that is about all there is to say about Circe's outgoing message system.  Happy hacking.
