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

### Scenarios

  Message presence and incorporation into the client's message list
  affects or is affected by the following operations:

  * Startup
  * [b] Reconnection
  * [b] Channel Selection
  * [a] Message arrival
  * [a] Message editing
  * [a] Message deletion
  * [b] Scrollback fetching
  * Locate a message in original context - Fetch original message and
    surrounding messages, where original is, for example, identified
    via search or flagged message.

  where
 
    [a] = add remove/update single message in history
    [b] = add batch of messages

### Considerations

  1. Messages are identified by ID, but the ID is random and only
     comparable for equality, not ordering or prediction.

  2. Messages are ordered by timestamp, although there may be multiple
     messages for a particular timestamp.

  3. The Mattermost API describes each message in isolation and does
     not identify a relationship with other messages.  An ordering can
     be inferred from the timestamp, but messages do not explicitly
     identify their preceeding or following message.

  4. Due to #1 and #3 above, the only way to identify that two ranges
     of messages are adjacent is for those ranges to have actual
     overlap that can be identified by comparing the message ID's for
     equality.  

     There is an API operation that allows "fetch messages following
     ID n" but the results must still be compared to a subsequent
     range for equality to determine if the results are contiguous to
     a following range.

  5. Adding the most recent messages to the current channel is the
     most frequently occurring case. It is highly probable that the
     WebSocket indication of a new message is contiguous to the last
     message known for the channel, but due to #3, it is impossible to
     know for sure that there weren't missed WebSocket new message
     indications.

     * [JTD] I think relying on message timestamps as the definitive
       ordering is okay to do, and that as long as the websocket is not
       disconnected, that means we can safely assume that messages A and
       B arriving in that order means that A came first. So I think an
       assumption of contiguity is okay as long as the websocket stays
       up, and when it goes down, we can consider that a "break" in
       known message history that should be checked via an API request
       once the connection comes back up.

     * [KWQ] We should ensure that WebSocket connectivity is (a) actively 
       indicated to Matterhorn from the mattermost-api, and (b) that the message
       delivery characteristics of the WebSocket align with the overall
       connection state (i.e. I can't close my laptop for 5 minutes to go
       to a meeting and a message delivery times out, but on re-opening the
       laptop, the WebSocket is still valid with no indication of disconnect
       *or* dropped messages).

     * [JTD] For (a), what do you mean by "actively indicated"? For (b),
       the websocket state *is* the connection state, and if the
       websocket appears valid but isn't, we will eventually discover
       that (due to e.g. timeouts or socket exceptions). And when it is
       in this apparently-working-but-not-really state, we won't receive
       messages anyway.

     * [KWQ] These may already be extant behavior, I'm just blue-skying
       potential issues.  For (a), I mean that the Mattermost-api package
       doesn't internally detect a WebSocket closure and automatically 
       perform a WebSocket reconnect in a way that Matterhorn isn't aware
       of this, because then there's a potential for messages to have
       been missed without Matterhorn being aware of it.

     * Resolution: the API library does not transparently reconnect
       websockets, so since the calling application must do so, we
       decided to assume that a continuous websocket connection implies
       contiguous messages as they arrive.

### Approaches

  There have been two approaches to this discussed at this point: (1)
  message blocks, or (2) "unknown" message entries.

#### Message Blocks

  In this implementation, each batch of known contiguous messages is
  kept in a message block.  There may be multiple message blocks, and
  the boundaries between them represent an area that may be missing
  messages.

  When a fetch is performed that has an overlap with both message
  blocks, those blocks can be joined together.

##### Disadvantages

  * Requires another level of message management... a list of blocks,
    where each block is a list of messages.

  * No way to distinguish (at the beginning or end of history) between
    "unknown beyond here" and "server said this is the end".

  * To handle Consideration #5 above requires either the full
    assumption of contiguity (i.e. no missing WebSocket indications),
    or else each new WebSocket message must be placed into its own
    block until other operations confirm the contiguity of the blocks.

#### "Unknown" message entries

  In this implementation, a new message type is inserted into the
  message list representing a range where each entry represents a
  point at which the client cannot be sure if there are messages
  missing (i.e. an "unknown" entry represents 0 or more actual
  messages that the server has and that the client doesn't).

  As message fetches reveal the adjacency of messages, these "unknown"
  message entries can be removed.  This includes the end or beginning
  of channel history, allowing for distinction between "unknown and
  possibly missing" v.s. "confirmed nothing is here".

##### Advantages

  * Simple pattern-match on message type instead of handling a
    doubly-nested message data store.

  * Consideration #5 above can be handled by using a variation of the
    "unknown" type (the "unlikely missing" type?) which can be ignored
    for most operations but which factor into anything that will be
    performing contiguity checks with the server, and/or other
    heuristics (e.g. background verification via timer).

##### Disadvantages

  * Must be sure to insert these at the right places and times in the
    message history.

  * Individual message add cannot remove these, only batched message
    add because the batch is known to be contiguous [note: this
    restriction appies to the message block approach as well].

### Status

We are going to use the `Unknown message entries` approach described
above. Our plan is as follows:

 * **[DONE]** Add a new `Gap` constructor to the `Message` type to represent
   message timeline discontinuities. The constructor must take a
   `UTCTime` (server time) to facilitate its sorting in the message
   sequence.

 * **[DONE]** Upon startup, all channels implicitly contain a `Gap`.

 * **[DONE]** When we receive a notification that the user has been added to a new
   channel, the new channel's message sequence should initially be
   `[Gap]`.

 * Upon websocket disconnection, all channels get a new `Gap` entry
   inserted at the end of their `Message` sequences.

 * **[DONE]** Upon websocket reconnection or upon channel selection:

   If the current channel (in the reconnection case) or the
   newly-selected channel (in the channel selection case) has a `Gap` as
   the most recent message entry, it undergoes discontinuity resolution
   where its most recent `Gap` entry causes a server message list fetch.

 * **[DONE]** To resolve a gap upon reconnection, we will fetch messages backward
   in time from the discontinuity. If message fetching gets us messages
   that overlap with existing ones, the discontinuity will be removed.
   Otherwise it will be preserved.

   - We also want to ensure that when a gap fetch is underway, we don't
     queue up more fetches (e.g. if the user switches away from the
     channel in question and back again before the fetch has finished).
     To deal with this we can store some additional status information
     in the channel state to help us track whether a fetch is pending.

 * **[DONE]** When rendering gaps in the message sequence:
   - Gaps at the end (the most recent entry of sequences) should be
     rendered if the client's connection state is "disconnected." In
     this case they should be rendered to indicate that the client is
     disconnected and that the client will load more messages once it
     has reconnected. (Aside: investigate replacing existing
     "loading..." message with logic that uses the fetch status
     mentioned in the previous bullet point.)
   - Gaps at other message sequence locations should be rendered to
     indicate a message gap, e.g., "<<< More messages here >>>"

 * In message selection mode, render gaps as two-row-high items with the
   top row displayed as "Fetch more messages (down arrow)" and the
   bottom row as "Fetch more messages (up arrow)". Keystrokes for each
   should be added to message selection mode to trigger the appropriate
   fetches.

 * Investigate the impact of these changes on:
   - https://github.com/matterhorn-chat/matterhorn/issues/278
   - https://github.com/matterhorn-chat/matterhorn/issues/279
