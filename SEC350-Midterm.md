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
<hr><br><br>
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
</table>
<hr>
<br>
<h3><b><i>NGINX01</i></b></h3>
<table>
<tr><th>Command:</th><th>Image / Appended Content</th></tr>
<tr><td><b><-- Networking configuration --></b></td><td></td></tr>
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
<tr><td>systemctl status isc-dhcp-server</td><td></td></tr>
<tr><td></td><td></td></tr>
<tr><td></td><td></td></tr>
<tr><td></td><td></td></tr>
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


</body>
</html>