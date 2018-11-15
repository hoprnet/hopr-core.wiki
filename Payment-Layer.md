### Overview
The sender chooses a random path through the network and creates an appropriate packet according to the SPHINX packet format. In that packet, the sender embeds a transaction that transfers the fees required for forwarding the packet along the chosen path to the first node. The protocol then incentivises that first node to pick only its share of the total relay fees and forward the remaining fees to the next node.

### Definition
Let *r_0, r_1, r_2, r_3* be nodes that are connected to each other over some network. Assume that a packet is sent from *r_0* to *r_1* to *r_2* to *r_3* where *r_3* is the final receiver of the message.

Assume furthermore that there is some kind of public key infrastructure allowing each node *r_i* to receive the public key of another *r_i'*.

### Objective
The aim of the payment layer is to reward relay nodes along the path for their forwarding service. As the sender only wants to pay them in case they have indeed forwarded the message to the next hop, there need to be a way to reach consensus between sender and receiver whether a message has been forwarded to the next hop or not. In case both of them agree, that the message has been forwarded as intended, there should be a money transfer towards the relayer.

The two parties may now engage in some sophisticated protocol that minimises the possible loss of them in case one the parties breaks up. But nevertheless, there will always be some fraction of the desired outcome that depends on the very last message of the protocol and withholding that message increases the outcome of one of the parties.

It has been shown, that a fair solution of the underlying problem, which is known as the _fair exchange problem_, requires a trusted third party that acts as an arbiter. Newer research has shown that blockchains can fulfil this task.

Since on-chain operations are not only quite expensive but also take a long time to become final, it is reasonable to interact with the blockchain as rare as possible. The idea is to switch to so-called _optimistic fair exchange_. The word _optimistic_ means in that context that the protocol gets along - if both parties acted honestly - without any action of the arbiter.

### Proving that a packet has been relayed
Instead of sending the transaction directly to the relayer, the sender encrypts it by using a key that is shared by the relayer and the next hop. So, whenever a relay node receives a packet and tries to decrypt the embedded transaction, that node needs the key half of the subsequent hop to derive the required decryption key to redeem the included transaction. Since the next node on is also interested in some compensation for its relaying service, it will only accept resp. acknowledge the reception of a packet in case it includes a valid transaction.

The repeated application of that mechanism along the chosen path yields that the nodes between sender and receiver only get payed if they have forwarded the packet as intended by the sender.

### Withholding the acknowledgement message
// TODO
// *r_i+2* has no incentive to withhold acknowledgement since 

### Sending incorrect acknowledgements

### Collusion of two subsequent hops