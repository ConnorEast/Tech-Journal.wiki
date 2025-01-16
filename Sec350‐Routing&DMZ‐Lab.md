<!DOCTYPE html><html><head></head><body>
<h2><b><i>Lab 1 - Routing & DMZ</i></b></h2>
<h5><i>Passwords and IPs can be located <a href="https://docs.google.com/spreadsheets/d/1HO3gdRBOMMUGWgqtuvwdBW0ZautDmjlcWK1lgKrezPY/edit?gid=0#gid=0">here:</a></i></h5>
<section>
<h3><b><i>RW01 Setup</i></b></h3>
<ul>
<li>Step 1: Change the root Password</li>
<li>Step 2: Add a new sudo User named Connor</li>
<li>Step 3: Set the Hostname of the device</li>
<li>Step 4: Configure the IP for the Linux box</li>
</ul>
<table><tr><th>Steps</th><th>Commands Used</th></tr>
<tr><td>Step 1:</td><td>Command 1: "passwd"</td></tr>
<tr><td>Step 2:</td><td><ul><li>Command 1: "sudo -i"</li><li>Command 2: "adduser connor"</li><li>Command 3:"sudo usermod -aG sudo connor"</li></td></tr>
<tr><td>Step 3:</td><td>Command 1: "sudo hostnamectl set-hostname rw01-East"</td></tr>
<tr><td>Step 4:</td><td><ul><li>Command 1: "nmtui"</li><li>Set the data equal to the data in the Ip document</li></ul></td></tr>
</table>
</section>
<section>
<h3><b><i>FW01 Setup</i></b></h3>
<ul>
<li>Step 1: Change Hostname</li>
<li>Step 2: Set Interface Descriptions for each interface</li>
<li>Step 3: SET IPs to interfaces</li>
<li>Step 4: Gateway And DNS</li>
</ul>
<table><tr><th>Steps</th><th>Commands Used</th></tr>
<tr><td>Step 1:</td><td><ul><li>configure</li><li>set system host-name fw1-yourname</li><li>commit</li><li>Save</li><li>Exit</li></ul></td></tr>
<tr><td>Step 2:</td><td><ul><li>configure</li><li>set interfaces ethernet eth0 description sec350-Wan</li><li>set interfaces ethernet eth1 description smz</li><li>set interfaces ethernet eth2 description lan</li><li>commit</li><li>Save</li><li>Exit</li></ul></td></tr>
<tr><td>Step 3:</td><td><li>configure</li><li>set interfaces ethernet eth0 address 10.0.17.132/24</li><li>set interfaces ethernet eth1 address 172.16.50.2/29</li> <li>set interfaces ethernet eth2 address 172.16.150.2/24</li></td></tr>
<tr><td>Step 4:</td><td></td></tr>
</table>
<img src="https://github.com/user-attachments/assets/ca65fc1c-d665-489f-a03d-64aed4314744">
</section>
<section>
<h3><b><i>Web01 Setup</i></b></h3>
<ul>
<li>Step 1: Add sudo user</li>
<li>Step 2: Change Hostname</li>
<li>Step 3: Configure IP</li>
<li>Step 5:</li>
</ul>
<table><tr><th>Steps</th><th>Commands Used</th></tr>
<tr><td>Step 1:</td><td><ul><li>Command 1: "sudo -i"</li><li>Command 2: "adduser connor"</li><li>Command 3:"sudo usermod -aG wheel connor"</li></td></tr>
<tr><td>Step 2:</td><td>Command 1: "sudo hostnamectl set-hostname Web01-East"</td></tr>
<tr><td>Step 3:</td><td>Use the nmtui command to change networking config/td></tr></table>
</section>
<section>
<h3>Nat/DNS Setup on Firewall</h3>
<table>
<tr><th>Nat Forwarding</th></tr>
<tr><td><ul>
<li>"configure"</li>
<li>'set nat source rule 10 description "NAT FROM DMZ to WAN"'</li>
<li>'set nat source rule 10 outbound-interface eth0'</li>
<li>'set nat source rule 10 source address 172.16.50.0/29'</li>
<li>'set nat source rule 10 translation address masquerade'</li>
<li>'commit save'</li>
</ul></td></tr>
<tr><th>DNS Forwarding</th></tr>
<tr><td><ul>
<li>set service dns forwarding listen-address 172.16.50.2</li>
<li>set service dns forwarding allow-from 172.16.50.0/29</li>
<li>set service dns forwarding system</li>
<li>commit save</li>
</ul></td></tr>
</table>
</section>

<h3>WebServer Configuration</h3>
<table>
<tr><th>General Commands [Web01]</th></tr>
<tr><td><ul>
<li>"sudo systemctl status httpd"</li>
<li>"sudo yum httpd"</li>
<li>firewall-cmd -permanent --add-port 80/tcp</li>
<li>firewall-cmd -permanent --add-port 443/tcp</li>
</ul></td></tr>

<tr><th>Client Side Configuration [IE: Rw01]</th></tr>
<li>set service dns forwarding listen-address 172.16.50.2</li>
<li>set service dns forwarding allow-from 172.16.50.0/29</li>
<li>set service dns forwarding system</li>
<li>commit save</li>
</table>


<section>
<h3><b>When setting up the DMZ to be accessible from your rw01 VM, use the following commands.</b></h3>
Command 1: sudo ip route add 172.16.50.0/29 via 10.0.17.132
Command 2: Systemctl restart Network Manager
</section>

<div>
<h2>Deliverables</h2>
<h4>Deliverable 1: Champlain</h4>
<img src="https://github.com/user-attachments/assets/21bb0a82-9152-4122-b757-8b5375dd0159">
<h4>Deliverable 2: Ping google</h4>
<img src="https://github.com/user-attachments/assets/9ba4c721-fc20-4932-b9d7-b8f888b13391">
<h4>Deliverable 3:</h4>
<img src="https://github.com/user-attachments/assets/a2da59a7-16ac-43f5-bf1d-c85bcb85365b">
<h4>Deliverable 4</h4>
<img src="https://github.com/user-attachments/assets/783d8622-1801-4492-a4bf-a86d10f7875c">
<h4>Deliverable 5</h4>
<img src="https://github.com/user-attachments/assets/87346715-a1a2-45b1-94fe-2f7cf6bd1a34">
<h4>Deliverable 6: DMZ site accessible from WAN</h4>
<img width="959" alt="image" src="https://github.com/user-attachments/assets/4e69429f-97d1-4388-9295-ae6963b23308" />
<h4>Deliverable 7: </h4>
<img src="https://github.com/user-attachments/assets/de943d38-fa1c-4ca2-b08f-66a8632406d3">
<h4>Deliverable 8</h4>
<img src="https://github.com/user-attachments/assets/4c45a914-8b14-4b50-8184-c7d6be231d3a">
<h4><a href="https://github.com/ConnorEast/Tech-Journal/wiki/Vyos"> Deliverable 9: Vyos Article </h4>
<h4><a href="https://github.com/ConnorEast/Tech-Journal/wiki/syslog"> Deliverable 10: Syslog  Article </h4>

</div>

</body>
</html>

</body>
</html>