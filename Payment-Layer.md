### Overview
The sender chooses a random path through the network and creates an appropriate packet that follows the SPHINX packet format. In addition to the message and the routing information, the sender includes a transaction that transfers the relay fees to the first node. The protocol then incentivises that first node to pick the relay fees and forward the packet together with a transaction that transfers the rest of the money to the next node on the path.

### Definition
Let *r_0, r_1, r_2, r_3* be nodes that are connected to each other over some network. Assume that a packet is sent from *r_0* to *r_1* to *r_2* to *r_3* where *r_3* is the final receiver of the message.

Assume furthermore that there is some kind of public key infrastructure allowing each node *r_i* to receive the public key of another *r_i'*.

### Objective
The aim of the payment layer is to reward relay nodes along the path for their forwarding service. As the sender only wants to pay them in case they have indeed forwarded the message to the next hop, there need to be a way to reach consensus between sender and receiver whether a message has been forwarded to the next hop or not. In case both of them agree, that the message has been forwarded as intended, there should be a money transfer towards the relayer.

The two parties may now engage in some sophisticated protocol that minimises the possible loss of them in case one the parties breaks up. But nevertheless, there will always be some fraction of the desired outcome that depends on the very last message of the protocol and withholding that message increases the outcome of one of the parties.

It has been shown, that a fair solution of the underlying problem, which is known as the _fair exchange problem_, requires a trusted third party that acts as an arbiter. Newer research has showed that 


Unfortunately, it has been shown that it is impossible for the two of them
The problem is that 
There are a lot of protocols
The problem is that there is no

This setting tackles the so-called fair-exchange 

Since the relay won't forward th
The underlying problem is that 

The aim of the payment layer is to pay nodes for the successful delivery of a packet to the next hop along the path. For that reason, the protocol gives relay nodes the opportunity to prove that they have successfully forwarded a packet to the designated next node. Or in other words, the sender of a packet pays a node just when that nodes was able to prove the correct forwarding of the packet.

To prove the delivery of a message, the
Fair exchange
// TODO
As that 
### 

