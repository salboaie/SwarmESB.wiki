Take 5 minutes to study the source code for the swarm for benchmarking [here](https://github.com/salboaie/SwarmESB/blob/master/swarms/BenchMark.js)

## How to start benchmark: 

In an adaptor start "BenchMark.js" benchmark:

_`startSwarm("BenchMark.js","ctor",48000);`_

Or in a SwarmClient (look in test/BenchmarkTest.js for code): 

_`client.startSwarm("BenchMark.js","ctor",48000);`_


Parameters: 48000 is the number of phases that will be started in parallel in 3 nodes (adaptors) and the end, the "printResults" phase will print the number of phases finished per second.

## Results will be like:

_**"Benchmark results: 31958 phases per second! Time spent: 1.502seconds.**_

In above example, in 1.5 seconds, 48000 messages got executed.

## Conclusions:
 We noticed that having parallel execution in more nodes it is increasing the number of phases per second but Redis channels is obviously adding limits (posiible bottleneck). In future,if we will find Redis limits significant for our use cases or at community requests, we plan to replace Redis's pub/sub channels with faster, distributed message queues or even with  UDP communication)