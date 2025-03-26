<!DOCTYPE html>
<html><head></head><body>
<hr>
<h3><b>Disclaimer Content</b></h3>
<p>The following boxes are going to be deleted prior to the assessment. If refrencing notes outside of this document confirm the following box information is not being used again [Caveat: Firewall default Gateways]</p>
<ul>
<li><b><i>RW01:</i></b> -- IP:10.0.17.31 -- Default: 10.0.17.2</li>
<li><b><i>FW01:</i></b> -- 3 V-Network Adapter --</li>
<li><b><i>WEB01:</i></b> -- IP:172.16.50.3 -- Default: 172.16.50.3</li>
</ul>
<br>
<p>The following boxes will be added to the network. Current IP space has not been specified. Check the IP space as assigned in the midterm itself. In each of the boxes respective sections implement the appropriate IP.</p>
<ul>
<li><b><i>Traveler:</i></b> --> Windows 10 VM --> Default Gateway: 10.0.17.132 [WAN]</li>
<li><b><i>Edge01:</i></b> --> Vyos Firewall --> 3 V-Network Adapters for DFGW</li>
<li><b><i>NGINX01:</i></b> --> Ubuntu Linux VM --> Default Gateway: 172.16.50.2 [DMZ]</li>
<li><b><i>DHCP01:</i></b> --> Ubuntu Linux VM --> Default Gateway: 172.16.150.2 [LAN]</li>
</ul>
<hr><br>
<img src="https://github.com/user-attachments/assets/67f7086e-cf29-44c7-aa52-aa86c13f0a63"><br>
<span>Created By Ina</span>
<br>
<hr>
<h3><b><i>Edge 01</i></b></h3>
<p>Default Logon <--> User:vy0s ; Password:Ch@mpl@1n!22 ;</p>
<table>
<tr><th>Command:</th><th>Image / Appended Content</th></tr>
<tr><td><b><-- Base Config --></b></td><td></td></tr>
<tr><td>configure</td><td></td></tr>
<tr><td>set system name-server 10.0.17.2</td><td></td></tr>
<tr><td>set system host-name edge-east</td><td></td></tr>
<tr><td>set protocol static route 0.0.0.0/0 next-hop 10.0.17.2</td><td></td></tr>
<tr><td></td><td></td></tr>
<tr><td><b><-- Ethernet Setup --></b></td><td></td></tr>
<tr><td>set interfaces ethernet eth0 description Sec350-WAN</td><td></td></tr>
<tr><td>set interfaces ethernet eth1 description Sec350-DMZ</td><td></td></tr>
<tr><td>set interfaces ethernet eth2 description Sec350-LAN</td><td></td></tr>
<tr><td>set interfaces ethernet eth0 address 10.0.17.132/24</td><td></td></tr>
<tr><td>set interfaces ethernet eth1 address 172.16.50.2/29</td><td></td></tr>
<tr><td>set interfaces ethernet eth1 address 172.16.150.2/24</td><td></td></tr>
<tr><td></td><td></td></tr>
<tr><td><b><-- Setting up Nat Rules --></b></td><td></td></tr>
<tr><td>set protocols rip interface eth2</td><td></td></tr>
<tr><td>set protocols rip network 172.16.50.0/29</td><td></td></tr>
<tr><td>set nat source rule 10 description "Nat DMZ to WAN"</td><td></td></tr>
<tr><td>set nat source rule 10 outbound-interface eth0</td><td></td></tr>
<tr><td>set nat source rule 10 source address 172.16.50.0/29</td><td></td></tr>
<tr><td>set nat source rule 10 translation address masquerade</td><td></td></tr>
<tr><td>set nat source rule 20 description 'NAT FROM DMZ to WAN'</td><td></td></tr>
<tr><td>set nat source rule 20 outbound-interface eth0</td><td></td></tr>
<tr><td>set nat source rule 20 source address 172.16.150.0/24</td><td></td></tr>
<tr><td>set nat source rule 20 translation address masquerade</td><td></td></tr>
<tr><td></td><td></td></tr>
<tr><td><b><-- DNS forwarding setup --></b></td><td></td></tr>
<tr><td>set service dns forwarding allow-from 172.16.50.0/29
<tr><td>set service dns forwarding allow-from 172.16.150.0/24
<tr><td>set service dns forwarding listen-address '172.16.50.2'
<tr><td>set service dns forwarding listen-address '172.16.150.3'
<tr><td>set service dns forwarding listen-address '172.16.150.2'
<tr><td>set service dns forwarding system</td></tr>
<tr><td>Commit</td><td></td></tr>
<tr><td>Save</td><td></td></tr>
<tr><td><b><-- MGMT network Forwarding NAT --></b></td><td></td></tr>
<tr><td>configure</td><td></td></tr>
<tr><td>set nat source rule 30 description "MGMT TO WAN"</td><td></td></tr>
<tr><td>set nat source rule 30 outbound-interface eth0</td><td></td></tr>
<tr><td>set nat source rule 30 source address 172.16.200.0/28</td><td></td></tr>
<tr><td>set nat source rule 30 translation address masquerade</td><td></td></tr>
<tr><td>set service dns forwarding listen-address 172.16.200.2</td><td></td></tr>
<tr><td></td><td></td></tr>
<tr><td></td><td></td></tr>
<tr><td></td><td></td></tr>
<tr><td></td><td></td></tr>
</table>
<hr>
<br>

<h3><b><i>NGINX01</i></b></h3>
<p>Default Logon <--> User:champuser ; Password:Ch@mpl@1n!22 ;</p>
<table>
<tr><th>Command:</th><th>Image / Appended Content</th></tr>
<tr><td><b><-- Networking configuration --></b></td><td></td></tr>
<tr><td>cd /etc/netplan</td><td></td></tr>
<tr><td><a href ="https://github.com/ConnorEast/Tech-Journal/wiki/Lab-6.1-Port-Forwarding-and-Jump-Boxes">vi 00-installer-config.yaml</a></td><td>
<p>Insert the following:</p>
<ul><li>network:</li>
<li>ethernets:</li>
<li>ens160: <i>[Or applicable ethernet]</i></li>
<li>dhcp4: false</li>
<li>addresses:</li>
<li>- [Insert IP address]</li>
<li>nameservers:</li>
<li>addresses: [insert default gateway in brackets]</li>
<li>routes:</li>
<li>- to: default</li>
<li>- via: [Default gateway IP]</li>
<li>version: 2</li>
</ul>
</td></tr>
<tr><td>sudo netplan apply</td><td></td></tr>
<tr><td>sudo hostnamectl set-hostname NGINX01-east</td><td></td></tr>
<tr><td><b><-- User Creation --></b></td><td></td></tr>
<tr><td>sudo add user connor </td><td></td></tr>
<tr><td>sudo usermod -aG sudo connor </td><td></td></tr>
<tr><td>passwd connor</td><td></td></tr>
<tr><td><b><-- ssh key user config --></b></td><td></td></tr>
<tr><td>sudo add user connor-jump</td><td></td></tr>
<tr><td>sudo mkdir /home/connor-jump/.ssh</td><td></td></tr>
<tr><td>sudo touch /home/connor-jump/.ssh/authorized_keys</td><td></td></tr>
<tr><td>sudo chmod 700 /home/connor/.ssh</td><td></td></tr>
<tr><td>sudo chmod 600 /home/connor/.ssh/authorized_keys</td><td></td></tr>
<tr><td>sudo chown -R connor-jump:connor-jump /home/connor-jump/.ssh</td><td></td></tr>
<tr><td>echo "connor-jump ALL=(ALL) NOPASSWD:ALL" | sudo tee /etc/sudoers.d/connor-jump</td><td></td></tr>
<tr><td><b><-- NGINX Installation --></b></td><td></td></tr>
<tr><td>sudo yum update</td><td></td></tr>
<tr><td>sudo yum upgrade</td><td></td></tr>
<tr><td>sudo yum install nginx php</td><td></td></tr>
<tr><td>sudo systemctl status nginx</td><td></td></tr>
<tr><td><b><-- Web Page Creation --></b></td><td></td></tr>
<tr><td>rm /var/www/html/*</td><td></td></tr>
<tr><td>vi /var/www/html/index.html</td><td>Make A special HTML page.</td></tr>
<tr><td>systemctl restart nginx</td><td></td></tr>
<tr><td></td><td></td></tr>
</table>

<hr><br>
<h3><b><i>DHCP01</i></b></h3>
<p>Default Logon <--> User:champuser ; Password:Ch@mpl@1n!22 ;</p>
<table>
<tr><th>Command:</th><th>Image / Appended Content</th></tr>
<tr><td>cd /etc/netplan</td><td></td></tr>
<tr><td>vi 00-installer-config.yaml</td><td>
<p>Insert the following:</p>
<ul><li>network:</li>
<li>ethernets:</li>
<li>ens160: <i>[Or applicable ethernet]</i></li>
<li>dhcp4: false</li>
<li>addresses:</li>
<li>- [Insert IP address]</li>
<li>nameservers:</li>
<li>addresses: [insert default gateway in brackets]</li>
<li>routes:</li>
<li>- to: default</li>
<li>- via: [Default gateway IP]</li>
<li>version: 2</li>
</ul>
</td></tr>
<tr><td>sudo netplan apply</td><td></td></tr>
<tr><td>sudo hostnamectl set-hostname</td><td></td></tr>
<tr><td>sudo netplan apply</td><td></td></tr>
<tr><td>sudo hostnamectl set-hostname DHCP01-east</td><td></td></tr>
<tr><td>sudo add user connor </td><td></td></tr>
<tr><td>sudo usermod -aG sudo connor </td><td></td></tr>
<tr><td>passwd connor</td><td></td></tr>
<tr><td>sudo add user connor-jump</td><td></td></tr>
<tr><td>sudo mkdir /home/connor-jump/.ssh</td><td></td></tr>
<tr><td>sudo touch /home/connor-jump/.ssh/authorized_keys</td><td></td></tr>
<tr><td>sudo chmod 700 /home/connor/.ssh</td><td></td></tr>
<tr><td>sudo chmod 600 /home/connor/.ssh/authorized_keys</td><td></td></tr>
<tr><td>sudo chown -R connor-jump:connor-jump /home/connor-jump/.ssh</td><td></td></tr>
<tr><td>echo "connor-jump ALL=(ALL) NOPASSWD:ALL" | sudo tee /etc/sudoers.d/connor-jump</td><td></td></tr>
<tr><td><b><-- DHCP Installation & Setup --></b></td><td></td></tr>
<tr><td>sudo apt update</td><td></td></tr>
<tr><td>sudo apt upgrade</td><td></td></tr>
<tr><td>sudo apt install isc-dhcp-server</td><td></td></tr>
<tr><td>sudo systemctl status isc-dhcp-server</td><td></td></tr>
<tr><td>sudo vi /etc/dhcp/dhcpd.conf</td><td>
<ul>
<li>subnet 172.16.150.0 netmask 255.255.255.0 {</li>
<li>range 172.16.150.100 172.16.150.150;</li>
<li>option routers 172.16.150.2;</li>
<li>option subnet-mask 255.255.255.0;</li>
<li>option domain-name-servers 172.16.150.2;</li>
</ul>
</td></tr>
<tr><td>ip a</td><td>locate ethernet header [ens18 or other] and note it down</td></tr>
<tr><td>sudo vi /etc/default/isc-dhcp-server</td><td>
<ul>
<li>INTERFACESv4="[Insert ENS instance as noted in previous sect.]"</li>
</ul>
</td></tr>
<tr><td>systemctl restart isc-dhcp-server</td><td></td></tr>
<tr><td>systemctl status isc-dhcp-server</td><td>If this works go to the WKS01 device and change it to DHCP then use -ipconfig /release; -ipconfig /renew;</td></tr>
<tr><td>sudo dhcpd -t -cf /etc/dhcp/dhcpd.conf</td><td>Use this command for troubleshooting syntax</td></tr>
</table>

<hr><br>
<h3><b><i>Traveler</i></b></h3>
<table>
<tr><th>Command:</th><th>Image / Appended Content</th></tr>
<tr><td></td><td></td></tr>
<tr><td></td><td></td></tr>
<tr><td></td><td></td></tr>
<tr><td></td><td></td></tr>
<tr><td></td><td></td></tr>
<tr><td></td><td></td></tr>
<tr><td></td><td></td></tr>
<tr><td></td><td></td></tr>
<tr><td></td><td></td></tr>
<tr><td></td><td></td></tr>
<tr><td></td><td></td></tr>
<tr><td></td><td></td></tr>
<tr><td></td><td></td></tr>
<tr><td></td><td></td></tr>
<tr><td></td><td></td></tr>
<tr><td></td><td></td></tr>
</table>
<hr><br>

<h3><b><i>Edge 01 Part 2</i></b></h3>
<p>Default Logon <--> User:vy0s ; Password:Ch@mpl@1n!22 ;</p>
<table>
<tr><th>Command:</th><th>Image / Appended Content</th></tr>
<tr><td><b><-- Port Forwarding NGINX--></b></td><td></td></tr>
<tr><td>configure</td><td></td></tr>
<tr><td>set nat destination rule 10 inbound-interface eth0</td><td></td></tr>
<tr><td>set nat destination rule 10 translation address <b>[INSERT NGNIX SERVER IP]<b></td><td></td></tr>
<tr><td>set nat destination rule 10 translation port 80</td><td></td></tr>
<tr><td>set nat destination rule 10 protocol tcp</td><td></td></tr>
<tr><td>set nat destination rule 10 description "HTTP>NGINX"</td><td></td></tr>
<tr><td>set nat destination rule 10 source port 80</td><td></td></tr>
<tr><td>commit</td><td></td></tr>
<tr><td>save</td><td></td></tr>
<tr><td><b><-- Zone Interfaces --></b></td><td></td></tr>
<tr><td>configure</td><td></td></tr>
<tr><td>set zone-policy zone WAN interface eth0</td><td></td></tr>
<tr><td>set zone-policy zone DMZ interface eth1</td><td></td></tr>
<tr><td>set zone-policy zone LAN interface eth2</td><td></td></tr>
<tr><td>commit</td><td></td></tr>
<tr><td>save</td><td></td></tr>
<tr><td><b><-- Firewall WAN-to-DMZ Setup --></b></td><td></td></tr>
<tr><td>configure</td><td></td></tr>
<tr><td>set firewall name WAN-to-DMZ default-action drop</td><td></td></tr>
<tr><td>set firewall name WAN-to-DMZ enable-default-log</td><td></td></tr>
<tr><td>set firewall name WAN-to-DMZ rule 10 action 'accept'</td><td></td></tr>
<tr><td>set firewall name WAN-to-DMZ rule 10 destination address '<b>[INSERT NGNX SERVER IP]</b>'</td><td></td></tr>
<tr><td>set firewall name WAN-to-DMZ rule 10 destination port 80,443</td><td></td></tr>
<tr><td>set firewall name WAN-to-DMZ rule 10 protocol tcp</td><td></td></tr>
<tr><td>set firewall name WAN-to-DMZ rule 10 description "access to web"</td><td></td></tr>
<tr><td>set zone-policy zone DMZ from WAN firewall name WAN-to-DMZ</td><td></td></tr>
<tr><td>commit</td><td></td></tr>
<tr><td>save</td><td></td></tr>
<tr><td><b><-- Firewall DMZ-to-WAN Setup --></b></td><td></td></tr>
<tr><td>configure</td><td></td></tr>
<tr><td>set firewall name DMZ-to-WAN default-action drop</td><td></td></tr>
<tr><td>set firewall name DMZ-to-WAN enable-default-log</td><td></td></tr>
<tr><td>set firewall name DMZ-to-WAN rule 1 action accept</td><td></td></tr>
<tr><td>set firewall name DMZ-to-WAN rule 1 state establish 'enable'</td><td></td></tr>
<tr><td>set zone-policy zone WAN from DMZ firewall name DMZ-to-WAN</td><td></td></tr>
<tr><td>commit</td><td></td></tr>
<tr><td>save</td><td></td></tr>
<tr><td><b><-- Firewall LAN-to-WAN Setup --></b></td><td></td></tr>
<tr><td>configure</td><td></td></tr>
<tr><td>set firewall name LAN-to-WAN enable-default-log</td><td></td></tr>
<tr><td>set firewall name LAN-to-WAN rule 1 action accept</td><td></td></tr>
<tr><td>set zone-policy zone WAN from LAN firewall name LAN-to-WAN</td><td></td></tr>
<tr><td>commit</td><td></td></tr>
<tr><td>save</td><td></td></tr>
<tr><td><b><-- Firewall WAN-to-LAN Setup --></b></td><td></td></tr>
<tr><td>set firewall name WAN-to-LAN default-action drop</td><td></td></tr>
<tr><td>set firewall name WAN-to-LAN enable-default-log</td><td></td></tr>
<tr><td>set firewall name WAN-to-LAN rule 10 state established enable</td><td></td></tr>
<tr><td>set firewall name WAN-to-LAN rule 10 action accept</td><td></td></tr>
<tr><td>set firewall name WAN-to-LAN rule 10 state related enable</td><td></td></tr>
<tr><td>set zone-policy zone LAN from WAN firewall name WAN-to-LAN</td><td></td></tr>
<tr><td>commit</td><td></td></tr>
<tr><td>save</td><td></td></tr>
<tr><td><b><-- Firewall LAN-to-DMZ Setup --></b></td><td></td></tr>
<tr><td>configure</td><td></td></tr>
<tr><td>set firewall name LAN-to-DMZ default-action drop</td><td></td></tr>
<tr><td>set firewall name LAN-to-DMZ enable-default-log</td><td></td></tr>
<tr><td>set firewall name LAN-to-DMZ rule 10 action accept</td><td></td></tr>
<tr><td>set firewall name LAN-to-DMZ rule 10 source address 172.16.150.0/24</td><td></td></tr>
<tr><td>set firewall name LAN-to-DMZ rule 10 destination address <b>[INSERT NGNX SERVER IP]</b></td><td></td></tr>
<tr><td>set firewall name LAN-to-DMZ rule 10 protocol tcp</td><td></td></tr>
<tr><td>set firewall name LAN-to-DMZ rule 10 destination port 80,443</td><td></td></tr>
<tr><td>set firewall name LAN-to-DMZ rule 20 action accept</td><td></td></tr>
<tr><td>set firewall name LAN-to-DMZ rule 20 source address [MGMT01-BOX IP]</td><td></td></tr>
<tr><td>set firewall name LAN-to-DMZ rule 20 destination address 172.16.50.0/29</td><td></td></tr>
<tr><td>set firewall name LAN-to-DMZ rule 20 destination port 22</td><td></td></tr>
<tr><td>set firewall name LAN-to-DMZ rule 20 protocol tcp</td><td></td></tr>
<tr><td>set firewall name LAN-to-DMZ rule 30 action accept</td><td></td></tr>
<tr><td>set firewall name LAN-to-DMZ rule 30 destination address 172.16.50.4</td><td></td></tr>
<tr><td>set firewall name LAN-to-DMZ rule 30 destination port 1514, 1515</td><td></td></tr>
<tr><td>set firewall name LAN-to-DMZ rule 30 protocol tcp</td><td></td></tr>
<tr><td>set firewall name LAN-to-DMZ rule 40 action accept</td><td></td></tr>
<tr><td>set firewall name LAN-to-DMZ rule 40 destination address 172.16.50.4</td><td></td></tr>
<tr><td>set firewall name LAN-to-DMZ rule 40 destination port 443</td><td></td></tr>
<tr><td>set firewall name LAN-to-DMZ rule 40 protocol tcp</td><td></td></tr>
<tr><td>set zone-policy zone DMZ from LAN firewall name LAN-to-DMZ</td><td></td></tr>
<tr><td>commit</td><td></td></tr>
<tr><td>save</td><td></td></tr>
<tr><td><b><-- Firewall DMZ-to-LAN Setup --></b></td><td></td></tr>
<tr><td>set firewall name DMZ-to-LAN default-action drop</td><td></td></tr>
<tr><td>set firewall name DMZ-to-LAN enable-default-log</td><td></td></tr>
<tr><td>set firewall name DMZ-to-LAN rule 1 action accept</td><td></td></tr>
<tr><td>set firewall name DMZ-to-LAN rule 1 state establish enable</td><td></td></tr>
<tr><td>set firewall name DMZ-to-LAN rule 1 state related enable</td><td></td></tr>
<tr><td>set zone-policy zone LAN from DMZ firewall name DMZ-to-LAN</td><td></td></tr>
<tr><td>commit</td><td></td></tr>
<tr><td>save</td><td></td></tr>
</table>
<h4><a href="https://github.com/ConnorEast/Tech-Journal/wiki/Sec350%E2%80%90Midterm-Config"> Config File </a></h4>














































</body>
</html>

***
### Firewall Prior to reboot
Command used: 'show configuration commands | grep -v "syslogglobal"\|:ntp\|:login\|:console\|:config\|:hw-id\|:loopback\|:contrack'  
> set firewall name DMZ-to-LAN default-action 'drop'  
> set firewall name DMZ-to-LAN enable-default-log  
> set firewall name DMZ-to-LAN rule 1 action 'accept'  
> set firewall name DMZ-to-LAN rule 1 state established 'enable'  
> set firewall name DMZ-to-LAN rule 1 state related 'enable'  
> set firewall name DMZ-to-LAN rule 10 action 'accept'  
> set firewall name DMZ-to-LAN rule 10 destination address '172.16.200.10'  
> set firewall name DMZ-to-LAN rule 10 destination port '1514,1515'  
> set firewall name DMZ-to-LAN rule 10 protocol 'tcp'  
> set firewall name DMZ-to-WAN default-action 'drop'  
> set firewall name DMZ-to-WAN enable-default-log   
> set firewall name DMZ-to-WAN rule 1 action 'accept'  
> set firewall name DMZ-to-WAN rule 1 state established 'enable'  
> set firewall name DMZ-to-WAN rule 998 action 'accept'  
> set firewall name DMZ-to-WAN rule 998 description 'ssh to WAN'  
> set firewall name DMZ-to-WAN rule 998 disable  
> set firewall name DMZ-to-WAN rule 998 source address '172.16.50.4'  
> set firewall name DMZ-to-WAN rule 999 action 'accept'  
> set firewall name DMZ-to-WAN rule 999 disable  
> set firewall name DMZ-to-WAN rule 999 source address '172.16.50.3'  
> set firewall name LAN-to-DMZ default-action 'drop'  
> set firewall name LAN-to-DMZ enable-default-log  
> set firewall name LAN-to-DMZ rule 1 action 'accept'  
> set firewall name LAN-to-DMZ rule 1 state established 'enable'  
> set firewall name LAN-to-DMZ rule 10 action 'accept'  
> set firewall name LAN-to-DMZ rule 10 destination address '172.16.50.3'  
> set firewall name LAN-to-DMZ rule 10 destination port '80,443'  
> set firewall name LAN-to-DMZ rule 10 protocol 'tcp'  
> set firewall name LAN-to-DMZ rule 10 source address '[172.16.150.0/24](http://172.16.150.0/24)'  
> set firewall name LAN-to-DMZ rule 20 action 'accept'  
> set firewall name LAN-to-DMZ rule 20 destination address '[172.16.50.0/29](http://172.16.50.0/29)'  
> set firewall name LAN-to-DMZ rule 20 destination port '22'  
> set firewall name LAN-to-DMZ rule 20 protocol 'tcp'  
> set firewall name LAN-to-DMZ rule 20 source address '172.16.150.10'  
> set firewall name LAN-to-WAN default-action 'drop'  
> set firewall name LAN-to-WAN enable-default-log  
> set firewall name LAN-to-WAN rule 1 action 'accept'  
> set firewall name WAN-to-DMZ default-action 'drop'  
> set firewall name WAN-to-DMZ enable-default-log  
> set firewall name WAN-to-DMZ rule 1 action 'accept'  
> set firewall name WAN-to-DMZ rule 1 state established 'enable'  
> set firewall name WAN-to-DMZ rule 10 action 'accept'  
> set firewall name WAN-to-DMZ rule 10 description 'access to web'  
> set firewall name WAN-to-DMZ rule 10 destination address '172.16.50.3'  
> set firewall name WAN-to-DMZ rule 10 destination port '80'  
> set firewall name WAN-to-DMZ rule 10 protocol 'tcp'  
> set firewall name WAN-to-DMZ rule 20 action 'accept'  
> set firewall name WAN-to-DMZ rule 20 description '.ssh ability'  
> set firewall name WAN-to-DMZ rule 20 destination address '172.16.50.4'  
> set firewall name WAN-to-DMZ rule 20 destination port '22'  
> set firewall name WAN-to-DMZ rule 20 protocol 'tcp'  
> set firewall name WAN-to-LAN default-action 'drop'  
> set firewall name WAN-to-LAN enable-default-log  
> set firewall name WAN-to-LAN rule 10 action 'accept'   
> set firewall name WAN-to-LAN rule 10 state established 'enable'   
> set firewall name WAN-to-LAN rule 10 state related 'enable'  
> set interfaces ethernet eth0 address '[10.0.17.132/24](http://10.0.17.132/24)'  
> set interfaces ethernet eth0 description 'SEC350-WAN'  
> set interfaces ethernet eth0 hw-id '00:50:56:a1:3c:11'  
> set interfaces ethernet eth1 address '[172.16.50.2/29](http://172.16.50.2/29)'  
> set interfaces ethernet eth1 description 'DMZ'  
> set interfaces ethernet eth1 hw-id '00:50:56:a1:27:b5'  
> set interfaces ethernet eth2 address '[172.16.150.2/24](http://172.16.150.2/24)'  
> set interfaces ethernet eth2 description 'LAN'  
> set interfaces ethernet eth2 hw-id '00:50:56:a1:f5:40'  
> set interfaces loopback lo  
> set nat destination rule 10 description 'HTTP->WEB01'  
> set nat destination rule 10 destination port '80'  
> set nat destination rule 10 inbound-interface 'eth0'  
> set nat destination rule 10 protocol 'tcp'  
> set nat destination rule 10 translation address '172.16.50.3'  
> set nat destination rule 10 translation port '80'  
> set nat destination rule 20 description 'ssh to jump'  
> set nat destination rule 20 destination port '22'  
> set nat destination rule 20 inbound-interface 'eth0'  
> set nat destination rule 20 protocol 'tcp'  
> set nat destination rule 20 translation address '172.16.50.4'  
> set nat destination rule 20 translation port '22'  
> set nat source rule 10 description 'NAT FROM DMZ to WAN'  
> set nat source rule 10 outbound-interface 'eth0'  
> set nat source rule 10 source address '[172.16.50.0/29](http://172.16.50.0/29)'  
> set nat source rule 10 translation address 'masquerade'  
> set nat source rule 20 description 'NAT FROM DMZ to WAN'  
> set nat source rule 20 outbound-interface 'eth0'  
> set nat source rule 20 source address '[172.16.150.0/24](http://172.16.150.0/24)'  
> set nat source rule 20 translation address 'masquerade'  
> set protocols rip interface eth2  
> set protocols rip network '[172.16.50.0/29](http://172.16.50.0/29)'  
> set protocols static route [0.0.0.0/0](http://0.0.0.0/0) next-hop 10.0.17.2  
> set service dns forwarding allow-from '[172.16.50.0/29](http://172.16.50.0/29)'  
> set service dns forwarding allow-from '[172.16.150.0/24](http://172.16.150.0/24)'  
> set service dns forwarding listen-address '172.16.50.2'  
> set service dns forwarding listen-address '172.16.150.3'  
> set service dns forwarding listen-address '172.16.150.2'  
> set service dns forwarding system  
> set service ssh listen-address '172.16.150.2'  
> set system config-management commit-revisions '100'  
> set system conntrack modules ftp  
> set system conntrack modules h323  
> set system conntrack modules nfs  
> set system conntrack modules pptp  
> set system conntrack modules sip  
> set system conntrack modules sqlnet  
> set system conntrack modules tftp  
> set system console device ttyS0 speed '115200'  
> set system host-name 'fw1-East'  
> set system login user vyos authentication encrypted-password  '$YUTCBnIl7XuxPfv7$UQXsMiDLSJsDs9mPJ2PQ.9IjjMks5MrKu6IlQRJsS.VIvkYeQXFvupJVrZMTQFYjkbTkRshVAYECJS337kHAS/'  
> set system login user vyos authentication plaintext-password ''  
> set system name-server '10.0.17.2'  
> set system ntp server [time1.vyos.net](http://time1.vyos.net/)  
> set system ntp server [time2.vyos.net](http://time2.vyos.net/)  
> set system ntp server [time3.vyos.net](http://time3.vyos.net/)  
> set system syslog global facility all level 'info'  
> set system syslog global facility protocols level 'debug'  
> set zone-policy zone DMZ from LAN firewall name 'LAN-to-DMZ'  
> set zone-policy zone DMZ from WAN firewall name 'WAN-to-DMZ'  
> set zone-policy zone DMZ interface 'eth1'  
> set zone-policy zone LAN from DMZ firewall name 'DMZ-to-LAN'  
> set zone-policy zone LAN from WAN firewall name 'WAN-to-LAN'  
> set zone-policy zone LAN interface 'eth2'  
> set zone-policy zone WAN from DMZ firewall name 'DMZ-to-WAN'  
> set zone-policy zone WAN from LAN firewall name 'LAN-to-WAN'  
> set zone-policy zone WAN interface 'eth0'  