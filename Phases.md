Phases are basically JS functions plus a location where the creator of the swarm descriptions plan to execute the function.

## Example
`  concatPhase:{ //phase declataion
        node:"Core",
        code : function (){
            this.message="Client swarming!";
            this.swarm("onClient",this.currentSession());
        }`