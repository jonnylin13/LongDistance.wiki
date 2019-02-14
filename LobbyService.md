# `LobbyService`
Maintains lobbies and user mapping to lobbies.

* `_userMap` - { sessionId: lobbyId }
* `_lobbies` - { lobbyId: lobby }

## Public methods

### `void removeLobby(lobby)`
Removes the lobby from the lobby mapping.

### `boolean createLobby(socket, sessionId)`
Creates a lobby with a new ID and returns a success condition.

### `boolean connectLobby(socket, lobby, sessionId)`
Connects a session to a lobby.