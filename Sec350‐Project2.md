<!DOCTYPE html><html><head></head><body>
<h2>Remote Access Research and Intergration</h2>
<h3>Assignment Prompt:</h3>
<span>We've hired Tanisha,  a remote systems administrator.  This administrator will have access to our most sensitive systems via MGMT02 on the MGMT Segment.  We need to ensure that the access method is secure, encrypted and features multiple authentication steps.  

Your job is to allow Tanisha the ability to administer the network via RDP session into MGMT02.  You will research and deploy a VPN solution to make this happen.  The VPN server should be deployed to either edge01 or jump.  You have wide discretion in picking the solution to use. Some of these include OpenVPN, Wireguard, Zerotier, Radius, Teleport as well as many others.  You will also need to employ new firewall rules and possibly zones to enable the DMZ based VPN server to connect to MGMT02. (note, Chrome Remote Desktop is not what we are after).
</span>
<br>
<hr>
<h3> Wire guard Research </h3>
<ul><li>Default Port: [51820]</li>
<li></li></ul>
<hr>
<h3>Firewall configuration</h3>
<h4>Edge Configuration</h4>
<table>
<tr><th><b>Edge01 NAT Rules</b></th><th></th></tr>
<tr><th>Command</th><th>Purpose</th></tr>
<tr><td>set nat destination rule 30 inbound-interface eth0</td><td></td></tr>
<tr><td>set nat destination rule 30 destination port 51820</td><td></td></tr>
<tr><td>set nat destination rule 30 port 51820</td><td></td></tr>
<tr><td>set nat rule 30 protocol udp</td><td></td></tr>
<tr><td>set nat rule 30 translation address 172.16.50.4</td><td></td></tr>
<tr><td>set nat destination rule 30 translation port 51820</td><td></td></tr>
<tr><td>set nat destination rule 30 description "WG client to Jump forwarding"</td><td></td></tr>
<tr><th><b>Temporary network access</b></th><th></th></tr>
<tr><td>set firewall name DMZ-to-WAN rule 999 action accept</td><td></td></tr>
<tr><td>set firewall name DMZ-to-WAN source address 172.16.50.4</td><td></td></tr>
</table>
<h4>Management Firewall</h4>
<p>for Assignment 9.2 I completed the firewall rules neccessary for the LAN-to-MGMT connection. Below is my firewall rules for RDP access to Management 02</p>
<table>
<tr><th><b>MGMT02 Firewall Rules</b></th><th></th></tr>
<tr><th>Command</th><th>Purpose</th></tr>
<tr><td>set firewall name LAN-to-MGMT rule 10 action accept</td><td></td></tr>
<tr><td>set firewall name LAN-to-MGMT rule 10 destination address 172.16.200.11</td><td></td></tr>
<tr><td>set firewall name LAN-to-MGMT rule 10 destination port 3389,3390</td><td></td></tr>
<tr><td>set firewall name LAN-to-MGMT rule 10 protocol tcp_udp</td><td></td></tr>
<tr><td>set firewall name LAN-to-MGMT rule 10 source address 172.16.50.4</td><td></td></tr>
</table>
<hr>
<h3>Wireguard configuration setup</h3>
<ul>
<li>sudo apt update
<br><span><i>--- May take some time as it will update Wazuh</i><span></li>
<li>sudo apt install wireguard
<br><span><i>--- Installs the wireguard service on jump allows for remote access</i><span></li>
<li>wg genkey | sudo tee /etc/wireguard/private.key
<br><span><i>--- Creates a private WireGuard key which is encoded in base64</i><span></li>
<li>sudo chmod go= /etc/wireguard/private.key 
<br><span><i>--- This updates the permissions for the private key</i><span></li>
<li>sudo cat /etc/wireguard/private.key | wg pubkey | sudo tee /etc/wireguard/public.key
<br><span><i>--- This reads the private key and uses its output in the proccess of creating a public key. Following this it saves the file as public.key</i><span></li>
<li> Create the file wg0.conf under /etc/wireguard
<br><span><i>--- </i><span></li>
<br><img src="https://github.com/user-attachments/assets/1281d65e-475b-48c4-b133-5193ac5f27cc">
<br>
<li>Create the file client.conf
<br><span><i>--- </i><span></li>
<br><img src="https://github.com/user-attachments/assets/e742271c-376f-4b60-80a5-d803c2645ed4"><br>
<li>run the command "wg-quick up wg0"
<br><span><i>--- </i><span></li>
<br><img src="https://github.com/user-attachments/assets/6e806449-cce7-4fc3-81e9-2b4e68695461"><br>
<hr>
</ul>
<table>
<tr><th>Key</th><th>Code</th></tr>
<tr><td>Private</td><td>GKbMB22k/arVR/4h1AJdjC1Gwe2E9VCzCbBRFpd6YFU=</td></tr>
<tr><td>Public</td><td>1hUgnfMdQTykx1ALZLFuU3S8cshaCKkreP1ut1P+1o</td></tr>
</table>
<hr>
<h3>Wireguard Client setup</h3>
<ul>
<li> On Traveler download the <a href="https://www.wireguard.com/install/">Wireguard Client</a>
<br><img src="https://github.com/user-attachments/assets/600bb4cf-afe3-47f4-9d20-ab528510bccd"><br>
<li>Go through the install process and transfer the client config file from jump to traveler
<br><span><i>--- Activate your Wireguard Network</i><span></li>
<li>
<br><img src="https://github.com/user-attachments/assets/40ac2f37-9be7-4989-bd2f-5a6e6a425b1c"><br>
<br><span><i>--- </i><span></li>
<li>
<br><img src="https://github.com/user-attachments/assets/b80d5c5c-8d39-4ce5-ac8a-c93d8b8a3608"><br>
<br><span><i>--- </i><span></li>
<li>
<br><span><i>--- </i><span></li>
<li>
<br><span><i>--- </i><span></li>
<li>
<br><span><i>--- </i><span></li>
<li>
<br><span><i>--- </i><span></li>



</body></html>