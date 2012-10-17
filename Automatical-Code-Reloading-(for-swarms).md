When a swarming description file is changed, automatically all nodes are refreshed with the latest version. This feature is useful during development and it can help the deployment and maintenance also.

To do this code update on all nodes, a swarm  [SwarmESB/swarms/CodeUpdate.js](https://github.com/salboaie/SwarmESB/blob/master/swarms/CodeUpdate.js) get used. If you want to add some logging or anything else when the code update takes place, you can. Also a context in "Core" apdapter,  "System:RegisteredAdapters", is available if you want to know all active adapters.

Also, we are contemplating how to restart adapters when their source code change and remote adapter source code redeploy.