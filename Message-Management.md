# Message Management

The high-level problem is that the client can get into a situation where
it has an incomplete record of messages. The incompleteness can occur
anywhere in the message timeline: at the beginning, end, or in the
middle, and there could be any number of "gaps" in the message history.
The client is unaware of this and so is the user.

The client assumes that its message list is contiguous and complete, but
in reality it may contain gaps.

There are also other forward-looking features that will exacerbate this
problem: loading search results and navigating to posts from search
results or the flagged post list.

## Background

Relevant Tickets

 * https://github.com/matterhorn-chat/matterhorn/issues/281

## Initial Investigation and Issues

