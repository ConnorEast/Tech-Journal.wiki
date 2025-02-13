<!DOCTYPE html>
<html>
<head></head><body>
<a href="https://github.com/ConnorEast/Tech-Journal/wiki/SYS%E2%80%90265:-SysADM-&-Net-Services"><< <i>Previous Page</i> </a>
<h1>SNMP [Simple Network Management Protocol] lab</h1>
<ul><li>RFC codes: 1157, 2573, 3413,</li><li> 3416; SNMP Ports [161/UDP , 162/UDP(SNPT Trap)].</li><li> MIB [Management Information Base]</li><li> OIB [Object]</li>

<h3>Section 1: Enable SNPM agent on FW1</h3>
<img src="https://github.com/user-attachments/assets/517c49ac-9917-4db0-a7d8-5961fab5f030">

<table> 
<tr><th>Command Used</th><th>Terminal Used</th><th>Purpose</th></tr>
<tr><td>nmtui</td><td></td><td></td></tr>
<tr><td>adduser connor</td><td></td><td></td></tr>
<tr><td>sudo usermod -aG wheel connor</td><td></td><td></td></tr>
<tr><td>passwd connor</td><td></td><td></td></tr>
<tr><td>vi /etc/ssh/sshd_config</td><td></td><td>Go to and edit the file configuration so that "PermitRootLogin" is set to no</td></tr>
<tr><td>systemctl restart sshd</td><td></td><td></td></tr>
<tr><td>sudo yum install net-snmp-utils</td><td></td><td>This command installs the SNMP utilities needed for loging</td></tr>
<tr><td>vi etc/resolv.conf</td><td></td><td>Used this command to confirm I had properly attached east.local as a searchable address</td></tr>
<tr><td>snmpwalk -Os -c SYS265 -v2c fw01-east system</td><td></td><td></td></tr>
</table>

<h3>Section 2: Installing SNMPD on Web01</h3>
<table> 
<tr><th>Command Used</th><th>Terminal Used</th><th>Purpose</th></tr>
<tr><td>nmtui</td><td></td><td></td></tr>
<tr><td>adduser connor</td><td></td><td></td></tr>
<tr><td>sudo usermod -aG wheel connor</td><td></td><td></td></tr>
<tr><td>ssh connor@10.0.5.100 </td><td></td><td></td></tr>
<tr><td>sudo yum install net-snmp-utils net-snmp</td><td></td><td></td></tr>
<tr><td>cp /etc/snmp/snmpd.conf /etc/snmp/outdated-snmp.conf</td><td></td><td></td></tr>
<tr><td>sudo vi /etc/snmp/snmpd.conf</td><td></td><td>Make sure the document has the following data: 
<ul>
<li>com2sec myNetwork 10.0.5.0/24 SYS265</li>
<li>group myROGroup v2c myNetwork</li>
<li>view all included .1 80</li>
<li>access myROGroup "" any noauth exact all none none</li>
</ul>
</td></tr>
<tr><td>sudo systemctl enable snmpd</td><td></td><td></td></tr>
<tr><td>sudo systemctl start snmpd</td><td></td><td></td></tr>
<tr><td>sudo firewall-cmd --permanent --add-port=161/udp</td><td></td><td>Allows Permanent SNMP traffic flow.</td></tr>
<tr><td></td><td></td><td></td></tr>
</table>

<h3>Section 3 Command List</h3>
<table> 
<tr><th>Command Used</th><th>Terminal Used</th><th>Purpose</th></tr>
<tr><td></td><td></td><td></td></tr>
<tr><td></td><td></td><td></td></tr>
<tr><td></td><td></td><td></td></tr>
<tr><td></td><td></td><td></td></tr>
<tr><td></td><td></td><td></td></tr>
<tr><td></td><td></td><td></td></tr>
<tr><td></td><td></td><td></td></tr>
<tr><td></td><td></td><td></td></tr>
<tr><td></td><td></td><td></td></tr>
<tr><td></td><td></td><td></td></tr>
<tr><td></td><td></td><td></td></tr>
</table>

<h4>Deliverable 1: SNMP Values</h4>
<img src="https://github.com/user-attachments/assets/f54321c6-d64c-4a54-8116-7ce8dd04c40f">

<h4>Deliverable 2: SNMP values on Web01/AD01/MGMT01</h4>
<img src="https://github.com/user-attachments/assets/993102e9-fd65-442c-845f-5259d2139534">
<img src="https://github.com/user-attachments/assets/2fb4a994-5ce2-4b90-8696-b1159e616056">
<img src="https://github.com/user-attachments/assets/701f5b01-c9de-412b-814e-0c654d7ba442">

<h4>Deliverable 3:</h4>
<img src="https://github.com/user-attachments/assets/bf8c6dc6-5925-4a91-9a43-25a3e2dc4b28">

<h4>Deliverable 4:</h4>
<img src="https://github.com/user-attachments/assets/97e9b7dd-1054-4f39-95ea-97d5d177ec23">



</body>
</html>