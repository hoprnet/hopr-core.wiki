### Overview
The sender chooses a random path through the network and creates an appropriate packet that follows the SPHINX packet format. In addition to the message and the routing information, the sender includes a transaction that transfers the relay fees to the first node. The protocol then incentivises that first node to pick the relay fees and forward the packet together with a transaction that transfers the rest of the money to the next node on the path.

### Definition
Let *r_0, r_1, r_2, r_3* be nodes that are connected to each other over some network. Assume that a packet is sent from *r_0* to *r_1* to *r_2* to *r_3* where *r_3* is the final receiver of the message.

Assume furthermore that there is some kind of public key infrastructure allowing each node *r_i* to receive the public key of another *r_i'*.

### Objective
The aim of the payment layer is to pay nodes for the successful delivery of a packet to the next hop along the path. For that reason, the protocol allows nodes to prove that they have successfully forwarded the packet to the designated next node. Or in other words, the sender of a packet pays a node just when that nodes was able to prove the correct forwarding of the packet.

To prove the delivery of a message, the
Fair exchange
// TODO
As that 
### 

