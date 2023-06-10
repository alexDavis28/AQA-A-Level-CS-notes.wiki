Dynamic Host Configuration Protocol

A [[protocol]] that automatically assigns [[IP address]]es
Frees up unused addresses
Still have some static, not dynamic addresses

#### Process
1. DHCPDiscover –On join broadcast to all on network asking for IP address on port 255 
2. DHCPOffer – Unicast response from DHCP server giving IP address 
3. DHCPRequest – device broadcasts confirmation 
4. DHCPACK – Unicast acknowledgment from DHCP Server