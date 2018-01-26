## User-controlled

- Authentication
  - Supports basic Auth-challenges
- Compression
  - Supports `null` for none or `'snappy'`
- Per-host and per-type (local, remote) connection pools
- Simple or prepared statements
- Promise-based or stream-based interfaces

## System

- Topology discovery
  - Catalog hosts based on their distance, seed node status, latency, load and by token ranges(?)
- Automatic reconnection
  - Number of host in the config will be kept
  - Driver will first try to reconnect to the failing host with exponential back-off
  - Then will perform another topology scan and try to connect to the next best available node
- Queue management
  - Queues are transferred on host migration or drained on process closing

