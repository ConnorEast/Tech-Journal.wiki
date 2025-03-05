<!DOCTYPE html>
<html><head></head><body>
<h3>Section 1: static route masking</h3>
<table><tr><th>Box</th><th>Command</th><th>Purpose / Image</th></tr>
<tr><td>RW01 [CLI]</td><td>ip route</td><td></td></tr>
<tr><td>RW01 [CLI]</td><td>sudo ip route del 172.16.50.0/29 via 10.0.17.132</td><td></td></tr>
<tr><td>FW01 [Conf]</td><td>set nat destination rule 30 inbound-inteface eth0</td><td></td></tr>
<tr><td>FW01 [Conf]</td><td>set nat destination rule 30 translation address 172.16.50.3</td><td></td></tr>
<tr><td>FW01 [Conf]</td><td>set nat destination rule 30 translation port 80</td><td></td></tr>
<tr><td>FW01 [Conf]</td><td>set nat destination rule 30 protocol tcp</td><td></td></tr>
<tr><td>FW01 [Conf]</td><td>set nat source rule 30 description "HTTP->web01"</td><td></td></tr>
<tr><td>FW01 [Conf]</td><td>set nat source rule 30 destination port 80</td><td>
<img src="https://github.com/user-attachments/assets/cf4c292e-028e-43f0-aff4-80a37b59b8d8">
</td></tr>
<tr><td>FW01 [Conf]</td><td></td><td></td></tr>
<tr><td>FW01 [Conf]</td><td></td><td></td></tr>
<tr><td>FW01 [Conf]</td><td></td><td></td></tr>
<tr><td>FW01 [Conf]</td><td></td><td></td></tr>
</table>

<hr>
<br>
<h3>Deliverable 1: Deleting Default Route</h3>
<img src="https://github.com/user-attachments/assets/535799ed-3e72-4258-8993-76cb2094f569">
<hr>
<h3>Deliverable 2: </h3>




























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