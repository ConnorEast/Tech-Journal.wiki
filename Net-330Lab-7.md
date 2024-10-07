<!DOCTYPE html>
<body>
<h2>Network Diagram:</h2>
<img width="433" styles="margin:0 auto;" alt="image" src="https://github.com/user-attachments/assets/bd801ea9-8341-4992-8761-209fa3048eb5">
<h2>Class Hardware Lab Goal:</h2>
<table><tr>
<td>Configure VLAN capabilities on the distribution switch so that the booted kali Linux devices, in different IP spaces, can ping one another. Then connect it to an external Ethernet port to gain access to an external IP's web page.</td>
</tr></table>
<h3>Equipment Used in Class Lab:</h3>
<table><tr>
<td>1. Multi-Layer Switch; 1.Switch; 5 Ethernet Cables; 2 Kali Linux devices; Web Server</td>
</tr></table>
<br>
<h3>Commands used on Distribution Switch</h3>
<table><tr>
<th>Router Section:</th>
<th>Command:</th>
</tr><tr>
<td>(config)#</td>
<td>int vlan 1</td>
</tr><tr>
<td>(config-if)#</td>
<td>no shut</td>
</tr><tr>
<td>(config-if)#</td>
<td>exit</td>
</tr><tr>
<td>(config-if)#</td>
<td>exit</td>
</tr><tr>
<td>(config)#</td>
<td>int vlan 100</td>
</tr><tr>
<td>(config-if)#</td>
<td>ip address 172.16.10.1 255.255.255.0</td>
</tr><tr>
<td>(config-if)#</td>
<td>no shut</td>
</tr><tr>
<td>(config-if)#</td>
<td>exit</td>
</tr><tr>
<td>(config)#</td>
<td>int vlan 110</td>
</tr><tr>
<td>(config-if)#</td>
<td>ip address 172.16.11.0 255.255.255.0</td>
</tr><tr>
<td>(config-if)#</td>
<td>no shut</td>
</tr><tr>
<td>(config-if)#</td>
<td>exit</td>
</tr><tr>
<td>(config)#</td>
<td>interface gigabitethernet 2/0/1</td>
</tr><tr>
<td>(config-if)#</td>
<td>switchport mode trunk</td>
</tr><tr>
<td>(config-if)#</td>
<td>switchport mode encapsulation dot1q</td>
</tr><tr>
<td>(config-if)#</td>
<td>no shut</td>
</tr><tr>
<td>(config-if)#</td>
<td>exit</td>
</tr><tr>
<td>(config)#</td>
<td>ip route 0.0.0.0 0.0.0.0 153.104.1.1</td>
</tr></table>

<h3>Switch 2, edge switch, commands</h3>
<table>
<tr>
<th>Router Section:</th>
<th>Command:</th>
</tr><tr>
<td>(config)#</td>
<td>int vlan 100</td>
</tr><tr>
<td>(config)#</td>
<td>int vlan 110</td>
</tr><tr>
<td>(config)#</td>
<td>interface gigabitethernet 4/0/1</td>
</tr><tr>
<td>(config-if)#</td>
<td>switchport mode trunk</td>
</tr><tr>
<td>(config-if)#</td>
<td>switchport mode encapsulation dot1q</td>
</tr><tr>
<td>(config-if)#</td>
<td>no shut</td>
</tr>

</table>


</body>
