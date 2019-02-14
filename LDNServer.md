# `LDNServer`
Instantiates the WebSocket server and [LobbyService](https://github.com/jonnylin13/LongDistance/wiki/Lobby-Service).

### `LDNServer(start=true, port=3000)`
* `start` - determines whether or not the server should autostart
* `port` - set the port of the socket server

## Private methods

### `void _start()`
Starts the socket server (unsafe).

### `void _onConnection(socket, req)`
Handler method for incoming socket connections.

### `void _onMessage(socket, msg)`
Handler method for incoming socket messages.

### `void _handleRequest(socket, msg)`
Handler method for requests. Sends an `ack` message back to the client to confirm reception.

`_onMessage` will delegate incoming messages to `_handleRequest` first, then `handleResponse`.

### `void _handleResponse(data)`
Handler method for responses.

## Public methods

### `void start()`
Safe method for starting the server.

### `get port()`
Returns the port.

### `void close()`
Closes the server.