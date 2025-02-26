<!DOCTYPE html>
<html><head></head><body>
<h3> >>> <b>Pre-Requisits:</b> </h3>
<table> <tr><th>Box</th><th>Command</th><th>Reason / Image</th>
<tr><td><b><i>[FW01-East]<i>(CLI configure)</i></b></td>
<td>Set firewall name WAN-to-DMZ rule 1 action accept</td>
<td></td></tr>
<tr><td><b><i>[FW01-East]<i>(CLI configure)</i></b></td>
<td>set firewall name WAN-to-DMZ rule 1 state establish enabled</td>
<td>
<img src="https://github.com/user-attachments/assets/2fb73f54-32a1-486a-b47c-8608bd7bcf4d" width="100%">
</td></tr>
<tr><td><b><i>[FW01-East]<i>(CLI configure)</i></b></td>
<td>set firewall name DMZ-to-WAN rule 999 action accept</td>
<td></td></tr>
<tr><td><b><i>[FW01-East]<i>(CLI configure)</i></b></td>
<td>set firewall name DMZ-to-WAN rule 999 source address 172.16.50.3</td>
<td>
<img src="https://github.com/user-attachments/assets/e29b47d3-b4a5-4acf-96df-004269f97722" width="100%">
</td></tr>
</table>
<br>
<hr>
<section>
<h3><b>Lab Goal:</b></h3>
<h4>In this lab we are going to augment web01 by adding a web application firewall (WAF).  The wazuh agent should currently be able to forward apache error logs so a good deal of our work is done for us already.  We are then going to run malicious http requests against web01 to see how our WAF performs.</h4>
</section>
<hr>
<br>
<br>
<h3>Section 1: Installing mod security</h3>
<table> <tr><th>Box</th><th>Command</th><th>Reason / Image</th>
<tr><td><b><i>[Web01-East]</i></b></td>
<td>sudo yum install mod_security mod_security_crs php php-common php-opcache php-cli php-gd php-curl php-mysqlnd -y</td>
<td>
<img src="https://github.com/user-attachments/assets/4d62d91b-ad9e-4152-bce8-b05730f1c8f1">
</td></tr>
<tr><td><b><i>[FW01-East](configure)</i></b></td>
<td>set firewall rule name WAN-to-DMZ rule 999 disable</td>
<td>Disables the firewall rule created. make sure to commit and save following this command</td></tr>
<tr><td><b><i>[RW01-East]</i></b></td>
<td>sudo apt upgrade</td>
<td></td></tr>
<tr><td><b><i>[RW01-East]</i></b></td>
<td>sudo apt update</td>
<td></td></tr>
<tr><td><b><i>[RW01-East]</i></b></td>
<td>sudo apt install curl -y</td>
<td></td></tr>
<tr><td><b><i>[Web01-East]</i></b></td>
<td>vi /var/www/html/index.html</td>
<td>
![{44EE99AA-C5F6-4362-A328-877C3747804A}](https://github.com/user-attachments/assets/cca840ea-77b8-41c0-ae2d-bebfa21ba7b2)
</td></tr>
<tr><td><b><i>[Web01-East]</i></b></td>
<td>vi /var/www/html/index.php</td>
<td>
![{6767502A-7457-4A3A-B8D5-536C54043306}](https://github.com/user-attachments/assets/aae06208-ca51-486c-90d7-c22dc78158b6)
</td></tr>
<tr><td><b><i>[Web01-East]</i></b></td>
<td>mv index.html index</td>
<td></td></tr>
<tr><td><b><i>[Web01-East]</i></b></td>
<td>rm /etc/httpd/conf.d/welcome.conf</td>
<td></td></tr>
<tr><td><b><i>[Web01-East]</i></b></td>
<td>systemctl restart httpd</td>
<td></td></tr>
</table>











<h3>Deliverable 1: Security 2 Module test</h3>
<img src="https://github.com/user-attachments/assets/7e0164e2-124c-41b5-a4a7-8cc8bf212e78" width="700px">
<img src="https://github.com/user-attachments/assets/a406fc32-7de3-4de1-be1a-5a626cd22633" width="700px">
<h3>Deliverable 2: </h3>
<img src="https://github.com/user-attachments/assets/77e2cbf9-0c2b-4b06-b04d-88a05f00c7f5" width="700px">
<h3>Deliverable 3: Web command /sbin/ifconfig</h3>
<img src="https://github.com/user-attachments/assets/c228e803-63eb-494c-b01d-750881bbe575">
<h3>Deliverable 4: Shadow Folder Catting </h3>
<img src="https://github.com/user-attachments/assets/0879ef75-f366-4c86-9875-8de36bc1f6a4">
<h3>Deliverable 5: </h3>
<img src="https://github.com/user-attachments/assets/658f9267-11f4-4433-96fa-037e8597c7d7">
<h3> Deliverable 6 </h3>
<img src="https://github.com/user-attachments/assets/653b72c7-9fae-4b23-b478-a4f94db3730e">









<br>
<hr>
<h3>Issues:</h3>
<h4>Issue 1: No curl</h4>
<img src="https://github.com/user-attachments/assets/2b0b8c4a-2b67-4d1d-a944-719a1548a8ea" width="700px">
<p> The second deliverable requires curl which is not installed on rw01.





<table> <tr><th>Box</th><th>Command</th><th>Reason / Image</th>
<tr><td></td>
<td></td>
<td></td></tr>
<tr><td></td>
<td></td>
<td></td></tr>
<tr><td></td>
<td></td>
<td></td></tr>
<tr><td></td>
<td></td>
<td></td></tr>
<tr><td></td>
<td></td>
<td></td></tr>
<tr><td></td>
<td></td>
<td></td></tr>
<tr><td></td>
<td></td>
<td></td></tr>
<tr><td></td>
<td></td>
<td></td></tr>
</table>

</body>