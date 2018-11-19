Welcome to the detailed description of the messagingProtocol!

The protocol consists of multiple layers:
* The [network layer](./Message-Delivery) establishes a peer-to-peer connection between the nodes. To achieve that, the implementation uses [libp2p](https://libp2p.io) in combination with [WebRTC](https://webrtc.org) to bypass NATs. This allows each node to become a relay node and earn money.
* The [messaging layer](./Packet-Format) hides the connection between sender and receiver of a message. Therefore it uses slightly modified version of the [SPHINX](https://cypherpunks.ca/~iang/pubs/Sphinx_Oakland09.pdf) packet format by G. Danezis and I. Goldberg.
* The [payment layer](./Payment-Layer) ensures that each node has to pay for the relaying service of other nodes. It also provides security against nodes that try to grab more money as intended by the receiver.