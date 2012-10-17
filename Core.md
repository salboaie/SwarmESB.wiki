Core adapter is the most important part of the system. Core adapter is responsible for loading swarm descriptions and pushing on the Redis server.

Configuration details:
* coreId: is an string used for identifying your installation. You can reuse the same Redis server for multiple installations (for development) but you have to put a different coreId if you don't want to have conflicts between instalations (pub/sub channels, swarm  descriptions updates,etc) .
* paths: is a list of folders from where swarms will be loaded and monitored for changes. You can keep a folder here but set it as disabled. 
* redisHost
* redisPort
