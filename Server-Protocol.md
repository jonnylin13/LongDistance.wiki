# Incoming
## Create Lobby
`{'type': 'create_lobby', 'session_id': sessionId}`
## Connect Lobby
`{'type': 'connect_lobby', 'session_id': sessionId, 'lobby_id': lobbyId}`
## Start Control (sent from master)
`{'type': 'start_control', 'session_id': sessionId}`
# Outgoing
## Update Request
`{'type': 'update_request'}`
## Create Lobby Acknowledgement
`{'type': 'create_lobby_ack', 'lobby_id': lobbyId, 'code': 1}`

`{'type': 'create_lobby_ack', 'code': 0}`
## Connect Lobby Acknowledgement
`{'type': 'connect_lobby_ack', 'lobby_id': lobbyId, 'code': 1}`

`{'type': 'connect_lobby_ack', 'code': 0}`
## Start Control Acknowledgement
`{'type': 'start_control_ack', 'code': 1}`
## Socket Connection Acknowledgement
`{'type': 'connect_ack','session_id': sessionId}`

**Look at LDNResponse for other possible ACK responses**
