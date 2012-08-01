This node will collect all errors and all debug information sent from adaptors and swarms.
Even from client,you can launch "log.js" swarm and add more information in logger. This logger can be connected to your existing logging solution ( windows logging, linux logs, Paul Bunyan logging,etc)

Using SwarmUtil, 3 functions global can be used in adaptors and swarms:

_logInfo(message,details,[aspect])_

_logDebug(message,details[aspect])_

_logErr = function(message,err)_