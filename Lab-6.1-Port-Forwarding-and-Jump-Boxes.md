<!DOCTYPE html>
<html><head></head><body>
<h3>Section 1: static route masking</h3>
<table><tr><th>Box</th><th>Command</th><th>Purpose / Image</th></tr>
<tr><td>RW01 [CLI]</td><td>ip route</td><td></td></tr>
<tr><td>RW01 [CLI]</td><td>sudo ip route del 172.16.50.0/29 via 10.0.17.132</td><td></td></tr>
<tr><td>FW01 [Conf]</td><td>set nat destination rule 10 inbound-inteface eth0</td><td></td></tr>
<tr><td>FW01 [Conf]</td><td>set nat destination rule 10 translation address 172.16.50.3</td><td></td></tr>
<tr><td>FW01 [Conf]</td><td>set nat destination rule 10 translation port 80</td><td></td></tr>
<tr><td>FW01 [Conf]</td><td>set nat destination rule 10 protocol tcp</td><td></td></tr>
<tr><td>FW01 [Conf]</td><td>set nat source rule 10 description "HTTP->web01"</td><td></td></tr>
<tr><td>FW01 [Conf]</td><td>set nat source rule 10 destination port 80</td><td>
<img src="https://github.com/user-attachments/assets/cf4c292e-028e-43f0-aff4-80a37b59b8d8">
</td></tr>
</table>
<div>
<h3>Troubleshooting Steps:</h3><ul>
<li><b><i> (FW)[Show interfaces] >>> Use to confirm you know how your device is structured</i></b></li>
<li><b><i> (FW)[show nat destination rule] >>> Use to confirm proper syntax of rule </i></b></li>
<li><b><i> (FW)[show firewall] >>> use outside of configure mode to check packets</i></b></li>
<li><b><i> (FW)[reboot] >>> Reboots the box incase cached data is what's causing the issues</i></b></li>
<li><b><i> (RW)[ip route] >>> confirms we have removed the appropriate rule</i></b></li>
<li><b><i> (web01)[systemctl restart httpd] >>> If all else fails restart dependencies.</i></b></li>
</ul></div>
<hr>
<br>
<h3>Deliverable 1: Deleting Default Route</h3>
<img src="https://github.com/user-attachments/assets/535799ed-3e72-4258-8993-76cb2094f569">
<hr>
<h3>Deliverable 2: </h3>
<img src="https://github.com/user-attachments/assets/c84b422a-40d1-443c-9107-84f54be02a20">
<br><hr>
<h3> Jump Box Setup</h3>
<h5>General information</h5>
<ul>
<li>Jump box is Wazuh</li>
<li>Jump boxes are used for remote access through a a regulated and non-bruteforcable service</li>
<li>Jump boxes typically use SSH/RDP/VPN ports for remote access</li>
</ul>
<table><tr><th>Box</th><th>Command</th><th>Purpose / Image</th></tr>
<tr><td>Vsphere</td><td><ul>
<li>Right click "jump-SEC350-02" and select properties</li>
<li>Change the network adapter to be on the DMZ</li>
</ul></td><td>
<img src="https://github.com/user-attachments/assets/5a8d1807-645f-47d4-8c90-fda4932685cb">
</td></tr>
<tr><td><b><i>Wazuh (CLI)</i></b></td><td>cd /etc/netplan</td><td></td></tr>
<tr><td><b><i>Wazuh (CLI)</i></b></td><td>vi 00-installer-config.yaml</td><td>
<img src="https://github.com/user-attachments/assets/f835ddf1-6d17-4373-b58c-fbcfc3f36244">
</td></tr>
<tr><td><b><i>Wazuh (CLI) </i></b></td><td>sudo netplan apply</td><td></td></tr>
<tr><td><b><i>Wazuh (CLI) </i></b></td><td>hostnamectl set-hostname jump-east</td><td></td></tr>
</table>

<h3>Deliverable 3:</h3>
<img src="https://github.com/user-attachments/assets/cb0c22ce-96a0-4457-b39c-10426a0ec9ac">
<br><hr>
<h3>SSH</h3>
<table><tr><th>box</th><th>Command</th><th>Purpose / Image</th></tr>
<tr><td>FW01 (CLI)</td><td>show firewall name LAN-to-DMZ</td><td>
<img src="https://github.com/user-attachments/assets/69c50c30-6f89-4581-a44d-d3a4710ebee6">
</td></tr>
<tr><td>FW01 (CLI)</td><td>show configuration commands | match service ssh</td><td></td></tr>
<tr><td>FW01 (CLI)</td><td>del service ssh listen-address 0.0.0.0</td><td></td></tr>
<tr><td>FW01 (CLI)</td><td>set service ssh listen-address 172.16.150.2</td><td></td></tr>
</table>
<table><tr><th>Box</th><th>Command</th><th>Purpose / Image</th></tr>
<tr><td>FW01 (CLI)</td><td>set firewall name DMZ-to-WAN rule 998 action accept</td><td></td></tr>
<tr><td>FW01 (CLI)</td><td>set firewall name DMZ-to-WAN rule 998 source address 172.16.50.3</td><td></td></tr>
<tr><td>FW01 (CLI)</td><td>Commit Save</td><td></td></tr>
<tr><td>JUMP-east (CLI)</td><td>ssh champuser@10.0.17.32</td><td>
<img src="https://github.com/user-attachments/assets/91cf4631-bb8d-4758-b9a5-f5ff5816cb15">
</td></tr>
<tr><td>RW01 (CLI)</td><td>ssh-keygen -t rsa -C "Sec350-Key"</td><td>
<img src="https://github.com/user-attachments/assets/3e765a7a-ee85-48d2-83fc-1d5b9ff5c824">
</td></tr>
<tr><td>RW01 (CLI)</td><td>
<ul>
<li>cd /home/champuser/.ssh</li>
<li>ls</li>
</ul>
</td><td>
<img src="https://github.com/user-attachments/assets/1e4095e6-f90a-4ec8-b186-8d38425b5d68">
</td></tr>
<tr><td>JUMP-east (CLI)</td><td>scp champuser@10.0.17.32:/home/champuser/.ssh/id_rsa.pub /home</td><td>Downloads the public key from RW01 over to jump and saves it in "cd /home"</td></tr>
<tr><td>FW01 (CLI)</td><td>disable firewall name DMZ-to-WAN rule 998</td><td></td></tr>
<tr><td>JUMP-east (CLI)</td><td>sudo useradd -m -d /home/connor.jump -s /bin/bash connor.jump</td><td></td></tr>
<tr><td>JUMP-east (CLI)</td><td>sudo mkdir /home/connor.jump/.ssh</td><td></td></tr>
<tr><td>JUMP-east (CLI)</td><td>sudo cp /home/id_rsa.pub /home/connor.jump/.ssh/authorized_keys</td><td></td></tr>
<tr><td>JUMP-east (CLI)</td><td>sudo chmod 700 /home/connor.jump/.ssh</td><td></td></tr>
<tr><td>JUMP-east (CLI)</td><td>sudo chmod 600 /home/connor.jump/.ssh/authorized_keys</td><td></td></tr>
<tr><td>JUMP-east (CLI)</td><td>sudo chown -R connor.jump:connor.jump /home/connor.jump/.ssh</td><td></td></tr>
<tr><td>JUMP-east (CLI)</td><td>
<ul><li>vi /etc/ssh/sshd_config</li>
<li>Located "Pubkey authentication and uncomment it"</li>
</td><td>
<img src="https://github.com/user-attachments/assets/75907b76-2e54-4a71-81b7-909ecbe4941a">
</td></tr>
<tr><td>JUMP-east (CLI)</td><td> systemctl restart sshd</td><td></td></tr>
</table>
<h3>Firewall</h3>
<table><tr><th>Box</th><th>Command</th><th>Purpose / Image</th></tr>
<tr><td>FW01 (CLI)</td><td>set firewall name WAN-to-DMZ rule 20 action accept</td><td></td></tr>
<tr><td>FW01 (CLI)</td><td>set firewall name WAN-to-DMZ rule 20 descriptiong ".ssh ability"</td><td></td></tr>
<tr><td>FW01 (CLI)</td><td>set firewall name WAN-to-DMZ rule 20 destination address 172.16.50.4</td><td></td></tr>
<tr><td>FW01 (CLI)</td><td>set firewall name WAN-to-DMZ rule 20 destination port 22</td><td>
<img src="https://github.com/user-attachments/assets/7d6b927d-3677-42a9-b4a0-b1d4973fe19d">
</td></tr>
<tr><td>FW01 (CLI)</td><td>set firewall name WAN-to-DMZ rule 20 protocol tcp</td><td></td></tr>
<tr><td>FW01 (CLI)</td><td>set nat destination rule 20 description "ssh to jump"</td><td></td></tr>
<tr><td>FW01 (CLI)</td><td>set nat destination rule 20 inbound-interface eth0</td><td></td></tr>
<tr><td>FW01 (CLI)</td><td>set nat destination rule 20 destination port 22</td><td></td></tr>
<tr><td>FW01 (CLI)</td><td>set nat destination rule 20 protocol tcp</td><td></td></tr>
<tr><td>FW01 (CLI)</td><td>set nat destination rule 20 translation address 172.16.50.4</td><td></td></tr>
<tr><td>FW01 (CLI)</td><td>set nat destination rule 20 protocol port 22</td><td></td></tr>
<tr><td>RW01 (CLI)</td><td>ssh -i /home/champuser/.ssh/id_rsa connor.jump@10.0.17.132</td><td></td></tr>
</table>
<h3>Deliverable 4</h3>
<img src="https://github.com/user-attachments/assets/571b22e4-343f-4458-a78d-4212d40ff631">
<img src="https://github.com/user-attachments/assets/624d6301-719d-4f0b-8019-fbac33428daf">
<hr><br>
<h3>Priviledged User Creation</h3>
<table><tr><th>Box</th><th>Command</th><th>Purpose / Image</th></tr>
<tr><td>JUMP-east (CLI)</td><td>sudo useradd -m -d /home/connor -s /bin/bash connor</td><td></td></tr>
<tr><td>JUMP-east (CLI)</td><td>sudo mkdir /home/connor/.ssh</td><td></td></tr>
<tr><td>JUMP-east (CLI)</td><td>sudo touch /home/connor/.ssh/authorized_keys</td><td></td></tr>
<tr><td>JUMP-east (CLI)</td><td>sudo chmod 700 /home/connor/.ssh</td><td></td></tr>
<tr><td>JUMP-east (CLI)</td><td>sudo chmod 600 /home/connor/.ssh/authorized_keys</td><td></td></tr>
<tr><td>JUMP-east (CLI)</td><td>sudo chorn -R connor:connor /home/connor/.ssh</td><td></td></tr>
<tr><td>JUMP-east (CLI)</td><td>echo "connor ALL=(ALL) NOPASSWD:ALL" | sudo tee /etc/sudoers.d/connor</td><td></td></tr>
<tr><td>MGMT01</td><td></td><td></td></tr>
<tr><td>MGMT01</td><td></td><td></td></tr>
<tr><td>MGMT01</td><td></td><td></td></tr>
</table>




















<hr>
<table><tr><th>Step</th><th>Command</th><th>Purpose / Image</th></tr>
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