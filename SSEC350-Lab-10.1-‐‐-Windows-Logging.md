<!DOCTYPE html>
<html><head></head><body>
<h2>Windows Logging Lab</h2>
<p>For this lab we will be setting up logging, through wazuh for our internal network. This will require a total of at least 14 port firewall rules to be added to our network. 9 TCP and 5 UDP. Below are the expectations for the course</p>
<ul>
<li>Disable Traveler, NGINX, and Jump [Unless Jump hosts Wazuh]
<br><span>--- My Jump box hosts Wazuh and by proxy is exempt from this.</span></li>
<li>Active Directory Domain Services must be installed on MGMT02
<br><span>--- </li>
<li>Access to the following ports must be allowed through the firewall</li></ul>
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
<tr><td><b><i>UDP_TCP:</i></b> Ports 1025-5000</td><td></td></tr>
<tr><td><b><i>UDP_TCP:</i></b> Port 49152-65535</td><td></td></tr></table>
<ul>
<li>
<br><span>--- </span></li>
<li>
<br><span>--- </span></li>
<li>
<br><span>--- </span></li>
</ul>
<br><hr>











<ul>
<li>
<br><span>--- </span></li>
<li>
<br><span>--- </span></li>
<li>
<br><span>--- </span></li>
<li>
<br><span>--- </span></li>
<li>
<br><span>--- </span></li>
<li>
<br><span>--- </span></li>
</ul>









</body></html>