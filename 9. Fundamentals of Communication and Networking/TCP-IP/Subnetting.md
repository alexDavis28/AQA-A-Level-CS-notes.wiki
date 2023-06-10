An [[IP address]] is split into two parts:
- A network identifier
- A host identifier

> [!Class and addressing]
> This description is specfic to [[classless addressing]]
> Not [[classful addressing]]

Every device on a network shares the same network identifier

Networks can be divded into smaller networks using [[subnet]]s
The network identifier can be found with a subnet mask
	Performing a binary AND on the subnet mask and the IP address will give the network identifier
![[Subnet mask image.png]]

The more [[bits]] given to the network identifier, the more subnets a network can have
The more bits given to the host identifier, the more different devices can be connected at the same time