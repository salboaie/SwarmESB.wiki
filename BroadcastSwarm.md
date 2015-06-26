BroadcastSwarm ([source code](https://github.com/salboaie/SwarmESB/blob/master/swarms/BroadcastSwarm.js)) is a swarm that checks the availability of each node and returns the number of unavailable nodes.In the initial phase (start) the swarm splits into several "little" swarms which are sent to every node in the system using a "broadcast" call (hence the field "node" in the heartbeat phase has value "All"). 

The function that does the forking of the swarm (broadcast)  returns the number of nodes which should be available not taking into account any failing nodes. In the constructor "start" of the swarm,the number of available nodes in the system is sent to "DemoBroadcast" by using the swarm primitive towards "initCounter" phase.  At this point the whole thing divides into several sub-processes (swarms) each process going to be executed on a different node; they act independently and will later "join" for the final counting. 

Every swarm that arrives in DemoBroadcast decrements the number of available nodes (the counter returned by the broadcast function and sent towards DemoBroadcast in initCounter phase); if the number is 0 you got yourself a fully up and running system... you can start doing cool stuff with it. The number will not be 0 only if one of the swarm groups has no valid node up and running.

It is important to take a look at the DemoBroadcast node ([source code](https://github.com/salboaie/SwarmESB/blob/master/adapters/demoBroadcast.js)) where three functions are exposed and made available for swarms use.

If you start multiple DemoBroadcast node, this demo swarm will stop working as the swarm is automatically doing load distribution and the counting will be started in multiple nodes but no node will be able to reach zero in the counter. 
