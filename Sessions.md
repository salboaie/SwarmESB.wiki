Majority of swarming activities takes place in the name of a user that is currently connected.
To communicate with the client software you will send a swarm to the client by targeting the swarm to current session.

Example:
`this.swarm("results", getCurrentSession());`

Exceptions:
* Infrastructure swarms
* Offline work in the name of a user 