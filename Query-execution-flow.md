## 1- Parse statement

- Check for malformed queries
- Isolate single gets by uuid and make that part of the query metadata

## 2- Collation/ Request-interception (optional)

- For gets by uuid, we might want to check if one is running at that moment
  and intercept the request.

## 3- Stream allocation

- Provide a stream id for the request

## 4- Query encoding

- Based on the opcode the body will first be parsed separately, if snappy is enabled, it will be performed when wrapping the body with the rest of the request

## 5- Queuing

- The query will be put in a queue until it is ready to be processed. This enables the driver to receive requests while connecting or reconnecting. 

## 6- Send 

- (optional) Perform call buffering (Nagle's Algorithm)
