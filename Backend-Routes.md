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
* `GET api/messages/:id` - get one message
* `POST api/messages` - create a message
* `PATCH api/messages/:id` - edit a message
* `DELETE api/messages/:id` - delete a message
## `channels`
* `GET api/channels/` - get all channels
* `GET api/channels/:id` - get one channel
* `POST api/channels/` - create a channel
* `PATCH api/channels/:id` - edit a channel
* `DELETE api/channels/:id` - delete a channel
## `replies`
* `GET api/replies` - get all replies
* `POST api/replies` - create a reply
* `PATCH api/replies/:id` - edit a reply
* `DELETE api/replies/:id` - delete a reply