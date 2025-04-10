<!DOCTYPE html><html><head></head><body>
<h2>Remote Access Research and Intergration</h2>
<br>
<h3>Assignment Prompt:</h3>
<span>We've hired Tanisha,  a remote systems administrator.  This administrator will have access to our most sensitive systems via MGMT02 on the MGMT Segment.  We need to ensure that the access method is secure, encrypted and features multiple authentication steps.  

Your job is to allow Tanisha the ability to administer the network via RDP session into MGMT02.  You will research and deploy a VPN solution to make this happen.  The VPN server should be deployed to either edge01 or jump.  You have wide discretion in picking the solution to use.  Some of these include OpenVPN, Wireguard, Zerotier, Radius, Teleport as well as many others.  You will also need to employ new firewall rules and possibly zones to enable the DMZ based VPN server to connect to MGMT02. (note, Chrome Remote Desktop is not what we are after).
</span>
<hr><br>
<h3> Wire guard Research </h3>
<ul><li>Default Port: [51820]</li>
<li></li></ul>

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
<tr><td></td><td></td></tr>
</table>











</body></html>