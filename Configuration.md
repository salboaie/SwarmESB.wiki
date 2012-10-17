Example: https://github.com/salboaie/SwarmESB/blob/master/etc/config

All adapters when thy are booting, are loading a config file $SWARM_PATH/etc/config 
Without this file, nothing will work properly, so be careful when editing.

The 'config' file is a JSON  with some global setting and sections for all adapters.

A very special section is the "Core" section that it is used by all adapters to find the address of Redis server.
Check [Core](https://github.com/salboaie/SwarmESB/wiki/Core) page or [Adapters](https://github.com/salboaie/SwarmESB/wiki/Adapters) for more details.


Global settings:

logsPath: is a path relative to $SWARM_PATH/ where the error logs will be stored.
