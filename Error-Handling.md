Currently, any errors received (usually from the Mattermost server, but also from other asynchronous things like opening the browser) are displayed in the current channel.  This has several undesirable elements:

  * The user may no longer be in the channel associated with the message receiving the error, so the message is shown in a misleading location
  * The user may no longer be registered to that channel, so the errors (usually permissions errors) are inconsequential and should probably be suppressed
  * Information displayed with the errors is minimal (usually just a `show` of the error, but no indication of what request it was associated with or other context).
  * Error information may be scattered around in various channels and must be hunted down to be re-viewed.

Consider how to enhance error handling, including potential concepts like:

  * Reporting errors in the channel they came from
  * Reporting errors in a special (dismissable/re-viewable) window instead of as channel messages
  * Ability to suppress errors (may require more information or handler projection into common async elements)
  * Provide more enhanced information related to an error to allow better diagnostics capabilities.
