For security and logiing uses, 3 functions are available in all swarm phases and constructors:

    getCurrentSession  => current sessionId

    getCurrentTenant   => current tenant name

    getCurrentSwarm    => current swarm name 

In clientAdaptor only:

    findConnectedClientByUserId(userId) => returns a SessionId when you have a name of a user. Useful to send swarm phases on a specific user client.