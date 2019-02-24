## Basic Network

Listens for attempted connections and processes the data through a pipeline

`Network(name = "Server Name", channel = pipeline).start(PORT)`

## Network Connection

Connects to a network by ip address and port

`Connection(pipeline).start(IP_ADDRESS, PORT)`

### Auto reconnecting
If connection missing or dropped, attempts to reconnect on a delay

`AutoConnection(pipeline, IP_ADDRESS, PORT, 10, TimeUnit.SECONDS)`