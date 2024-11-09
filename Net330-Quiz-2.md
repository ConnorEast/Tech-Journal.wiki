<!DOCTYPE html>
<html><head></head><body>

<h2>Hierarchical Internetworking Model</h2>
<img src="https://github.com/user-attachments/assets/b6de9275-d445-4e97-8013-ff7aa93bdc6a">

<h4>Access(Edge Layer) [Layer 2]</h4>
<ul><li>Handles communication between devices on the same network + Broadcasts.</li></ul>
<ol>
<li>Handles: VLANS</li>
<li>Switching Platforms</li>
<li>Laptops/Computers</li>
</ol>
<h4>Distribution Layer [Layer 3]</h4>
<ul><li>The main goal of this layer is to facilitate routing, filter and Qos Policy execution</li></ul>
<ol>
<li>Handled by Multi-Layer Switched</li>
<li>handles cabling to ACCESS from core</li>
<li>Switches</li>
</ol>
<h4>Core Layer [Layer 2]</h4>
<ul><li>High Speed, High Redundancy Forwarding, doesn't require significan configuration</li></ul>
<ol>
<li>Handles Dumb Switches;</li>
<li>Handles data flow from border to distribution.</li>
</ol>
<h4>Border Layer [Layer 3+]</h4>
<ul><li>This section connects to ISP's for internet access.</li></ul>
<ol>
<li>Routers,</li>
<li>Firewalls / Security Devices,</li>
<li>Load Balancers,</li>
</ol>
<hr>

<h2>Interior Routing with OSPF</h2>
<h4>Routing VS Forwarding</h4>
<ul>
<li><b>Routing:</b> The proccess of creating and maintaining a routing table of the internal network topology [hop Count, Shortest path, IP, et;all]</li>
<li><b>Forwarding:</b>The proccess of using the routing table to transfer packets from one device to another. In other words, we are executing routing via forwarding.</li>
</ul>
<h4>IP Routing - Longest Match</h4>
<ul>
<li>Longest Match is used to determine the most specific route possible for proper forwarding. An item on the 192.168.1.0 network would rather use 192.178.1.0/24 then 192.178.0.0/26</li>
</ul>
<h4>IP Forwarding</h4>
<ul>
<li>Upon packet recieval the destination address is inspected and matched via interface information to determine internal or external usage. The routing table is checked to confirm longest-match before the route is chosen and the item is forwarded based on the next-hop mac address or it is forwarded to the default route.</li>
</ul>
<h4>Routing / Forwarding tables</h4>
<ul>
<li><b>Routing Table:</b> [Layer 3] Destination Network, Subnet, next Hop, prefered path, Route/Protocol</li>
<li><b>Forwarding Table:</b> [Layer 2] Destination Network, Next Hop, Mac Address, Outgoing interface</li>
</ul>
<h4>IGB VS EGP</h4>
<ul>
<li><b>Interior Gateway Protocol [IGP]:</b> Used when attempting to create a internal routing table. Used in controlled enviornments. Examples: OSPF & rip</li>
<li><b>Exterior Gateway Protocol [EGP]:</b> Used when connecting to the outside network IE: Internet/ISP. Routes traffic through external Autonomous systems [AS].</li>
</ul>
<h4>Dynamic IGP Types</h4>
<ul>
<li><b>Distance Vector Protocol:</b> DVP's rely almost solely on hop count to determine the correct path accrossed a network. Example: RIP</li>
<li><b>Link State Protocol:</b> LSP's rely on finding the shortest path possible, IE transfer speed. Example: OSPF</li>
</ul>
<h4>OSPF Basics</h4>
<ul>
<li>Not enough information to understand the concept of basic.</li>
</ul>
<h4>OSPF Area</h4>
<ul>
<li>OSPF Area simply states, if your on a network located in Area X; any and all traffic must be confirmed against the X table. Routers on Area 0 can only locate other items on Area 0. Area 1 would be inaccessible to every area but 1.</li>
</ul>
<hr>
<h2>Exterior Routing with BGP</h2>
<h4>Autonomous System</h4>
<ul>
<li>A collection of IP routing prefixes under a single administrative entity which has a defined routing policy.</li>
</ul>
<h4>AS Numbers</h4>
<ul>
<li>An IANA assigned identification number, up to 32 bits, for use in BGP routing.</li>
</ul>
<h4>BGP General Operation</h4>
<ul>
<li>BGP Neighbors, known as peers, are manually configured between routers. It features the creation of a TCP session on port 179. Every 60 seconds a 19-byte keep-alive message is sent out to maintain connections. BGP is unique as it uses TCP.</li>
</ul>
<h4>BGP Peering</h4>
<ul>
<li>Peers must have their ISP’s linked using an external link</li>
<li>Allows for multi-homed networks,</li>
<li>Advertisements for your AS will occur through peers.</li>
<li>Other Routers pick the best “path” to your network</li>
</ul>
<h4>PATH vector VS DISTANCE vector protocol</h4>
<ul>
<li>Path Vector uses the entire route to ensure packets make it to their destination. See BGP Best Path Algorithm below</li>
</ul>
<h4>BGP Best Path Algorithm</h4>
<ul>
<li>BGP route selection uses the following attributes: Weight, Local, Shortest Path, Lowest Origin, Lowest Multi-Exit Discriminator</li>
</ul>
<h4>General configuration Steps</h4>
<ol>
<li>enable BGP</li>
<li>Set the AS number on your router</li>
<li>Set the neighbor port IP and the AS number</li>
<li>Confirm same configuration has been done on the opposing AS.</li>
<li>Set the internal network space if applicable.</li>
<li>Test Network traffic and confirm network functionality between both AS</li>
</ol>
<hr>
<h2>Network Address Translation (NAT)</h2>
<h4>NAT definition:</h4>
<ul>
<li>a layer 3 protocol which focuses on translating and remapping private to public ip spaces. Nat primarily is used in conjunction with VPNs. The headers change would be that of the layer 4 & 3 layer headers.</li>
</ul>
<h4>NAT use cases:</h4>
<ul>
<li>Security: Reduces front facing applications while allowing for internal to external IP conversion and conversations.</li>
<li>VPN Connections</li>
<li>Network remapping</li>
</ul>
<h4>Ip Masquerading</h4>
<ul>
<li></li>
<li></li>
</ul>
<h4>Types of NAT</h4>
<ul>
<li><b>Static Nat:</b> maps a single IP to a public IP.</li>
<li><b>Dynamic Nat:</b> Maps multiple ip address to a pool of public ip addresses</li>
<li><b>Pat [Port Access Translation]:</b> Allows for individuals to be able to access internal resources through the use of the companies IP in conjunction with the port number for said resource.</li>
</ul>
<hr>
<h2>Zoning</h2>
<h4>Reasons to Segment a network</h4>
<ul>
<li>Reduces BroadCast Traffic</li>
<li>Decreases traffic to internal networks</li>
<li>Application of least priviledge</li></ul>
<h4>Least privilege</h4>
<ul><li>Individuals should have the bare minimum permissions / access in order to complete their jobs. Someone in sales doesn't need access to the entirety of the companies financial documentation</li></ul>
<h4>Router ACLs as Defense</h4>
<ul><li>Used for blocking traffic from broadcasts, DHCP, Multicast, Private IP’s, Internal Network IP’s, Unencrypted protocol [Telnet, FTP, rsh, echo, MS Networking].</li></ul>
<h4>Layer 4 firewalls</h4>
<ul><li>Layer 4 firewalls Allows for internal and external network traffic over only specific ports. </li></ul>
<h4>Layer 7 Firewalls</h4>
<ul>
<li>Layer 7 Firewalls allows for you to block specific URL's/DNS sites. This can be good for decreasing traffic to risky channels</li>
</ul>
<h4>Network Zoning Goals</h4>
<ul>
<li>simplification of the rule set for ease of Admin access, Services, and User Access. </li>
<li>improves troubleshooting capabilities, incident response, and improves intrusion prevention and monitoring.</li>
</ul>
<hr>


</body></html>
