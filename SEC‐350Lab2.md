<!DOCTYPE html>
<html>
<head></head>
<body>
<a href ="https://github.com/ConnorEast/Tech-Journal/wiki/SEC%E2%80%90350-Enterprise-&-Net-Security"> < Previous Page </a>
<h1> Lab2 </h1>
<hr>
<h3>Section 1 Standardization on Time (System: RW01)</h3>
<table> 
<tr><th>Command Used</th><th>Terminal Used</th><th>Purpose</th></tr>
<tr><td>sudo vi etc/rsyslog.conf</td><td>CMD</td><td>Commenting out of line "$ActionFileDefaultTemplate RSYSLOG_TraditionalFileFormat" This will allow for us to list out all date time data in log messages</td></tr>
<tr><td>logger -t test whattimeisit2</td><td>CMD</td><td>Adds a new piece of data "whattimeisit2" to the rsyslog file</td></tr>
<tr><td>sudo cat /var/log/syslog | grep whattimeisit</td><td>CMD</td><td>Prints the contents of syslog where the data has in it "whattimeisit"</td></tr>
<tr><td>ssh connor@172.16.50.3</td><td>CMD</td><td> remote access to the web server through the user "connor". The web server IP being 172.16.50.3</td></tr>
<tr><td>ssh connor@172.16.50.5</td><td>CMD</td><td>remote access to the log server through the user "connor". The log server's IP being 172.16.50.5</td></tr>
</table>
<h4> Deliverable 1: </h4>
<img src="https://github.com/user-attachments/assets/c4ac49d4-4344-40ce-be71-cf325e714109">
<h4> Deliverable 2: </h4>
<img src="https://github.com/user-attachments/assets/d482e1c4-6340-4449-8cf6-fb46de4d8566">
<h4> Deliverable 3: </h4>
<img src="https://github.com/user-attachments/assets/a8c6fccf-3c8d-4c39-850c-b9b11d07aff9">


<hr>














<h3>Section 2 Syslog Organization on log1</h3>
<table> 
<tr><th>Command Used</th><th>Terminal Used</th><th>Purpose</th></tr>
<tr><td>nmtui</td><td>CMD [MGMT]</td><td>Set the IP to 192.168.150.3/24. Change the default gateway to 192.168.150.2</td></tr>
<tr><td>sudo adduser connor</td><td>CMD</td><td>Creates a user named connor</td></tr>
<tr><td>sudo usermod -aG sudo connor</td><td>CMD</td><td>Adds connor to the sudo group</td></tr>
<tr><td>sudo passwd champuser</td><td>CMD</td><td>Changes the default password of the champuser account</td></tr>
<tr><th><b>NAT Forwarding on Firewall</b></th></tr>
<tr><td>set nat source rule 20 description "NAT FROM DMZ to WAN"</td><td>CLI</td><td>Sets a description for the new rule</td></tr>
<tr><td>set nat source rule 20 outbound-interface eth0</td><td>CLI</td><td>Applies the new rule facing outbound in order to allow for network traffic flow</td></tr>
<tr><td>set nat source rule 20 source address 172.16.150.0/24</td><td>CLI</td><td>Sets the source address equal to the network address of the LAN network</td></tr>
<tr><td>set nat source rule 20 translation address masquerade</td><td>CLI</td><td>This command allows for the data being sent to be mapped to a forward facing network address.</td></tr>
<tr><td>set service dns forwarding listen-address 172.16.150.2</td><td>CLI</td><td>Sets DNS to listen to the LANS default gateway</td></tr>
<tr><td>commit save</td><td>CLI</td><td>Saves the commands used previously</td></tr>
<tr><th><b>Installing Chrome Remote Desktop Manager</b></th></tr>
<tr><td>ssh-keygen</td><td>MGMT CLI</td><td>Go through generalized Setup</td></tr>
<tr><td>ssh-copy-id connor@172.16.50.5</td><td>MGMT CLI</td><td></td></tr>
<tr><td>ssh connor@172.16.50.5</td><td>MGMT CLI</td><td></td></tr>
<tr><td>vi /etc/rsyslog.conf</td><td>Rem-Log CLI</td><td>Comment out the following lines to decrease rule overlap issues
<ul>
<li></li>
<li></li>
<li></li>
<li></li>
</ul>
</td></tr>
<tr><td>cd /var/log</td><td>Rem-Log CLI</td><td></td></tr>
<tr><td>wget https://raw.githubusercontent.com/gmcyber/sec350-share/main/03-sec350.conf</td><td>Rem-Log CLI</td><td></td></tr>
<tr><td>cat 03-sec350.conf</td><td>Rem-Log CLI</td><td></td></tr>
<tr><td>FW01 - Logging Events</td></tr>
<tr><td>set system syslog host 172.16.50.5 facility authpriv level info</td><td>FW01 CLI</td><td></td></tr>
<tr><td>commit save</td><td></td>FW01 CLI<td></td></tr>
<tr><td>exit exit, Reloggin</td>FW01 CLI<td></td><td></td></tr>
<tr><th><b><i>Log Server Commands - Install Tree</i></b></th></tr>
<tr><td>repo_file=/etc/yum.repos.d/CentOS-Base.repo</td><td></td><td></td></tr>
<tr><td>cp ${repo_file} ~/CentOS-Base.repo.backup</td><td></td><td></td></tr>
<tr><td>sudo sed -i s/mirrorlist.centos.org/vault.centos.org/ ${repo_file}</td><td></td><td></td></tr>
<tr><td>sudo sed -i s/mirror.centos.org/vault.centos.org/ ${repo_file}</td><td></td><td></td></tr>
<tr><td>sudo yum clean all</td><td></td><td></td></tr>
<tr><td>sudo yum install tree</td><td></td><td></td></tr>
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
<tr><td></td><td></td><td></td></tr>
<tr><td></td><td></td><td></td></tr>
<tr><td></td><td></td><td></td></tr>
<tr><td></td><td></td><td></td></tr>
<tr><td></td><td></td><td></td></tr>
</table>
<hr>
<h3>Deliverable 1: Remote Access</h3>
<img src="https://github.com/user-attachments/assets/993aacf8-51c8-4d03-b971-c14ecdaff333">
<img src="https://github.com/user-attachments/assets/990a4f5b-09d2-4cbf-84ab-11d7733e9fb8">
<h3>Deliverable 2: Seperated Logs</h3>
<img width="100%" alt="image" src="https://github.com/user-attachments/assets/a9a4c112-0662-45a7-92b5-bbd0d2c5e50f" />

<h3>Deliverable 3: Failed Log In Logs</h3>
<img width="100%" alt="image" src="https://github.com/user-attachments/assets/bbfe999c-cf99-4047-9cbd-e9512f5b9b42" />

<h4>Deliverable 4: Tree Thing</h4>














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











</body></html>