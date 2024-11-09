<!DOCTYPE html><html><head></head><body>
<h2> TCP </h2>
<img src="https://github.com/user-attachments/assets/ad035262-364d-4453-9827-794a8a97424e">
<h4>Features of TCP</h4>
<ul><li><b>Connection Oriented:</b> requires a connection for data transfer</li>
<li><b>Point-to-Point communication:</b> Each TCP connection has two end points</li>
<li><b>Complete Reliability:</b> Data received will be fully complete in the correct order</li>
<li><b>Full Duplex Communication:</b> Allows concurrent data flow between devices</li></ul>
<h4>3-Way Handshake</h4>
<ul><li>The 3-way handshake is, put simply, the establishment of a connection between server and browser for reliable use.</li></ul>
<h4>TCP 3-way handshake "Flags"</h4>
<ol><li><b>Syn:</b> The synchronize flag is set in the tcp header to allow for error handling. This should only be sent from the client.</li>
<li><b>Syn-Ack:</b> The Synchronize Acknowledgement should be set in the servers packet. It essentially states; "I acknowledge your syn, heres mine"</li>
<li><b>Ack:</b> The Client responds back to the server with the Servers sent ACK Number thus oppening the communication chain between server and client.</li></ol>
<h4>Sequence Numbers</h4>
<ul><li>32 bit number, Set by the client, used for data handling and packet organization. This number will increase by the amount of bytes sent.</li></ul>
<h4>Acknowledgement Numbers</h4>
<ul><li>32 bit number, Set by the Server, used for data handling and packet organization. This number will increase by the amount of bytes sent.</li></ul>
<h4>TCP Window Size</h4>
<ul><li>A number set between 0 & 65,000. Used for data handling </li></ul>
<h4>TCP Sliding Window</h4>
<ul><li>However many bytes are set in the window size is how many bytes of data the device will be accepted in packets attempting to transfer to the source</li></ul>
<h4>TCP Zero Window</h4>
<ul><li>If the window is set to zero, any and all data packets will be dropped upon arrival. A response will be sent notifing the source that its packet was seen but was dropped.</li></ul>
<h4>TCP Retransmission</h4>
<ul><li>If the source does not receive a response within the time allotted by the stop watch then the source will resend the previously sent packet.</li></ul>
<hr>
<h2>UDP</h2>
<img src="https://github.com/user-attachments/assets/4e987766-b775-4a70-a658-1fd34632f283">
<h4>Applications using udp</h4>
<ul><li>Streaming platforms, DHCP/DNS request/reply exchanges</li></ul>
<h4>Layer 4 multiplexing/de-multiplexing</h4>
<ul><li><b>MultiPlexing:</b> Multi-socket communication allowing for data transferance in both directions. Uses an ephemeral port as well as the port which is used for the specific task IE:80[HTMl], 8006[Proxmox]. The same ip can both recieve and send packets using seperate ports.</li>
<li><b>De-Multiplexing:</b> Seperates data which has been combined by multiplexing into individual datastreams.</li></ul>
<h4>Layer 4 ports</h4>
<ul>
<li>Most common APPs are on port #’s 0:1023</li>
<li>Registered Ports are between 1024:49151</li>
<li>Private/Dynamic Ports that can be used are 49152:65535</li>
</ul>
<h4>Sockets</h4>
<ul><li>Sockets are when an IP Port pair has been established. 192.168.2.5:80 [Website on IP], 192.168.2.5:8006 [Base proxmox server], et;all</li></ul>
<h4>UDP Header</h4>
<ul><li><b>Source Port:</b> Where does the packet come from? [2 bytes/16bits]</li>
<li><b>Destination Port:</b> Where is the packet going to? [2 bytes/16bits]</li>
<li><b>Length:</b> How big is the packet? [2 bytes/16bits]</li>
<li><b>Checksum</b> Checks for errors. [2 bytes/16bits]</li>
<li><b>Data:</b> What is sent in the packet</li></ul>
<hr>
<h2>DHCP</h2>
<h4>Operation phases</h4>
<ul>
<li><b>Discover:</b> Client Uses a broadcast [IP:"255.255.255.255"] to locate the DHCP server (67)</li>
<li><b>Offer:</b> Server sees the broadcast and offers an IP [sent to "source MAC"] from its range (68)</li>
<li><b>Request:</b> Client responds with a "yes I want that address" (67)</li>
<li><b>Acknowledge:</b> Server Acknowledges the IP assignment and leases it to the device (68)</li>
<li><b>DHCP Pack:</b> Server Acknowledges renewal requests.</li>
</ul>
<h4>DORA</h4>
<div> 
<p><b><i>Discover Packet: </i></b></p>
<p>> Layer 2: Ethernet → DST: ff:ff:ff:ff:ff:ff</p>
<p>> Layer 3: IP → 0.0.0.0; DST: 255:255:255:255</p>
<p>> Layer 4: UDP  → Port 68 (client), Port 67 (Server)</p>
<p>> Layer 5: DHCP → Option 53, DHCP:Discover (1)</p>
<p><b><i>Offer Packet: </i></b></p>
<p>> Layer 2: Ethernet → DST: 00:0c:29:59:fd:21</p>
<p>> Layer 3: IP → src:[DHCP-IP], dst: [Offered-IP]</p>
<p>> Layer 4: UDP  → Port 67 (Server)</p>
<p>> Layer 5: DHCP → Option 53, DHCP:Offer (2) [BootP Info]</p>
<p><b><i>Request Packet: </i></b></p>
<p>> Layer 2: Ethernet → DST: ff:ff:ff:ff:ff:ff</p>
<p>> Layer 3: IP → 0.0.0.0; DST: 255:255:255:255</p>
<p>> Layer 4: UDP  → Port 68 (client)</p>
<p>> Layer 5: DHCP → Option 53, DHCP:Request (3)</p>
<p><b><i>Acknowledge Packet: </i></b></p>
<p>> Layer 2: Ethernet → DST: ff:ff:ff:ff:ff:ff</p>
<p>> Layer 3: IP → src:[DHCP-IP], dst: [Offered-IP]</p>
<p>> Layer 4: UDP  → Port 67 (Server)</p>
<p>> Layer 5: DHCP → Option 53, DHCP:Acknowledge (4)</p>
</div>
<h4>DHCP Leases</h4>
<ul><li>DHCP leases are the TTL of DHCP. Essentially they force reconnection between client and server every [insert specified time here]. IF the Lease runs out; the device will no longer be able to use the specified IP given to it</li></ul>
<h4>DHCP Renewal and Rebinding</h4>
<ul><li><b>DHCP Renewal:</b> Uses DHcP Request & DHCP Pack </li>
<li><b>DHCP Rebinding: </b> After 50% of the lease period [T1] renewal requests begin. If it does not here back by 87.5% of the lease period [T2] it will increase frequency of renewal requests</li></ul>
<h4>Parsing DHCP headers</h4>
<ul>
<li>OpCode: Indicates whether the packet is a request or a reply</li>
<li>Hardware Type: The type of hardware address</li>
<li>Hardware Length:The length of the hardware address</li>
<li>Hops: Used by relay agents to assist in finding a DHCP server</li>
<li>Transaction ID: A random number to pair requests with responses</li>
<li>Seconds Elapsed: Seconds since the client first requested an address from the DHCP server</li>
<li>Flags: The types of traffic the DHCP client can accept (unicast, broadcast, and so on)</li>
</ul>
<hr>
<h2>DNS</h2>
<h4>Address Resolution</h4>
<ul><li></li></ul>
<h4>DNS Hierarchy / Levels</h4>
<ol><li><b>Root:</b> Highest on the hierarchy, has all top-level domains cached for communication.</li>
<li><b>Top-level-domain:</b> Second highest on the hierarchy, has all Authoritative domains cached for its sect [.edu/.com./.gov/et;all]</li>
<li><b>Authoritative Servers:</b> The final item in the hierarchy, contains specific DNS records which are stored and saved laterally between servers for higher reliability.</li></ol>
<h4>Role of Resource Records</h4>
<ul><li>Contains the information neccessary to resolve a named address. Includes: Domain Name [FQDN], Type [A,AAAA, et;all], TTL, and Value [IP]</li></ul>
<h4>Iterative and Recursive Queries</h4>
<ol><li><b>Iterative:</b> DNS query sent from client to root which then searches for DNS information, from each Authoratative server in the specified domain, before returning it to the client</li>
<li><b>Recursive:</b> DNS queries root. Root responds "I don't know ask this server". Source queries server and gets the response "I dont know ask my neighbor". This occurs until an answer has been found.</li></ol>
<hr>
<h2>VLAN</h2>
<h4>Access/Trunk Ports</h4>
<ul><li><b>Access Ports: </b> these ports only allow for data transfer from a specific IP/VLAN interface </li>
<li><b>Trunk ports:</b> These ports allow for communication between multiple vlans/IP spaces over a single crossover/serial connection.</li></ul>
<h4>Communication between vlans</h4>
<ul><li>VLANs, unless otherwise specified, should not be accessible to one another. A device on VLAN 10 should not be able to communicate with a device on VLAN 30.</li></ul>
<hr>



</body></html>