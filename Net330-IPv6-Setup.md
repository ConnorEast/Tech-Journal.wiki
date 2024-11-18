![PT-Start-Image](https://github.com/user-attachments/assets/17a19ae9-4e80-450f-8937-48021075cc0c)
<!DOCTYPE HTML>
<html><head></head><body>
<h1><b>Lab 12-1 IPv6 PT Lab</b></h1>
<h2><b>Guidelines:</b></h2>
<div>
<p><i>2620:E4:C000::/64 assigned prefix to Champlain College</i></p>
<p><i>2001:1890:139D::/64 assigned prefix to Middlebury College</i></p>
<p><i>1800:2200:185::/64 is the network used by the ISP, VTEL</i></p>
</div>
<hr>
<h2>Champlain Router</h2>
<table><tr>
<th>CLI section</th>
<th>Command Used</th>
<th>Reason</th></tr>
<tr><td>(config)#</td>
<td>ipv6 general-prefix [Insert-Prefix-Name] 2620:E4:C000::/64</td>
<td>This sets an internal ip space on the router "2620:E4:C000::/64"and allows for further IPv6 functionality.</td></tr>
<tr><td>(config)#</td>
<td>int fa0/0</td>
<td>Goes to the fa0/0 port for configuration</td></tr>
<tr><td>(config-if)#</td>
<td>ipv6 address 2620:E4:C000::1/64</td>
<td>Sets the ports IPv6 address to that of the champlains assigned prefix with a one at the end.</td></tr>
<tr><td>(config)</td>
<td>ipv6 unicast-routing</td>
<td>This allows for the device to begin creating an IPv6 table for forwarding</td></tr>
<tr><td>(config)#</td>
<td>int fa0/0</td>
<td>go to the fa0/0 port</td></tr>
<tr><td>(config-if)#</td>
<td>ipv6 rip process1 enable</td>
<td>enables ipv6 routing through the port interfaces IE: fa0/0-0/1</td></tr>
</table>
<hr>
<h2>Middlebury Router</h2>
<table><tr>
<th>CLI section</th>
<th>Command Used</th>
<th>Reason</th></tr>
<tr><td>(config)#</td>
<td>ipv6 general-prefix [Insert-Prefix-Name] 2001:1890:139D::/64</td>
<td>This sets an internal ip space on the router "2001:1890:139D::/64" and allows for further IPv6 functionality.</td></tr>
<tr><td>(config)#</td>
<td>int fa0/0</td>
<td>Goes to the fa0/0 port for configuration</td></tr>
<tr><td>(config-if)#</td>
<td>ipv6 address 2001:1890:139D::1/64</td>
<td>Sets the ports IPv6 address to that of the Middlebury colleges assigned prefix with a one at the end.</td></tr>
<tr><td>(config)</td>
<td>ipv6 unicast-routing</td>
<td>This allows for the device to begin creating an IPv6 table for forwarding</td></tr>
<tr><td>(config)#</td>
<td>int fa0/0</td>
<td>go to the fa0/0 port</td></tr>
<tr><td>(config-if)#</td>
<td>ipv6 rip process1 enable</td>
<td>enables ipv6 routing through the port interfaces IE: fa0/0-0/1</td></tr>
</table>
<hr>
<h2>VTEL Router</h2>
<table><tr>
<th>CLI section</th>
<th>Command Used</th>
<th>Reason</th></tr>
<tr><td>(config)#</td>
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
<hr>
</body></html>