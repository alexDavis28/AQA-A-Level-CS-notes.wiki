A packet-switched network is one where data is split into and sent in [[packet]]s

Each packet is sent across the network via the best possible rout and reassembled into the original message by the recipient.

The packet is sent through the network by "hopping" between [[router]]s
The router uses the recipient address of the packet to determine where to send it by looking up the [[IP address]] on its routing table.

Each time a packet passes through a router that is a hop. Packets can only make a finite number of hops, defined by their time to live value. On each hop the TTL value decrements, and when it hits - the packet is "dropped" (deleted) and re-sent.

If a packet is sent between networks that are using different [[protocol]]s then a [[gateway]] is used
