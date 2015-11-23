Cloud Forecast Summer 2015
==========================

## Implementation proposal

In Python:
- _werkzeug_ simplifies building a WSGI server. _Flask_ or any other framework will also be fine.
- _json-rpc_ is a useful JSON-RPC package.

For the database:
- _SQLite_ will probably be enough
  - The "values" can be stored in JSON and processed later by the server
- _SQLAlchemy_ is good for supporting multiple database engines, if we are to 
     use _MySQL_ later.
- In future we can move even to NoSQL dbs like _MongoDB_

For data handling:
- May use a mixture of Python and R. _Pandas_ is great, specially its `fromJSON`.

To speed-up queries:
- Values could be stored in _Redis_.

## Proposed protocol
[Protocol Page](Protocol Page)

## Design decisions
- Continue with JSON-RPC or convert it to REST?
- Who does the authentication? HTTP or the web-service API?
