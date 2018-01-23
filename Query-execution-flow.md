## 1- Parse statement

- Check for malformed queries - unless it's a pre-existing, pre-validated prepared statement.

Scope (state A): 
```node
{
  operation: 'query',
  statement: 'SELECT * from test.users WHERE uuid = ?',
  vars: ['1234-1234-1234-1234'],
  options: {
    distance: 'local',
    consistency: 'localOne',
    limit: 1000,
    prepare: true
  },
  meta: {
    type: 'read',
    hash: 'abc...'
    host: null,
    stream: null
  }
}
```

    
## 2- Prepared statements collation

- If it's a prepared statement, see if we already have it.
- Otherwise, do step 1 then add it to the list of validated statements
- If the number of registered prepared statements goes beyond the allowed number from the config, write a warning.

Scope: Unchanged


## 3- Host selection

- Depending on the query's options, we might want to hit a local or a remote host. 

Scope: 
`+ meta.host`

## 4- Stream allocation

- Provide a stream id for the request


Scope: 
`+ meta.streamId`

## 5- Query encoding

- Based on the opcode the body will first be parsed separately, if snappy is enabled, it will be performed when wrapping the body with the rest of the request

Scope (state B):

```node
// Before serialization
{
  header: {
    version: 4,
    flags: 0,
    streamId: 1,
    opcode: 'query',
    bodyLength: 0
  },
  body: {
    statement: 'SELECT * from test.users WHERE uuid = ?',
    vars: ['1234-1234-1234-1234'],
    options: {
      distance: 'local',
      consistency: 'localOne',
      limit: 1000,
      prepare: true
    }
  }
}
```

## 6- Queuing

- The query will be put in a queue until it is ready to be processed. This enables the driver to receive requests while connecting or reconnecting. 

Scope:

`// At this point, we have a buffer`

## 7- Send 

- (optional) Perform call buffering (Nagle's Algorithm)

`// At this point, we have a buffer`

## 8- Decode DB response

- Deserialize the DB's response

Scope (state B):

```node
{
  header: {
    version: 4,
    flags: 0,
    streamId: 1,
    opcode: 'response',
    bodyLength: 0
  },
  body: {
    rows: [...]
  }
}
```

## 9- Stream resolution

- Resolve the promise reference in the streams list with the received rows.

