
The web client has a "conversation view." The conversation view is a
pop-up window containing a message area and a message editor. Messages
shown in the message area are only those messages that are part of
a reply chain of a particular post, and the message editor always
implicitly posts messages in reply to that message thread.

This page is about capturing ideas for a similar feature in Matterhorn.

Options
-------

UI options for a conversation include:

1. Pop up a modal window similar to the web client with its own message
editor and message listing.
2. When switching to a conversation in a channel, replace the channel's
message listing with the conversation messages.
3. Treat conversations like "channels"; make them appear in the sidebar.

Concerns
--------

It would be nice for the conversation view to coexist nicely with the
usual client functionality. It would be nice if a user can easily go
back and forth between conversations or between conversations and
channels, including the channel in which a conversation is taking place.
This allows conversations to exist on equal footing with channels,
meaning that users might use conversations more with a UI that doesn't
interrupt their usage of other channels. The web client only allows
a user to have one active conversation at a time, which limits the
usefulness of conversations. In addition the UI for conversations is
limited in size, resulting in another way in which conversations feel
second-class.
