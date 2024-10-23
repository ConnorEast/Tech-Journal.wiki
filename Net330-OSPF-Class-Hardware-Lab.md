<!DOCTYPE html>
<html>
<body>
<div><h1>~~ Network Protocol 330: ~~</h1>
<h3>Lab 8-1A OSPF Class Hardware Lab</h3></div>
<hr>
<h3><b>Network Diagram</b></h3>
<img width="329" alt="image" src="https://github.com/user-attachments/assets/a6d5fa43-9c9f-4a17-a29c-5f384b8b518e">
<table><tr><th>VLAN</th>
<th>Network Name</th>
<th>Net Address</th>
<th>Subnet</th>
<th>Slash</th>
<th>Default</th>
<th>Gateway Router </th></tr>
<tr><td>100</td>
<td>Border to DC</td>
<td>10.17.1.0</td>
<td>255.255.255.248</td>
<td>/29</td>
<td>10.17.1.1</td>
<td>Border</td></tr>
<tr><td>110</td>
<td>East-Router2 to DC</td>
<td>10.17.1.20</td>
<td>255.255.255.252</td>
<td>/30</td>
<td>10.17.1.21</td>
<td>East-Router</td></tr>
<tr><td>120</td>
<td>DC to WestRouter</td>
<td>10.17.1.32</td>
<td>255.255.255.252</td>
<td>/30</td>
<td>10.17.1.33</td>
<td>Data Center Router</td></tr>
<tr><td>130</td>
<td>East</td>
<td>10.17.20.0</td>
<td>255.255.255.0</td>
<td>/24</td>
<td>10.17.20.1</td>
<td>East Router</td></tr>
<tr><td>140</td>
<td>West</td>
<td>10.17.40.0</td>
<td>255.255.255.0</td>
<td>/24</td>
<td>10.17.40.1</td>
<td>West Router</td></tr>
</table>
<hr>
<h2><b>DataCenter Notes</b></h2>
<div><i>This section doesn't function in the lab in packet tracer due to the fact that the router doesn't have switching functionality. The IP's must be assigned via ports for the packet tracer lab.</i></div>
<h3><b>Cli Commands:</b></h3>
<h3><i>- Section 1: Define Vlans</i></h3>
<table><tr>
<td>(Config-if)#</td>
<td><ol><li>Ip address 10.17.1.2/29</li>
<li>Ip address 10.17.1.22/30</li>
<li>Ip address 10.17.1.33/30</li></ol></td></tr><tr>
<td>(Config-if)#</td>
<td>No shut</td></tr></table>
<h3><i>- Section 2: Interface Setup</i></h3>
<table><tr>
<td>(config)#</td>
<td>Interface ge1/0/1</td>
<td>Switchport access vlan 100</td></tr><tr>
<td>(config)#</td>
<td>Interface ge1/0/2</td>
<td>Switchport access vlan 110</td></tr><tr>
<td>(config)#</td>
<td>Interface ge1/0/3</td>
<td>Switchport access vlan 120</td></tr>
</table>
<h3><i>- Section 3: OSPF Setup</i></h3>
<table>
<tr><td>Switch(config)#</td>
<td>router ospf 1</td></tr>
<tr><td>Switch(config-router)#</td>
<td>network 10.17.1.1 0.0.0.7 area 0
</td></tr><tr>
<td>Switch(config-router)#</td><td>network 10.17.1.20 0.0.0.3 area 0</td></tr><tr>
<td>Switch(config-router)#</td><td>10.17.1.32 0.0.0.3 area 0</td></table>
<h2><b>East/West Router</b></h2>
<p>Step 1: Select the port interfaces which will be plugged in and set them equal to their respective and set their port interfaces = to the default gateway. Examples: East Router FA0/0 = IP address 10.17.1.21.</p>
<p>Step 2: Confirm each interface is set to no shut</p>
<p>Step 3: Configure OSPF using the NET ID and the reversed Subnet mask: Example - Network 10.17.1.21  0.0.0.7 area 0</p>
<hr>
<h2>Notes for other students:</h2>
<p>The original cabling is not correctly done in the original packet tracer file. As such confirm that the correct ether/fa port is connected to each machine. This can be done by hovering over the connector.</p>
<p>In the table where it lists the Network address. The first address should be set on the main device. For instance where it says "East-Router2 to DC" the East router IP should be 10.17.1.21 while the DC address for the connected port should be 10.7.1.22</p>
<p>Setting up OSPF on west router requires the network address of the systems on the west router 10.7.40.0/24 and that of the DC 10.7.32 /30. The command syntax would be the same as what is used on the DC server</p>
</body>
</html>