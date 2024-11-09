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
<ul><li><b>MultiPlexing:</b> </li>
<li><b>De-Multiplexing:</b> </li></ul>
<h4>Layer 4 ports</h4>
<ul>
<li>Most common APPs are on port #’s 0:1023</li>
<li>Registered Ports are between 1024:49151</li>
<li>Private/Dynamic Ports that can be used are 49152:65535</li>
</ul>
<h4>Sockets</h4>
<ul><li></li></ul>
<h4>UDP Header</h4>
<ul><li></li></ul>
<hr>
<h2>DHCP</h2>
<h4>Operation phases</h4>
<ul><li></li></ul>
<h4>DORA</h4>
<ul><li></li></ul>
<h4>DHCP Leases</h4>
<ul><li></li></ul>
<h4>DHCP Renewal and Rebinding</h4>
<ul><li></li></ul>
<h4>Parsing DHCP headers</h4>
<ul><li></li></ul>
<hr>
<h2>DNS</h2>
<h4>Address Resolution</h4>
<ul><li></li></ul>
<h4>DNS Hierarchy / Levels</h4>
<ol><li></li>
<li></li>
<li></li></ol>
<h4>Role of Resource Records</h4>
<ul><li></li></ul>
<h4>Iterative and Recursive Queries</h4>
<ol><li></li>
<li></li></ol>
<h4>Parsing DNS requests & Response</h4>
<ul><li></li></ul>
<hr>
<h2>VLAN</h2>
<h4>Access/Trunk Ports</h4>
<ul><li></li>
<li></li></ul>
<h4>Communication between vlans</h4>
<ul><li></li></ul>
<h4>Configuring Vlans</h4>
<ul><li></li></ul>
<hr>
<div>
<h2>General info:</h2>
<ul>
<li><b>Fin-ACK: </b>Sent when closing a three way handshake.</li>






</ul>
</div>

</body></html>