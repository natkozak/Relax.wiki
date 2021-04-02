# HTML
* `GET /` `StaticPagesController#Root`
# API Endpoints
## `users`
* `POST /api/users/` - sign up
## `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out
## `messages`
* `GET api/messages` - get all messages
* `POST api/messages` - create a message
* `PATCH api/messages/:id` - edit a message
* `DELETE api/messages/:id` - delete a message
## `channels`
* `GET api/channels/` - get all channels
* `GET api/channels/:id` - get one channel
* `POST api/channels/` - create a channel
* `PATCH api/channels/:id` - edit a channel
`DELETE api/channels/:id` - delete a channel
## `replies`
* `GET api/replys` - get all replies
* `POST api/replys` - create a reply
* `PATCH api/replys/:id` - edit a reply
* `DELETE api/replys/:id` - delete a reply