#Scenarios
*In the explanation of these scenarios, I make a strong assumption: there's at least one client available always and it's always connected to the network. Indeed this is not always the case but it helps to simplify the situations and start to build the framework based on basic primitives. Assuming the counterpart of this statement will lead to a different implementation and a more complex design.*
  
## Scenario number 1
__Basic components__: client, node #1 and node #2 behaving as a backup node.
  
__Description__: A user wants to keep data in a main node but always to have a backup instance available for every transformation that it applies. The client is the node that sends commands to both nodes.
  
__Situation__:
  
1. Client creates a new Silo. Sends to all the recipients (main and backup node) the function that generates or fetches the data, that is, the initial function. Along this function a failure handler is also sent, which sets the policy to deal with failures on the node that applies the transformation.
2. Client applies some transformation over the data. Every time a transformation is applied, it's sent to each recipient. If a transformation is not confirmed (because of any kind of error), send it again with the ACK-RETRY protocol specified [[here|some-thoughts-on-the-f-p-model]] until it succeeds.
3. Let's say that past 100 tries it doesn't and that 100 is the limit of tries that. Then the client:
    * Stops contacting node #1 as it's unable to process any message
    * Marks node #2 as the main node from that moment on

TBD
  
  
# Other useful information
## Protocol to create a new silo
TBD