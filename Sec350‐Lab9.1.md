<html><head></head><body>
<h2>Adhoc VPN with SSH</h2>
<h3>Task overview</h3>
<span>This project is a large-scale project which requires the installation of new firewall accounts, RDP integration and external accessibility for a individual for MGMT02 Access from the WAN. This needs to be secured with multiple forms of authentication add needs to use a Local admin account. </span>
<h3>Goals:</h3>
<ul>
<li>Enable RDP on MGMT02: <a href="">source</a></li>
<li>Create named local Admin account: <a href="">source</a></li>
<li>Create DMZ->LAN rules for RDP [Source port: 3389]: <a href="">source</a></li>
<li>Create LAN->MGMT rules for RDP [Source port: 3389]: <a href="">source</a></li>
<li>Transfer SSH from Wan DFGW to connect to mgmt02: <a href="https://github.com/DefiantCoder/Tech-Journals/wiki/SEC-350-Lab-9.1-----*-RDP-over-SSH-*">source</a></li>
</ul>
<hr><br>
<h3>Configuration</h3>
<p><b>Step 1:</b> On MGMT02 enable "Remote Desktop through settings"</p>
<img src="https://github.com/user-attachments/assets/3593f4e7-61b5-4780-8047-6df0e7962747">
<p><b>Step 2:</b> Go to the MGMT02 Firewall and add port rules for 3398</p>
<img src="https://github.com/user-attachments/assets/851d230c-e719-48b7-a8c8-1cee500f3013">
<img src="https://github.com/user-attachments/assets/60e1d6a4-204f-46ea-88bc-5b95748ef87c">
<p><b>Step 3:</b> Create a named user.</p>
<span>The named user already exists</span>
<p><b>Step 4:</b> Vyos Rules Interface</p>
<table><tr><th>Interface</th><th>Command</th></tr>
<tr><th>edge02: DMZ <-> LAN</th><td>
<ul><li>set firewall name DMZ-to-LAN rule 10 action accept</li>
<li>set firewall name DMZ-to-LAN rule 10 description "RDP to LAN"</li>
<li>set firewall name DMZ-to-LAN rule 10 destination address 172.16.150.3</li>
<li>set firewall name DMZ-to-LAN rule 10 destination port 3389</li>
<br><br><tr><th>Nat Rules</th><td>
<li>set nat destination rule 20 inbound-interface eth0</li>
<li>set nat destination rule 20 translation address 172.16.150.3</li>
<li>set nat destination rule 20 protocol tcp</li>
<li>set nat destination rule 20 translation port 3389</li>
<li>set nat destination rule 20 destination port 3389</li>
</ul>
</td>
</tr>
<tr><th>edge02: LAN <-> MGMT</th><td>
<ul><li>set firewall name LAN-to-MGMT rule 10 action accept</li>
<li>set firewall name LAN-to-MGMT rule 10 protocol tcp</li>
<li>set firewall name LAN-to-MGMT rule 10 destination port 3389</li>
<li>set firewall name LAN-to-MGMT rule 10 source address 172.16.150.0/24</li>
<li>set firewall name LAN-to-MGMT rule 10 destination address 172.16.200.11</li>
<tr><th>Nat Rules</th><td>
<li>set nat destination rule 10 inbound-interface eth0</li>
<li>set nat destination rule 10 translation address 172.16.200.11</li>
<li>set nat destination rule 10 protocol tcp</li>
<li>set nat destination rule 10 translation port 3389</li>
<li>set nat destination rule 10 destination port 3389</li>
</ul>
</td>
</tr>
</table>

<h3>Deliverable 1:</h3>

<span>this should be a google drive based video that illustrates your successful RDP connection and that shows your SSH command [putty or openssh].  Make sure to document this because it is a commonly used method to access windows systems via an SSH jump box.
</span>


<h3>Images:</h3>
<h4>Command: <i>ssh -v -N -L 3390:172.16.200.11:3389 connor@10.0.17.132</i></h4>
<img src="https://github.com/user-attachments/assets/50061a5c-bbfa-46ec-8335-5b9e745ffd47">
<img src="https://github.com/user-attachments/assets/db3b6158-02a6-471e-94db-54e2b9ffd80f">
</body></html>

<hr>
##  Edge Firewall Following RDP 
<br> vyos@edge-east:~$ show configuration commands | grep -v "syslogglobal"\|ntp\|login\|console\|config\|hw-id\|loopback\|contrack  
<br>set firewall name DMZ-to-LAN default-action 'drop'  
<br>set firewall name DMZ-to-LAN enable-default-log  
<br>set firewall name DMZ-to-LAN rule 1 action 'accept'  
<br>set firewall name DMZ-to-LAN rule 1 state established 'enable'  
<br>set firewall name DMZ-to-LAN rule 10 action 'accept'  
<br>set firewall name DMZ-to-LAN rule 10 destination address '172.16.200.11'  
<br>set firewall name DMZ-to-LAN rule 10 destination port '3389,3390'  
<br>set firewall name DMZ-to-LAN rule 10 protocol 'tcp_udp'  
<br>set firewall name DMZ-to-LAN rule 10 source address '172.16.50.4'  
<br>set firewall name DMZ-to-LAN rule 20 action 'accept'  
<br>set firewall name DMZ-to-LAN rule 20 destination address '[172.16.150.0/24](http://172.16.150.0/24)'  
<br>set firewall name DMZ-to-LAN rule 20 source address '172.16.50.4'  
<br>set firewall name DMZ-to-WAN default-action 'drop'  
<br>set firewall name DMZ-to-WAN enable-default-log  
<br>set firewall name DMZ-to-WAN rule 1 action 'accept'  
<br>set firewall name DMZ-to-WAN rule 1 state established 'enable'  
<br>set firewall name LAN-to-DMZ default-action 'drop'  
<br>set firewall name LAN-to-DMZ enable-default-log  
<br>set firewall name LAN-to-DMZ rule 1 action 'accept'  
<br>set firewall name LAN-to-DMZ rule 1 state established 'enable'  
<br>set firewall name LAN-to-DMZ rule 10 action 'accept'  
<br>set firewall name LAN-to-DMZ rule 10 destination address '172.16.50.3'  
<br>set firewall name LAN-to-DMZ rule 10 destination port '80,443'  
<br>set firewall name LAN-to-DMZ rule 10 protocol 'tcp'  
<br>set firewall name LAN-to-DMZ rule 10 source address '[172.16.150.0/24](http://172.16.150.0/24)'  
<br>set firewall name LAN-to-DMZ rule 20 action 'accept'  
<br>set firewall name LAN-to-DMZ rule 20 destination address '[172.16.50.0/29](http://172.16.50.0/29)'  
<br>set firewall name LAN-to-DMZ rule 20 destination port '22'  
<br>set firewall name LAN-to-DMZ rule 20 protocol 'tcp'  
<br>set firewall name LAN-to-DMZ rule 20 source address '172.16.150.10'  
<br>set firewall name LAN-to-DMZ rule 30 action 'accept'  
<br>set firewall name LAN-to-DMZ rule 30 destination address '172.16.50.4'  
<br>set firewall name LAN-to-DMZ rule 30 destination port '1514,1515'  
<br>set firewall name LAN-to-DMZ rule 30 protocol 'tcp'  
<br>set firewall name LAN-to-DMZ rule 40 action 'accept'  
<br>set firewall name LAN-to-DMZ rule 40 destination address '172.16.50.4'  
<br>set firewall name LAN-to-DMZ rule 40 destination port '443'  
<br>set firewall name LAN-to-DMZ rule 40 protocol 'tcp'  
<br>set firewall name LAN-to-WAN enable-default-log  
<br>set firewall name LAN-to-WAN rule 1 action 'accept'  
<br>set firewall name WAN-to-DMZ default-action 'drop'  
<br>set firewall name WAN-to-DMZ enable-default-log  
<br>set firewall name WAN-to-DMZ rule 1 action 'accept'  
<br>set firewall name WAN-to-DMZ rule 1 state established 'enable'  
<br>set firewall name WAN-to-DMZ rule 10 action 'accept'  
<br>set firewall name WAN-to-DMZ rule 10 description 'access to web'  
<br>set firewall name WAN-to-DMZ rule 10 destination address '172.16.50.3'  
<br>set firewall name WAN-to-DMZ rule 10 destination port '80,443'  
<br>set firewall name WAN-to-DMZ rule 10 protocol 'tcp'  
<br>set firewall name WAN-to-DMZ rule 20 action 'accept'  
<br>set firewall name WAN-to-DMZ rule 20 description 'SSH to jump'  
<br>set firewall name WAN-to-DMZ rule 20 destination address '172.16.50.4'  
<br>set firewall name WAN-to-DMZ rule 20 destination port '22'  
<br>set firewall name WAN-to-DMZ rule 20 protocol 'tcp'  
<br>set firewall name WAN-to-LAN default-action 'drop'  
<br>set firewall name WAN-to-LAN enable-default-log  
<br>set firewall name WAN-to-LAN rule 10 action 'accept'  
<br>set firewall name WAN-to-LAN rule 10 state established 'enable'  
<br>set firewall name WAN-to-LAN rule 10 state related 'enable'  
<br>set interfaces ethernet eth0 address '[10.0.17.132/24](http://10.0.17.132/24)'  
<br>set interfaces ethernet eth0 description 'SEC350-WAN'  
<br>set interfaces ethernet eth0 hw-id '00:50:56:a1:aa:d0'  
<br>set interfaces ethernet eth1 address '[172.16.50.2/29](http://172.16.50.2/29)'  
<br>set interfaces ethernet eth1 description 'SEC350-DMZ'  
<br>set interfaces ethernet eth1 hw-id '00:50:56:a1:2d:a5'  
<br>set interfaces ethernet eth2 address '[172.16.150.2/24](http://172.16.150.2/24)'  
<br>set interfaces ethernet eth2 description 'SEC350-LAN'  
<br>set interfaces ethernet eth2 hw-id '00:50:56:a1:d0:66'  
<br>set interfaces loopback lo  
<br>set nat destination rule 10 description 'HTTP>NGINX'  
<br>set nat destination rule 10 destination port '80'  
<br>set nat destination rule 10 inbound-interface 'eth0'  
<br>set nat destination rule 10 protocol 'tcp'  
<br>set nat destination rule 10 translation address '172.16.50.3'   
<br>set nat destination rule 10 translation port '80'  
<br>set nat destination rule 20 description 'ssh to jump'  
<br>set nat destination rule 20 destination port '22'  
<br>set nat destination rule 20 inbound-interface 'eth0'  
<br>set nat destination rule 20 protocol 'tcp'  
<br>set nat destination rule 20 translation address '172.16.50.4'  
<br>set nat destination rule 20 translation port '22'  
<br>set nat source rule 10 description 'NAT DMZ TO WAN'  
<br>set nat source rule 10 outbound-interface 'eth0'
<br>set nat source rule 10 source address '[172.16.50.0/29](http://172.16.50.0/29)'  
<br>set nat source rule 10 translation address 'masquerade'  
<br>set nat source rule 20 outbound-interface 'eth0'  
<br>set nat source rule 20 source address '[172.16.150.0/24](http://172.16.150.0/24)'  
<br>set nat source rule 20 translation address 'masquerade'  
<br>set nat source rule 30 description 'MGMT to WAN'  
<br>set nat source rule 30 outbound-interface 'eth0'  
<br>set nat source rule 30 source address '[172.16.200.0/28](http://172.16.200.0/28)'  
<br>set nat source rule 30 translation address 'masquerade'  
<br>set protocols rip interface eth2  
<br>set protocols rip network '[172.16.50.0/29](http://172.16.50.0/29)'  
<br>set protocols static route [0.0.0.0/0](http://0.0.0.0/0) next-hop 10.0.17.2  
<br>set service dns forwarding allow-from '[172.16.50.0/29](http://172.16.50.0/29)'  
<br>set service dns forwarding allow-from '[172.16.150.0/24](http://172.16.150.0/24)'  
<br>set service dns forwarding listen-address '172.16.50.2'  
<br>set service dns forwarding listen-address '172.16.150.2'  
<br>set service dns forwarding listen-address '172.16.150.3'  
<br>set service dns forwarding listen-address '172.16.200.2'  
<br>set service dns forwarding system  
<br>set service ssh listen-address '172.16.50.2'  
<br>set service ssh listen-address '172.16.150.2'  
<br>set system config-management commit-revisions '100'  
<br>set system conntrack modules ftp  
<br>set system conntrack modules h323   
<br>set system conntrack modules nfs  
<br>set system conntrack modules pptp  
<br>set system conntrack modules sip  
<br>set system conntrack modules sqlnet  
<br>set system conntrack modules tftp  
<br>set system console device ttyS0 speed '115200'  
<br>set system host-name 'edge-east'  
<br>set system login user vyos authentication encrypted-password  
 '$6$YUTCBnIl7XuxPfv7$UQXsMiDLSJsDs9mPJ2PQ.9IjjMks5MrKu6IlQRJsS.VIvkYeQXFvupJVrZMTQFYjkbTkRshVAYECJS337kHAS/'
<br>set system login user vyos authentication plaintext-password ''  
<br>set system name-server '10.0.17.2'  
<br>set system ntp server [time1.vyos.net](http://time1.vyos.net/)  
<br>set system ntp server [time2.vyos.net](http://time2.vyos.net/)  
<br>set system ntp server [time3.vyos.net](http://time3.vyos.net/)  
<br>set system syslog global facility all level 'info'  
<br>set system syslog global facility protocols level 'debug'  
<br>set zone-policy zone DMZ from LAN firewall name 'LAN-to-DMZ'  
<br>set zone-policy zone DMZ from WAN firewall name 'WAN-to-DMZ'  
<br>set zone-policy zone DMZ interface 'eth1'  
<br>set zone-policy zone LAN from DMZ firewall name 'DMZ-to-LAN'  
<br>set zone-policy zone LAN from WAN firewall name 'WAN-to-LAN'  
<br>set zone-policy zone LAN interface 'eth2'  
<br>set zone-policy zone WAN from DMZ firewall name 'DMZ-to-WAN'  
<br>set zone-policy zone WAN from LAN firewall name 'LAN-to-WAN'  
<br>set zone-policy zone WAN interface 'eth0'  
<hr>