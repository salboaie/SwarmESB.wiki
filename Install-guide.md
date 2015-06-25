1. Install Node.js
2. Install and run a Redis server
2. Get SwarmESB (with git) in a folder, ex : c:\work\SwarmESB
3. Create a folder for node modules, ex C:\work\node, set the environment variable NODE_PATH to C:\work\SwarmESB\node_modules
4. Go in C:\work\SwarmESB and do:
npm install

5. Set environment variable SWARM_PATH  to your SwarmESB installation (ex. c:\work\SwarmESB)
7. Check and modify your configuration (%SWARM_PATH%\etc\config)

        Hint: you can have multiple configurations in etc folder. The value of the environment variable SWARM_NODE_TYPE  will choose the active configuration.

8. Check the code for swarms, adaptors and tests.
9. Run SwarmESB from luncher
        node adaptors/Launcher.js   
        //starting multiple adapters based on etc/config configuration
        
10. Create new swarms and adapters. Do your own projects with swarms.
        
11.It works. Got the idea. Great! Send me an email with your opinions, improvements ideas, dislikes, etc.
