A swarming description is a file written in Java Script as an object declaration and can have 4 sections:
* [Vars](https://github.com/salboaie/SwarmESB/wiki/Vars) 
* [Ctors](https://github.com/salboaie/SwarmESB/wiki/Ctors) 
* [Phases](https://github.com/salboaie/SwarmESB/wiki/Phases) 
* [Meta](https://github.com/salboaie/SwarmESB/wiki/Meta) 

If we look in https://github.com/salboaie/SwarmESB/blob/master/swarms/LaunchingTest.js example we can see:

* meta: "noMeta" and "debug" variables
* ctors: start,clientCtor
* vars:  "message" variable initialisation to "Hello World"
* phases: begin, endTest, concatPhase, onClient
