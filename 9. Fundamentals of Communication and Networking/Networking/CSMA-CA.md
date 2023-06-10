Carrier sense multiple access with collision avoidance
A [[protocol]] used in [[Wireless networking]] to prevent data collisions when multiple devices communicate at the same time

#### Process
1. A device that is ready to transmit will listen to the network to check if it is idle
2. If so, the data is transmitted
3. If not, it waits for a random period of time before trying again - exponentially increasing the time each time

However, this does not eliminate the hidden node problem - where a device cannot see parts of a network that are communicating and so still sends the data
This is solved with the protocol [[CSMA-CA with RTS-CTS]]
