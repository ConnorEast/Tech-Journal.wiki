<!DOCTYPE html><html>
<body>

![Build-a-Ne-Challenge2-BGP](https://github.com/user-attachments/assets/409e2770-1292-4439-8eaf-d5b752472490)

<h2>Challenge 1: Set up OSPF on the direct Network ~ Foster 202</h2>
<h4><b>Setting up VLANS</b></h4>
<table><tr>
<th>Router Section</th>
<th>CLI Command</th>
<th>Router Section</th>
<th>CLI Command</th>
</tr>
<tr>
<td>router(config)#</td>
<td>int vlan 5</td>
<td>router(config-if)#</td>
<td>Ip address 172.16.5.1 255.255.255.0</td></tr>
<tr>
<td>router(config)#</td>
<td>int vlan 6</td>
<td>router(config-if)#</td>
<td>Ip address 172.16.6.1 255.255.255.0</td></tr>
<tr>
<td>router(config)#</td>
<td>int vlan 10</td>
<td>router(config-if)#</td>
<td>Ip address 172.16.10.2 255.255.255.0</td></tr></table>

<h4><b>Setting up OSPF</b></h4>
<table><tr>
<th>Device</th>
<th>CLI Command</th></tr>
<tr>
<td>MultiLayer Switch</td>
<td><ul>
<li>#Router ospf 1</li>
<li>#network 172.16.10.0 255.255.255.0 area 0</li>
<li>#network 172.16.5.0 255.255.255.0 area 0</li>
<li>#network 172.16.6.0 255.255.255.0 area 0</li></ul></td></tr>
<tr><td>BTV-Router</td> <td><ul>
<li>#router ospf 1</li>
<li>#network 172.16.0.0 255.255.255.0 area 0</li>
<li>#network 172.16.10.0 255.255.255.0 area 0</li>
</ul></td></tr>
<tr><td>MTL-Router</td>
<td><ul>
<li>#router ospf 1</li>
<li>#network 172.16.20.0 255.255.255.0 area 0</li>
<li>#network 172.16.0.0 255.255.255.0 area 0</li></ul></td></tr>
</table>

<h2><b>Challenge 2: Set up BGP</b></h2>
<table><tr>
<th>Device</th>
<th>CLI Command</th></tr>
<tr><td>Customer Co</td><td><ul>
<li>Router(config-if)#ip address 192.168.5.1 255.255.255.255</li>
<li>Router(config-if)#router bgp 5132</li>
<li>Router(config-router)#bgp router-id 192.168.5.1</li>
<li>Router(config-router)#neighbor 192.168.4.1 remote-as 2054</li>
<li>Router(config-router)#network 10.200.24.0 mask 255.255.255.0</li>
<li>Router(config-router)#exit</li>
<li>Router(config)#interface Serial0/1/0</li>
<li>Router(config-if)#ip address 192.168.4.2 255.255.255.252</li>
<li>Router(config-if)#no shut</li>
<li>Router(config-if)#exit</li>
<li>Router(config)#int fa0/1</li>
<li>Router(config-if)#ip address 10.200.24.1 255.255.255.0</li>
<li>Router(config-if)#no shut</li>
<li>Router(config-if)#exit</li></ul></td></tr>
<tr><td>Partner Co</td><td><ul>
<li>Router(config-if)#ip address 10.15.5.1 255.255.255.255</li>
<li>Router(config-if)#exit</li>
<li>Router(config-if)#router bgp 34908</li>
<li>Router(config-router)#bgp router-id 10.15.5.1</li>
<li>Router(config-router)#neighbor 192.168.3.1 remote-as 2054</li>
<li>Router(config-router)#network 10.15.6.0 mask 255.255.255.0</li>
<li>Router(config-router)#exit</li>
<li>Router(config)#interface FastEthernet0/1</li>
<li>Router(config-if)#ip address 10.15.6.1 255.255.255.0</li>
<li>Router(config)#interface FastEthernet0/0</li>
<li>Router(config-if)#ip address 192.168.3.2 255.255.255.252</li>
<li></li></ul></td></tr>
<tr><td>Pacific Router</td><td><ul>
<li>Router(config-if)#ip address 192.168.16.1 255.255.255.255</li>
<li>Router(config-if)#exit</li>
<li>Router(config)#router bgp 2054</li>
<li>Router(config-router)#bgp router-id 192.168.16.1</li>
<li>Router(config-router)#neighbor 192.168.3.2 remote-as 34908</li>
<li>Router(config-router)#neighbor 192.168.4.2 remote-as 5132</li>
<li>Router(config-router)#neighbor 192.168.1.1 remote-as 1010</li>
<li>Router(config-router)#exit</li>
<li>Router(config)#interface Serial0/1/0</li>
<li>Router(config-if)#ip address 192.168.4.1 255.255.255.252</li>
<li>Router(config-if)#exit</li>
<li>Router(config)#interface FastEthernet0/1</li>
<li>Router(config-if)#ip address 192.168.3.1 255.255.255.252</li>
<li>Router(config-if)#exit</li>
<li>Router(config)#interface FastEthernet0/0</li>
<li>Router(config-if)#ip address 192.168.1.2 255.255.255.252</li></ul></td></tr>
<tr><td>Vermont ISP</td><td><ul>
<li>Router(config)# interface FastEthernet0/0</li>
<li>Router(config-if)# ip address 192.168.1.1 255.255.255.252</li>
<li>Router(config-if)# exit</li>
<li>Router(config)# interface FastEthernet0/1</li>
<li>Router(config-if)# ip address 192.168.2.1 255.255.255.252</li>
<li>Router(config-if)# exit</li>
<li>Router(config)# router bgp 1010</li>
<li>Router(config-router)# bgp router-id 192.168.200.1</li>
<li>Router(config-router)#neighbor 192.168.1.2 remote-as 2054</li>
<li>Router(config-router)#neighbor 192.168.2.2 remote-as 3033</li>
</ul></td></tr>
<tr><td>BTV Router</td><td><ul>
<li>Router(config)#int fa0/1</li>
<li>Router(config-if)#ip address 192.168.2.2 255.255.255.252</li>
<li>Router(config-if)# no shut</li>
<li>Router(config-if)# exit</li>
<li>Router(config)#ip route 0.0.0.0 0.0.0.0 192.168.2.1</li>
<li>Router(config)#exit</li>
<li>Router#write memory</li>
<li>Router(config)#router ospf 1</li>
<li>Router(config-router)#default-information originate</li>
<li>Router(config-router)#exit</li>
<li>Router(config)#router bgp 3033</li>
<li>Router(config-router)#network 172.16.0.0 mask 255.255.255.0</li>
<li>Router(config-router)#network 172.16.10.0 mask 255.255.255.0</li>
<li>Router(config-router)#network 172.16.0.0 mask 255.255.255.252</li>
<li>Router(config-router)#neighbor 192.168.2.1 remote-as 1010</li>
<li>Router(config-router)#redistribute ospf 1</li>
</ul></td></tr>






</table>

</body>
</html>