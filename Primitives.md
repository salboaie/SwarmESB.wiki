Special functions that you can use:

## in swarm code as members of the current swarm (with this. )
* swarm( < phase name >)
* swarm(< phase name >, < adapter name > )
* getSwarmName()
* safeSwarm(phaseName, nodeHint,timeOut,retryTimes) // not ready for use, experimental
* ...

## in adapters (in APIs and phases too, but not with "this" because these are global functions)
* startSwarm()
* startRemoteSwarm()
* getCurrentSession()
* getCurrentTenant()

