<!DOCTYPE html>
<html><head></head>
<body>
<p><a href="https://github.com/ConnorEast/Tech-Journal/wiki/SEC%E2%80%90350-Enterprise-&-Net-Security"><< <i>Previous page</i></a></p>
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
<h3>Deliverable 4</h3>
<img src="https://github.com/user-attachments/assets/f15167c0-71c5-45f8-acaf-48d1cf4c0b83">
<h3>Deliverable 5</h3>
<img src="https://github.com/user-attachments/assets/46fa7c59-1a3e-44d8-8fdf-e9de3875b90e">
<h3>Deliverable 6</h3>
<img src="https://github.com/user-attachments/assets/58fbdc96-dde6-409b-ae46-32a674e4cc68">
<h3>Deliverable 7</h3>
<h4>Command:</h4>
<p>show configuration commands | grep -v "syslogglobal"\|:ntp\|:login\|:console\|:config\|:hw-id\|:loopback\|:contrack</p>
<table>
<tr><th>fw01-east</th><th><b>FW-mgmt01</b></th></tr>
<tr><td>
<ul>
<li>set interfaces ethernet eth0 address '10.0.17.132/24'</li>
<li>set interfaces ethernet eth0 description 'SEC350-WAN'</li>
<li>set interfaces ethernet eth0 hw-id '00:50:56:a1:3c:11'</li>
<li>set interfaces ethernet eth1 address '172.16.50.2/29'</li>
<li>set interfaces ethernet eth1 description 'SEC350-DMZ'</li>
<li>set interfaces ethernet eth1 hw-id '00:50:56:a1:27:b4'</li>
<li>set interfaces ethernet eth0 address '172.16.150.2/24'</li>
<li>set interfaces ethernet eth0 description 'SEC350-LAN'</li>
<li>set interfaces ethernet eth0 hw-id '00:50:56:a1:f5:40'</li>
<li>set nat source rule 10 description 'NAT FROM DMZ TO WAN'</li>
<li>set nat source rule 10 outbound-interface 'ETH0'</li>
<li>set nat source rule 10 source address '172.16.50.0/29'</li>
<li>set nat source rule 10 translation address 'masquerade'</li>
<li>set nat source rule 20 description 'NAT FROM DMZ TO WAN'</li>
<li>set nat source rule 20 outbound-interface 'ETH0'</li>
<li>set nat source rule 20 source address '172.16.150.0/24'</li>
<li>set nat source rule 20 translation address 'masquerade'</li>
<li>set protocols rip interface eth2</li>
<li>set protocols rip network '172.16.50.0/29'</li>
<li>set protocols static route 0.0.0.0/0 next-hop 10.0.17.2</li>
<li>set service dns forwarding allow-from 172.16.50.0/29</li>
<li>set service dns forwarding allow-from 172.16.150.0/24</li>
<li>set service dns forwarding listen-address '172.16.50.2'</li>
<li>set service dns forwarding listen-address '172.16.150.3'</li>
<li>set service dns forwarding listen-address '172.16.150.2'</li>
<li>set service dns forwarding system</li>
<li>set service ssh listen-address '0/0/0/0'</li>
<li>set system config-management commit-revisions '100'</li>
<li>set system conntrack modules ftp</li>
<li>set system conntrack modules h323</li>
<li>set system conntrack modules nfs</li>
<li>set system conntrack modules pptp</li>
<li>set system conntrack modules sip</li>
<li>set system conntrack modules sqlnet</li>
<li>set system conntrack modules tftp</li>
<li>set system console device ttyS0 speed '115200'</li>
<li>set system login user vyos authentication encrypted-password <b>[~~REDACTED~~]</b></li>
<li>set system login user vyos authentication plaintext-password ''</li>
<li>set system ntp server time1.vyos.net</li>
<li>set system ntp server time2.vyos.net</li>
<li>set system ntp server time3.vyos.net</li>
<li>set system name-server '10.0.17.2'</li>
<li>set system syslog global facility all level 'info'</li>
<li>set system syslog global facility protocols level 'debug'</li>
</ul>
</td><td>
<ul>
<li>set interfaces ethernet eth0 hw-id '00:50:56:a1:3a:2a'</li>
<li>set interfaces ethernet eth1 hw-id '00:50:56:a1:cc:4b'</li>
<li>set interfaces loopback lo</li>
<li>set system config-management commit-revisions '100'</li>
<li>set system conntrack modules ftp</li>
<li>set system conntrack modules h323</li>
<li>set system conntrack modules nfs</li>
<li>set system conntrack modules pptp</li>
<li>set system conntrack modules sip</li>
<li>set system conntrack modules sqlnet</li>
<li>set system conntrack modules tftp</li>
<li>set system console device ttyS0 speed '115200'</li>
<li>set system login user vyos authentication encrypted-password <b>[~~REDACTED~~]</b></li>
<li>set system login user vyos authentication plaintext-password ''</li>
<li>set system ntp server time1.vyos.net</li>
<li>set system ntp server time2.vyos.net</li>
<li>set system ntp server time3.vyos.net</li>
</ul>
</td></tr>
<br>
<br>
<hr>
<img src="https://github.com/user-attachments/assets/5e60b49f-0d39-472c-9490-b8bcfcd1ff6a">



</table>
</body>
</html>