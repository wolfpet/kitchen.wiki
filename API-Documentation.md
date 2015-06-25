The threaded discussion provides the following RESTful API to support development of various types of UI

* http://serverURL/api/threads - returns the JSON list of first 51 top level thread titles
* http://serverURL/api/threads/XXXX (where XXXX is the top level thread ID) - returns the top level thread and all nested replies in a tree-structured JSON.
* http://serverURL/api/messages/YYYY (where YYYY is the message ID) - returns the message title, body, author, views, likes, dislikes, parent message ID, etc.