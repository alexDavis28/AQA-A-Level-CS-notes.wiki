NAT

Devices on private networks don't access [[The Internet]] directly
Another device provides NAT
Allows a single public [[IP address]] for any number of hosts with private IPs

#### Process
1. Translation device recieves a request
2. Records source and recipient [[socket]] for the request
3. Substitutes in it's own public IP address
4. Communicates with recipient on behalf of sender
5. Forwards responses back to the device that made the original request

Also provides [[port forwarding]]
