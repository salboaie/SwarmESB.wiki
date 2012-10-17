Core adapter is one of the the most important part of the system. Core adapter is responsible for loading swarm descriptions and pushing on the Redis server to be available for other adapters.

Configuration details:
* coreId: is an string used for identifying your installation. You can reuse the same Redis server for multiple installations (for development) but you have to put a different coreId if you don't want to have conflicts between instalations (pub/sub channels, swarm  descriptions updates,etc). You should not confuse coreId with multitenancy but in some cases it can be used as multi-ternancy partitioning of your servers. Check [multi-tenancy page](https://github.com/salboaie/SwarmESB/wiki/Multitenancy) for details
* paths: is a list of folders from where swarms will be loaded and monitored for changes. You can keep a folder here but set it as disabled. 
* redisHost
* redisPort