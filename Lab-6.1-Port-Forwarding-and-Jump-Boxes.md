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