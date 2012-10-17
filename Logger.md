This node will collect all errors and all debug information sent from adaptors and swarms.
Even from client,you can launch "log.js" swarm and add more information in logger. This logger can be connected to your existing logging solution ( windows logging, linux logs, Paul Bunyan logging,etc)

## In SwarmUtil, 3 functions global can be used in adaptors and swarms:

_logInfo(message,details,[aspect])_     => log various information, aspect is a string to help filter

_logDebug(message,details[aspect])_     => log debug information

_logErr(message,err)_                   => log errors

## APIs
* doLog