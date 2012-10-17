ClientAdapter is an adapter but also an tcp server that can receive connections from clients. Authentification use ClientAdapter's functions that work with [Outlets](https://github.com/salboaie/SwarmESB/wiki/Outlet)

ClientAdapter that is opening a socket server on port 3000 and accepts connection from clients (java script, flash clients, Java,etc).
Clients libraries:
     Java Script: https://github.com/salboaie/SwarmUtil  (example: https://github.com/salboaie/SwarmESB/blob/master/test/StartSwarmTest.js)

     Flex: https://github.com/salboaie/FlexSwarm

APIs:
* findConnectedClientByUserId
* findOutlet
* renameSession 