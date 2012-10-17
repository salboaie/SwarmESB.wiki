A swarming description is a file written in Java Script as an object declaration and can have 4 sections:
* [Vars](https://github.com/salboaie/SwarmESB/wiki/Vars) 
* [Ctors](https://github.com/salboaie/SwarmESB/wiki/Ctors) 
* [Phases](https://github.com/salboaie/SwarmESB/wiki/Phases) 
* [Meta](https://github.com/salboaie/SwarmESB/wiki/Meta) 

If we look in https://github.com/salboaie/SwarmESB/blob/master/swarms/LaunchingTest.js example we can see:

* meta: noMeta,debug variables
* ctors: start,clientCtor
* vars:  message initialisation
* phases: begin, endTest, concatPhase, onClient