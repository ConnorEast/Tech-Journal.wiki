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
<li>Step 5:</li>
</ul>
<table><tr><th>Steps</th><th>Commands Used</th></tr>
<tr><td>Step 1:</td><td>Command 1: "passwd"</td></tr>
<tr><td>Step 2:</td><td><ul><li>Command 1: "sudo -i"</li><li>Command 2: "adduser connor"</li><li>Command 3:"sudo usermod -aG sudo connor"</li></td></tr>
<tr><td>Step 3:</td><td>Command 1: "sudo hostnamectl set-hostname rw01-East"</td></tr>
<tr><td>Step 4:</td><td><ul><li>Command 1: "nmtui"</li><li>Set the data equal to the data in the Ip document</li></ul></td></tr>
<tr><td></td><td></td></tr>
</table>
</section>
<section>
<h3><b><i>FW01 Setup</i></b></h3>
<ul>
<li>Step 1: Change Hostname</li>
<li>Step 2: Set Interface Descriptions for each interface</li>
<li>Step 3: SET IPs to interfaces</li>
<li>Step 4: Gateway And DNS</li>
<li>Step 5:</li>
</ul>
<table><tr><th>Steps</th><th>Commands Used</th></tr>
<tr><td>Step 1:</td><td><ul><li>configure</li><li>set system host-name fw1-yourname</li><li>commit</li><li>Save</li><li>Exit</li></ul></td></tr>
<tr><td>Step 2:</td><td><ul><li>configure</li><li>set interfaces ethernet eth0 description sec350-Wan</li><li>set interfaces ethernet eth1 description smz</li><li>set interfaces ethernet eth2 description lan</li><li>commit</li><li>Save</li><li>Exit</li></ul></td></tr>
<tr><td>Step 3:</td><td><li>configure</li><li>set interfaces ethernet eth0 address 10.0.17.132/24</li><li>set interfaces ethernet eth1 address 172.16.50.2/29</li> <li>set interfaces ethernet eth2 address 172.16.150.2/24</li></td></tr>
<tr><td>Step 4:</td><td></td></tr>
</table>
</section>



<div>
<h2>Deliverables</h2>
<h5>Deliverable 1: Champlain</h5>
<img src="https://github.com/user-attachments/assets/21bb0a82-9152-4122-b757-8b5375dd0159">
<h5>Deliverable 2: Ping google</h5>
<img src="https://github.com/user-attachments/assets/9ba4c721-fc20-4932-b9d7-b8f888b13391">

![{B194B44F-C428-4C52-A402-AC8FC35F94C7}](https://github.com/user-attachments/assets/ca65fc1c-d665-489f-a03d-64aed4314744)

</div>

</body>
</html>

</body>
</html>