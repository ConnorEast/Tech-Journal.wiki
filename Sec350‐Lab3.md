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
<tr><td>delete system syslog host 172.16.50.5</td>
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
<tr><td><b>Jump SEC 350</b></td></tr>
<tr><td>cd /etc/netplan</td>
<td></td>
<td></td></tr>
<tr><td>vi 00-installer-config.yaml</td>
<td></td>
<td><img src="https://github.com/user-attachments/assets/aa0c1e8b-7234-40fe-9bb8-4d1a46c17be5"></td>
</tr>
<tr><td>sudo netplan apply</td>
<td></td>
<td></td></tr>
<tr><td>sudo hostnamectl set-hostname wazuh-East</td>
</table>

<h3>Deliverable:1</h3>
<img src="https://github.com/user-attachments/assets/f8a8c4e5-3cc2-4d8d-9bfa-049211a95b9b">
<h3>Deliverable 2: Web server connectivity</h3>
<img src="https://github.com/user-attachments/assets/11e4b817-57e4-4680-8c16-eb88fdcdeaa3">
<h3>Deliverable 3</h3>
<img src="https://github.com/user-attachments/assets/37b97cff-7938-417f-bc6b-f0161e2f4399">
<h4>Deliverable 4</h4>
<img src="https://github.com/user-attachments/assets/f15167c0-71c5-45f8-acaf-48d1cf4c0b83">


</body>
</html>