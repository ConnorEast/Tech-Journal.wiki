<!DOCTYPE html>
<html><head></head><body>
<h2><b>Set up STND-1 Access List</b></h2>
<h5>The following sets up an access list which is used to block 192.168.11.x addresses from accessing 192.168.30.10</h5>
<table><tr>
<th>CLI Section</th>
<th>CLI Command</th>
<th>Command Explanation</th></tr>
<tr><td>R3(config)</td>
<td>ip access-list standard STND-1</td>
<td>Create a standard access list labeled "STND-1"</td></tr>
<tr><td>R3(config-std-nacl)</td>
<td>deny 192.168.11.0 0.0.0.255</td>
<td>When in the STND-1 Config, this command blocks incoming traffic from 192.168.11.0 through all 255 hosts.</td></tr>
<tr><td>R3(config-std-nacl)</td>
<td>permit any</td>
<td>Allows for any non-configured traffic to go through the choke point</td></tr>
<tr><td>R3(config)</td>
<td>interface se0/0/0</td>
<td>Go to the serial cable interface</td></tr>
<tr><td>(config-if)</td>
<td>ip access-group 100 in</td>
<td>Sets the access-group equal to the identifier of 100 for all incoming traffic.</td></tr>
<tr><td>R3#</td>
<td>Copy Run Start</td>
<td>Saves any and all changes on routers</td></tr>
</table>
<h2><b>Set up Extend-1 Access List</b></h2>
<h5>The following sets up Extended access list which denies IPs access from specific hosts.</h5>
<table><tr>
<th>CLI Section</th>
<th>CLI Command</th>
<th>Explanation</th></tr>
<tr><td>R1(config)</td>
<td>ip access-list extended EXTEND-1</td>
<td>Creates an Extended access-list allowing for more consistent denial information. The tables name is EXTEND-1</td></tr>
<tr><td>R1(config-std-nacl)</td>
<td>deny ip 192.168.10.0 0.0.0.255 host 200.200.200.1</td>
<td>Any and all traffic from any 192.168.10.X address should not be able to access host 200.200.200.1</td></tr>
<tr><td>R1(config-std-nacl)</td>
<td>deny ip 192.168.10.0 0.0.0.255 host 200.200.200.2</td>
<td>Any and all traffic from any 192.168.10.X address should not be able to access host 200.200.200.2</td></tr>
<tr><td>R1(config-std-nacl)</td>
<td>#permit ip any any</td>
<td>Allows for any IP that isn't specified to transfer data to the 200.200.200.1/2 network devices.</td></tr>
<tr><td>R1(config)</td>
<td>interface se0/0/0</td>
<td>Connects to the Serial interface.</td></tr>
<tr><td>(config-if)</td>
<td>ip access-group EXTEND-1 out</td>
<td>This sets the port to not allow for outgoing traffic relating to the EXTEND-1 rule set.</td></tr>
</table>
<h2><b>Disabling ISP to Server</b></h2>
<h5>The following Sets up a blockade so external traffic being routed through the ISP can not access specific internal servers.</h5>
<table><tr>
<th>CLI Section</th>
<th>CLI Command</th>
<th>Explanation</th></tr>
<tr><td>R1(config)</td>
<td>ip access-list extended EXTEND-2</td>
<td></td></tr>
<tr><td>R1(config-std-nacl)</td>
<td>deny ip 200.200.200.0 0.0.0.255 host 192.168.20.210</td>
<td></td></tr>
<tr><td>R1(config-std-nacl)</td>
<td>permit ip any any</td>
<td></td></tr>
<tr><td>R1(config-std-nacl)</td>
<td>exit</td>
<td></td></tr>
<tr><td>R1(config)</td>
<td>interface se0/2/0</td>
<td></td></tr>
<tr><td>(config-if)</td>
<td>ip access-group EXTEND-2 in</td>
<td></td></tr>
</table>
<h2><b>Disabling Non-HTTP traffic</b></h2>
<h5>The following only allows for http traffic to an internal web server.</h5>
<table><tr>
<th>CLI Section</th>
<th>CLI Command</th>
<th>Explanation</th></tr>
<tr><td>R1(config)</td>
<td>ip access-list extended ALLOW-HTTP</td>
<td></td></tr>
<tr><td>R1(config-std-nacl)</td>
<td>permit tcp any host 192.168.20.201 eq 80</td>
<td></td></tr>
<tr><td>R1(config-std-nacl)</td>
<td>deny ip any any</td>
<td></td></tr>
<tr><td>R1(config-std-nacl)</td>
<td>exit</td>
<td></td></tr>
<tr><td>R1(config)</td>
<td>int fa0/0</td>
<td></td></tr>
<tr><td>(config-if)</td>
<td>ip access-group ALLOW-HTTP out</td>
<td></td></tr>
</tr></table>





</body></html>