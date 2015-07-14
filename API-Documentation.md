The threaded discussion provides the following RESTful API to support development of various types of UI

* GET http://serverURL**/api/threads** - returns the JSON list of first 51 top level thread titles. Optional parameters:
  1. **id** - max thread ID to return (inclusive)
  2. **count** - number of threads to return

* GET http://serverURL**/api/threads/[id]** (where [id] is the top level thread ID) - returns the top level thread and all nested replies in a tree-structured JSON.

* GET http://serverURL**/api/messages/[id]** (where [id] is the message ID) - returns the message title, body, author, views, likes, dislikes, parent message ID, etc.

* GET http://serverURL**/api/messages/[id]/answers** - returns the answers to the message with the given ID (one level).

* GET http://serverURL**/api/messages** - returns the messages that match the given criteria. Parameters:
  1. **mode** - supported values are "bydate" (default value), "mymessages" and "answered".
  2. **id** - max message ID to return (inclusive). default value is -1 (latest message)
  3. **count** - number of messages to return. default is 30.
 