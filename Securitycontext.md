For security and logiing uses, 3 functions are available in all swarm phases and constructors:

_getCurrentSession => current sessionId_

_getCurrentTenant   => current tenant name_

_getCurrentSwarm => current swarm name _ 

In clientAdaptor only:
findConnectedClientByUserId(userId) -> returns a SessionId when you have a name of a user. Useful to send swarm phases on a specific user client.
