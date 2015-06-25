1. Install Node.js
2. Install and run a Redis server
3. Get SwarmESB (with git) in a folder, ex : c:\work\SwarmESB
4. Go in C:\work\SwarmESB and do:

    npm install

5. Set environment variable SWARM_PATH  to your SwarmESB installation (ex. c:\work\SwarmESB)

7. [OPTIONAL] Check and modify your configuration (%SWARM_PATH%\etc\config)

        Hint: you can have multiple configurations in etc folder. 
        The value of the environment variable SWARM_NODE_TYPE  will choose the active configuration.

8. Run SwarmESB from luncher

      node adaptors/demoLaunch.js   
      //demoLaunch will be starting multiple adapters based on etc/config configuration
        
9. Create new swarms and adapters. Add in configurations. Do your own projects with swarms.
        
10. It works. Got the idea. Great! Send me an email with your opinions, improvements ideas, dislikes, etc.

11 [OPTIONAL] move node_modules outside SWARM_PATH folder and set NODE_PATH variable to its place