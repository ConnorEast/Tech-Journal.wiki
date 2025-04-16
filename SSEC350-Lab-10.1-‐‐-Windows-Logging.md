<!DOCTYPE html>
<html><head></head><body>
<h2>Windows Logging Lab</h2>
<p>For this lab we will be setting up logging, through wazuh for our internal network. This will require a total of at least 14 port firewall rules to be added to our network. 9 TCP and 5 UDP. Below are the expectations for the course</p>
<ul>
<li><b>Disable Traveler, NGINX, and Jump [Unless Jump hosts Wazuh]</b>
<br><span>--- My Jump box hosts Wazuh and by proxy is exempt from this.</span></li>
<li><b>Active Directory Domain Services must be installed on MGMT02</b>
<br><span>--- </li>
<li><b>Access to the following ports must be allowed through the firewall</b>
<br><span>--- For the port group use the vyos port group commands. Said commands are linked.</li></ul>
<br><table><tr><th>Non-Ephemeral Port</th><th>Purpose</th></tr>
<tr><td><b><i>UDP:</i></b> Port 88</td><td></td></tr>
<tr><td><b><i>UDP:</i></b> Port 138</td><td></td></tr>
<tr><td><b><i>UDP:</i></b> Port 389</td><td></td></tr>
<tr><td><b><i>TCP:</i></b> Port 135</td><td></td></tr>
<tr><td><b><i>TCP:</i></b> Port 636</td><td></td></tr>
<tr><td><b><i>TCP:</i></b> Port 3269</td><td></td></tr>
<tr><td><b><i>TCP:</i></b> Port 3268</td><td></td></tr>
<tr><td><b><i>TCP:</i></b> Port 139</td><td></td></tr>
<tr><td><b><i>UDP_TCP:</i></b> Port 464</td><td></td></tr>
<tr><td><b><i>UDP_TCP:</i></b> Port 445</td><td></td></tr>
<tr><td><b><i>UDP_TCP:</i></b> Port 335</td><td></td></tr>
<tr><td><b><i>UDP_TCP:</i></b> Port 53</td><td></td></tr>
<tr><td><b><i>UDP_TCP:</i></b> Port 128</td><td></td></tr>
<tr><th>Ephemeral Port</th><th>Purpose</th></tr>
<tr><td><b><i>UDP_TCP:</i></b><a href="https://docs.vyos.io/en/latest/configuration/firewall/groups.html"> Ports 1025-5000</a></td><td></td></tr>
<tr><td><b><i>UDP_TCP:</i></b><a href="https://docs.vyos.io/en/latest/configuration/firewall/groups.html">Port 49152-65535</a></td><td></td></tr></table>
<ul>
<li> Figure out how to install Wazuh Agents on WKs1 and MGMT02
<br><span>--- </span></li>
<li> AD joining wks1 to your MGMT 2 AD Forest
<br><span>--- </span></li>
<li> Be able to RDP from WKs1 to MGMT02 using Valid AD credentials
<br><span>--- </span></li>
</ul>
<br><hr>
<ul>
<li><b><i>MGMT Box Installation</i></b>
<br>--- Go to Server Manager.
<br>--- Select "Add Roles and Features".
<br>--- Select "MGMT02-East" as your server in server selection.
<br>--- Under Server Roles select "Active Directory Domain Services".
<br>--- Complete the install and promote the Server.
<br>--- For the "Deployment Configuration" section add the domain name east.local
<br>--- Set a DSRM password
<br>--- Commit all changes and allow server to restart</li>
<br><img src="https://github.com/user-attachments/assets/49eaf554-f519-4ab0-9970-df6687794add"><br>
<hr?>
<li><b><i>Management Firewall commands</i></b>
<br><pre>
# Allow AD traffic from LAN to MGMT02 (main services)
set firewall name LAN-to-MGMT rule 40 action 'accept'
set firewall name LAN-to-MGMT rule 40 description 'Allow AD traffic to MGMT02'
set firewall name LAN-to-MGMT rule 40 destination address '172.16.200.11'
set firewall name LAN-to-MGMT rule 40 protocol 'tcp_udp'
set firewall name LAN-to-MGMT rule 40 destination port '53,88,123,135,137-139,389,445,464,636,3268,3269'
set firewall name LAN-to-MGMT rule 40 source address '172.16.150.0/24'

# Allow dynamic RPC ports
set firewall name LAN-to-MGMT rule 41 action 'accept'
set firewall name LAN-to-MGMT rule 41 description 'Allow AD dynamic RPC ports'
set firewall name LAN-to-MGMT rule 41 destination address '172.16.200.11'
set firewall name LAN-to-MGMT rule 41 protocol 'tcp_udp'
set firewall name LAN-to-MGMT rule 41 destination port '49152-65535'
set firewall name LAN-to-MGMT rule 41 source address '172.16.150.0/24'

</pre></li><hr><br>
<li><b><i>Domain Joining Windows Box</i></b>
<br>--- Go to "System and security"
<br>--- Go to System and select "Change Settings"
<br>--- In System Properties select "Change"
<br>--- Change the type to Domain and enter the forest name
<br>--- Use Administrative level account to complete setup</li>
<br><img src="https://github.com/user-attachments/assets/f049a24a-5140-413c-ac2b-66d285a53372"><br>


<br><hr>
<h2>Deliverables</h2>
<h4>Deliverable 1:</h4>
<img src="https://github.com/user-attachments/assets/22282f98-a835-4776-831a-1065eedbdb77">
<h4>Deliverable 2:</h4>

<h4>Deliverable 3:</h4>

<h4>Deliverable 4:</h4>

<h4>Deliverable 5:</h4>

<h4>Deliverable 6:</h4>

<h4>Deliverable 7:</h4>









</body></html>