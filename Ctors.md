Ctors are functions that will be called when you start a swarm. If you start a swarm from a client, the ctor will be called in ClientAdapter. If you start a swarm from a node, using **startSwarm** the ctor will be called in that node.

Ctors can have a variable number of arguments.