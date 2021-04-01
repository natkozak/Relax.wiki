Frontend routes go here!

* `/`
  * `Splash`
* `/signin`
  * `SessionForm`
* `/createnew`
  * `SessionForm`
* `/landing` (bonus)
  * `NewWorkspace` (bonus)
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
  * `RepliesContainer`
  * `RepliesHeader`
  * `Replies`
  * `RepliesForm`