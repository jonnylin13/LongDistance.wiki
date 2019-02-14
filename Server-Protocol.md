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
## Connection Acknowledgement
`{'type': 'connect_ack','session_id': sessionId}`
