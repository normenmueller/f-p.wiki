1. Are we going to allow failures on the client side? If yes, how?
2. Do we want the client node to be the centre of any communication in the network? Possibilities:
  * Nodes intercommunicate without intervention of the client
    * Less communication overhead and faster system as number of packets decreases. This requires any node to have a notion of the state or to know where to ask for it.
  * Nodes need to reply always to the client and don't know anything about the other ones
    * More traffic of packets and a possible bottleneck in the client. If client fails, system stops working. This implies that the client node should always store the global state and make sure that it's never lost. This is a rather difficult task and all the state of the system is centralized in only one node.