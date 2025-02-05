<!DOCTYPE html>
<html><head></head>
<body>
<table><tr>Command<th></th><th>Section</th><th>Purpose</th></tr>
<tr><td><b>Firewall commands</b></td></tr>
<tr><td>configure</td>
<td>Fw01</td>
<td></td></tr>
<tr><td>set nat source rule 30 description "MGMT TO WAN"</td>
<td>Fw01 > Edit</td>
<td></td></tr>
<tr><td>set nat source rule 30 outbound-interface eth0</td>
<td>Fw01 > Edit</td>
<td></td></tr>
<tr><td>set nat source rule 30 source address 172.16.200.0/28</td>
<td>Fw01 > Edit</td>
<td></td></tr>
<tr><td>set nat source rule 30 translation address masquerade</td>
<td>Fw01 > Edit</td>
<td></td></tr>
<tr><td>set service dns forwarding listen-address 172.16.200.2</td>
<td>Fw01 > Edit</td>
<td></td></tr>
<tr><td>set protocols rip interface eth2</td>
<td></td>
<td></td></tr>
<tr><td>set protocols rip network 172.16.50.0/29</td>
<td></td>
<td></td></tr>
<tr><td>commit save</td>
<td>Fw01 > Edit</td>
<td></td></tr>
<tr><td><b>MANAGEMENT FIREWALL</b></td></tr>
<tr><td>configure</td>
<td>fw-mgmt01</td>
<td></td></tr>
<tr><td>set system host-name fw-mgmt01</td>
<td></td>
<td></td></tr>
<tr><td>set interfaces ethernet eth0 description sec350-lan</td>
<td></td>
<td></td></tr>
<tr><td>set interfaces ethernet eth1 description sec350-mgmt</td>
<td></td>
<td></td></tr>
<tr><td>set interfaces ethernet eth0 address 172.16.150.3/24</td>
<td></td>
<td></td></tr>
<tr><td>set interfaces ethernet eth1 address 172.16.200.2/28</td>
<td></td>
<td></td></tr>
<tr><td>set protocols static route 0.0.0.0/0 next-hop 172.16.150.2</td>
<td></td>
<td></td></tr>
<tr><td>set nat source rule 30 description "MGMT-LAN"</td>
<td></td>
<td></td></tr>
<tr><td>set nat source rule 30 outbound-interface eth0</td>
<td></td>
<td></td></tr>
<tr><td>set nat source rule 30 source address 172.16.200.0/28</td>
<td></td>
<td></td></tr>
<tr><td>set service dns forwarding listen-address 172.16.200.2</td>
<td></td>
<td></td></tr>
<tr><td>set nat source rule 30 translation address masquerade</td>
<td></td>
<td></td></tr>
<tr><td>set service dns forwarding allow-from 172.16.200.0/24</td>
<td></td>
<td></td></tr>
<tr><td>set system name-server 172.16.150.2</td>
<td></td>
<td></td></tr>
<tr><td>set protocols rip interface eth0</td>
<td></td>
<td></td></tr>
<tr><td>set protocols rip network '172.16.200.0/28'</td>
<td></td>
<td></td></tr>
<tr><td>commit save</td>
<td></td>
<td></td></tr>
<tr><td></td>
<td></td>
<td></td></tr>
<tr><td></td>
<td></td>
<td></td></tr>
<tr><td></td>
<td></td>
<td></td></tr>
<tr><td>commit save</td>
<td></td>
<td></td></tr>
<tr><td></td>
<td></td>
<td></td></tr>
<tr><td></td>
<td></td>
<td></td></tr>
<tr><td></td>
<td></td>
<td></td></tr>
<tr><td></td>
<td></td>
<td></td></tr>
<tr><td></td>
<td></td>
<td></td></tr>

</table>

<h3>Deliverable:1</h3>
<img src="https://github.com/user-attachments/assets/f8a8c4e5-3cc2-4d8d-9bfa-049211a95b9b">
<h3>Deliverable 2: Web server connectivity</h3>
<img src="https://github.com/user-attachments/assets/11e4b817-57e4-4680-8c16-eb88fdcdeaa3">

</body>
</html>