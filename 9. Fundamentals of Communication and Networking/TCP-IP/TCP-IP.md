Transmission Control Protocol / Internet Protocol
A [[protocol]] used in [[The Internet]] to enable devices to communicate

Four distinct layers that form the TCP/IP stack
1. [[application layer]]
2. [[transport layer]]
3. [[network layer]]
4. [[link layer]]

Hops:
1. Router recieves packet
2. Link layer removes MAC addresses
3. Network layers removes IP Addresses
	1. Then looks up where the [[socket]] destination of the packet
	2. And checks it on the routing table for the next router
3. Passes the packet back to the link layer to have the MAC address of the next router added

Operates in reverse when recieved
1. Link layers removes [[MAC address]]es
2. Network layer removes [[IP address]]es
3. Transport layer uses [[port]] number of packet to determine which application to send the packet to
	1. And also uses the packet's sequence number to ensure that it is in the correct position
	2. Then reassembles packets
4. The application layer recieves the packets and displays the information