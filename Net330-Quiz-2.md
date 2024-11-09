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
<li></li>
<li></li>
</ul>
<h4>AS Numbers</h4>
<ul>
<li></li>
<li></li>
</ul>
<h4>BGP General Operation</h4>
<ul>
<li></li>
<li></li>
</ul>
<h4>BGP Peering</h4>
<ul>
<li></li>
<li></li>
</ul>
<h4>PATH vector VS DISTANCE vector protocol</h4>
<ul>
<li></li>
<li></li>
</ul>
<h4>BGP Best Path Algorithm</h4>
<ul>
<li></li>
<li></li>
</ul>
<h4>General configuration Steps</h4>
<ul>
<li></li>
<li></li>
</ul>
<hr>
<h2>Network Address Translation (NAT)</h2>
<h4>NAT definition:</h4>
<ul>
<li></li>
<li></li>
</ul>
<h4>NAT use cases:</h4>
<ul>
<li></li>
<li></li>
</ul>
<h4>Ip Masquerading</h4>
<ul>
<li></li>
<li></li>
</ul>
<h4>Types of NAT</h4>
<ul>
<li></li>
<li></li>
</ul>
<hr>
<h2>Zoning</h2>
<h4>Reasons to Segment a network</h4>
<ul>
<li></li>
<li></li>
</ul>
<h4>Least privilege</h4>
<ul>
<li></li>
<li></li>
</ul>
<h4>Router ACLs as Defense</h4>
<ul>
<li></li>
<li></li>
</ul>
<h4>Layer 4 firewalls</h4>
<ul>
<li></li>
<li></li>
</ul>
<h4>Layer 7 Firewalls</h4>
<ul>
<li></li>
<li></li>
</ul>
<h4>Network Zoning Goals</h4>
<ul>
<li></li>
<li></li>
</ul>
<hr>


</body></html>
