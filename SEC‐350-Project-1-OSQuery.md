<!DOCTYPE html>
<html><head></head><body>
<h2>Project 1: OS Query Guide & Notes</h2>
<h4>Goals:</h4>
<ul>
<li>Explain OSQuery from a high level</li>
<li>Install OSQuery [Linux &OR Windows]</li>
<li>Intergrate OSQuery and Wazuh</li>
<li>Demonstrate live intergration between Wazuh and OSQuery</li>
<li>Pros & Cons of Tool Intergration</li>
</ul>
<hr>
<h3>Installing OSQuery on Web01</h3>
<table>
<tr><th>System</th><th>Command</th><th>Purpose / image</th></tr>
<tr><td>[FW01](configure)</td><td>delete firewall name DMZ-to-WAN rule 999 disable</td><td></td></tr>
<tr><td>[WEB01](cli)</td><td>yum install yum-utils</td><td></td></tr>
<tr><td>[WEB01](cli)</td><td>curl -L https://pkg.osquery.io/rpm/GPG | sudo tee /etc/pki/rpm-gpg/RPM-GPG-KEY-osquery</td><td></td></tr>
<tr><td>[WEB01](cli)</td><td>sudo yum-config-manager --add-repo https://pkg.osquery.io/rpm/osquery-s3-rpm.repo</td><td></td></tr>
<tr><td>[WEB01](cli)</td><td>sudo yum-config-manager --enable osquery-s3-rpm-repo</td><td></td></tr>
<tr><td>[WEB01](cli)</td><td>sudo yum install osquery</td><td></td></tr>
<tr><td>[FW01](configure)</td><td>set firewall name DMZ-to-WAN rule 999 disable</td><td></td></tr>
<tr><td>[WEB01](cli)</td><td>sudo cp /opt/osquery/share/osquery/osquery.example.conf /etc/osquery.conf</td><td></td></tr>
<tr><td>[WEB01](cli)</td><td>sudo systemctl start osqueryd</td><td></td></tr>
<tr><td>[WEB01](cli)</td><td>sudo systemctl status osqueryd</td><td></td></tr>
</table>
<img src="https://github.com/user-attachments/assets/da64ff63-79e5-4968-9042-96764af2dceb">
<hr>
<h3>Accessing OSQuery interface & command testing </h3>
<table>
<tr><th>System</th><th>Command</th><th>Purpose / image</th></tr>
<tr><td></td><td>osqueryi --verbose</td><td></td></tr>
<tr><td></td><td>Select Distinct</td><td>
<img src="https://github.com/user-attachments/assets/6bd89e35-6039-4702-b011-268bcce39dde" width="700px")
</td></tr>
<tr><td></td><td>Select * From Uptime</td><td>
<img src="https://github.com/user-attachments/assets/f5dd5487-53a3-4f81-b596-7af8384e77de" width="700px">
</td></tr>
<tr><td></td><td>select count(*) from users;</td><td>
<img src="https://github.com/user-attachments/assets/53defb51-09f0-4851-87e1-31735dc533ed" width="700px">
</td></tr>
<tr><td></td><td>
<ul>
<li>select p.pid,</li>
<li>p.name,</li>
<li>u.username</li>
<li>from processess p</li>
<li>from users u</li>
<li>on u.uid=p.uid</li>
<li>limit 15</li>
</ul>
</td><td>
<img src="https://github.com/user-attachments/assets/87a4c3b8-d322-429c-8f88-92eef638b364" width="700px">
</td></tr>
<tr><td></td><td>
<ul>
<li>select</li>
<li>u.username,</li>
<li>p.pid,</li>
<li>p.name,</li>
<li>pos.local_address,</li>
<li>pos.local_port,</li>
<li>pos.remote_address,</li>
<li>pos.remote_port</li>
<li>from processes p</li>
<li>join users u on u.uid=p.uid</li>
<li>join process_open_sockets pos on pos.pid=p.pid</li>
<li>where pos.remote_port !='0'</li>
<li>limit 5</li>
</ul>
</td><td>
<img src="https://github.com/user-attachments/assets/ee9b6304-7894-4811-846f-db19e95eddce" width="700px">
</td></tr>
<tr><td></td><td></td><td></td></tr>
<tr><td></td><td></td><td></td></tr>
<tr><td></td><td></td><td></td></tr>
<tr><td></td><td></td><td></td></tr>
<tr><td></td><td></td><td></td></tr>
<tr><td></td><td></td><td></td></tr>
<tr><td></td><td></td><td></td></tr>
<tr><td></td><td></td><td></td></tr>
</table>










<h3>Sources:</h3>
<ul>
<li>https://osquery.io/downloads/official/5.15.0</li>
<li>https://osquery.readthedocs.io/en/stable/installation/install-linux/</li>
</ul>






</body>