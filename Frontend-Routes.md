Frontend routes go here!

* `/`
  * `Splash`
* `/signin`
  * `SessionForm`
* `/createnew`
  * `SessionForm`
* `/landing`
  * `NewWorkspace`
* `/client/`
  * `SearchNav`
  * `ChannelsContainer`
    * `ChannelIndex`
    * `ChannelIndexItem`
  * `DirectMessagesContainer`
    * `DirectMessageIndex`
    * `DirectMessageIndexItem`
* `/client/:channelId`
  * `Profile`
  * `MessagesContainer`
    * `Messages`
    * `MessagesForm`
* `/client/:channelId/replies`
  * `RepliesHeader`
  * `Replies`
  * `RepliesForm`