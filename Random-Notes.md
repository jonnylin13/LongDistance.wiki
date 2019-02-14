# Server
* Server contains a LobbyService
* LobbyService contains registry of Lobby objects
* Lobbies must have a master and a list of slaves
* The ID of a lobby is a short ID that is sent back to the master (creator) and the slaves (other connected clients)
* Sync is initiated when the master sends a start_control request to the server, and the server will start an interval task that pings each client for an update

# Client/extension
* Background script is started by manifest.json, it starts a NetflixTabListener
* The tab listener will execute netflix.bundle.js (netflix.js) if it detects a Netflix tab
* popup.html will become available in the chrome extension bar context when Netflix is open (set in manifest.json) and starts popup.bundle.js (popup.js)
* Messages between scripts are sent using the chrome runtime (super messy)