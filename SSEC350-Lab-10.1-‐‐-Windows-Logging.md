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
<tr><td><b><i>UDP:</i></b> Port </td><td></td></tr>
<tr><td><b><i>TCP:</i></b> Port 3269</td><td></td></tr>
<tr><td><b><i>TCP:</i></b> Port 3268</td><td></td></tr>
<tr><td><b><i>TCP:</i></b> Port 139</td><td></td></tr>
<tr><td><b><i>UDP_TCP:</i></b> Port 464</td><td></td></tr>
<tr><td><b><i>UDP_TCP:</i></b> Port 445</td><td></td></tr>
<tr><td><b><i>UDP_TCP:</i></b> Port 335</td><td></td></tr>
<tr><td><b><i>UDP_TCP:</i></b> Port 53</td><td></td></tr>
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
<li>
<br>--- 
<br>--- 
<br>--- 
<br>--- 
<br>--- 
<br>--- 
</li>


<br><hr>
<h2>Deliverables</h2>
<h4>Deliverable 1:</h4>

<h4>Deliverable 2:</h4>

<h4>Deliverable 3:</h4>

<h4>Deliverable 4:</h4>

<h4>Deliverable 5:</h4>

<h4>Deliverable 6:</h4>

<h4>Deliverable 7:</h4>









</body></html>