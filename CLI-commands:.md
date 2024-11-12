<html>
<body>

<h2>General CLI commands</h2>

<table>
  <tr>
    <th>CLI Section</th>
    <th>CLI command</th>
    <th>Purpose</th>
  </tr>
  <tr>
    <td>Router #</td>
    <td>enable</td>
    <td>When the router is not set to enabled, configurations will not take effect and it will be unable to link anything.</td>
  </tr>
  <tr>
    <td>Router #</td>
    <td>"Conf T" &OR "Configure Terminal"</td>
    <td>This will pull up the terminal section which will allow you to modify ports & interfaces</td>
  </tr>
  <tr>
    <td>Router(config) #</td>
    <td>"interface fa0/0"</td>
    <td>Accesses the interface of fastethernet 0/0. This by proxy allows for the implementation of IP space.</td>
  </tr>
  <tr>
    <td>Router(config) #</td>
    <td>interface range fa0/0-6</td>
    <td>Access the first 6 FA ports for further configuration</td>
  </tr>
  <tr>
    <td>Router(config) #</td>
    <td>int vlan [vlan #]</td>
    <td>Goes to the setup interface of the Vlan allowing for further modifications.</td>
  </tr>
  <tr>
    <td>Router(config) #</td>
    <td>router rip</td>
    <td>transfers you to the routing section</td>
  </tr>
  <tr>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>Any</td>
    <td>exit</td>
    <td>Brings you to the previous menu.</td>
  </tr>
</table>

<h2>Higher Level Setup / assignment CLI commands</h2>
<table>
<tr>
    <th>CLI Section</th>
    <th>CLI command</th>
    <th>Purpose</th>
</tr>
  <tr>
    <td>Router(config-if) #</td>
    <td>ip address [network ID] [netMask]</td>
    <td>Sets the ip of a specified port / vlan to a specified network ID.</td>
  </tr>
  <tr>
<td>switch(config-router)# </td>
<td>version 2</td>
<td>This sets RIP to Version 2 which may fix potential issues.</td>
  </tr>
  <tr>
    <td></td>
    <td>switchport access vlan 100</td>
    <td>Sets a specified port / port range to be subject to rules relating to vlan 100. This includes ip specifications and is used for DHCP allocation.</td>
  </tr>
  <tr>
    <td>Router#</td>
    <td>"show ip int" &OR "show ip interface"</td>
    <td>this shows all configured interfaces and their leased IP address space.</td>
  </tr>
<tr>
<td> Router# </td>
<td> show ip int br | inc Vlan </td>
<td> This command shows all current VLAN configurations relating to the interfaces present on the router.</td>
</tr>
  <tr>
    <td>Router#</td>
    <td>copy run start</td>
    <td>This saves a copy of the current status of the router.</td>
</table>
<h2> DHCP/DNS commands
<table>
<tr>
    <th>CLI Section</th>
    <th>CLI command</th>
    <th>Purpose</th>
</tr>
<tr>
<td> Router(config-if)  </td>
<td>ip helper-address 10.10.6.2 </td>
<td>When set on Vlans, it helps identify a singular ip space all devices should communicate with for IP allocation regardless of network.</td>
</tr>

</table>

<h2>Configuring NAT [Network Address Translation]</h2>
<table>
  <tr>
    <th>CLI Section</th>
    <th>CLI command</th>
    <th>Purpose</th>
  </tr><tr>
<td>(config)#</td>
<td>interface serial 0/0/0</td>
<td>After setting interfaces, you must confirm the serial ports have addresses leased. The command used to access the interface is as such</td>
</tr><tr>
<td>(config-if)#</td>
<td>clock rate 64000</td>
<td>This sets the data transfer rate for the serial cabling to 64000</td>
</tr><tr>
<td>(config-if)#</td>
<td>bandwidth 64</td>
<td>This command sets the bandwidth of the serial cable to 64.</td>
</tr><tr>
<td>(config)#</td>
<td>ip nat pool [insert-pool-name] [Public-facing-IP] [Public-facing-IP] 255.0.0.0</td>
<td>sets the ip face for the outfacing web connection</td>
</tr><tr>
<td>(config)#</td>
<td>ip route [Destination-Address] [Subnet-Mask] [Next-Hop]</td>
<td>This command manually configures and edits a specified routing table in order to tell it to send traffic meant for the destination address to a specified hop location (in this case a serial connector)</td>
</tr><tr>
<td>(Config-if)#</td>
<td>ip nat inside</td>
<td>This command translates IP's from public to private so external devices can communicate with internal devices</td>
</tr><tr>
<td>(Config-if)#</td>
<td>ip nat outside</td>
<td>This command translates IP's from private to public so internal devices can contact external devices.</td>
</tr><tr>
<td>(config)#</td>
<td>ip nat inside source static [Private-IP] [Public-IP]</td>
<td>this command forces nat to use the static public-IP of X when the private IP wishes to communicate with a device on another network.</td>
</tr>
</table>
<h2>Configuring PAT [Port Address Translation]</h2>
<table>
  <tr>
    <th>CLI Section</th>
    <th>CLI command</th>
    <th>Purpose</th>
  </tr><tr>
<td>(config)#</td>
<td>ip route 0.0.0.0 0.0.0.0 [Gateway-IP]</td>
<td>This sets all traffic as being able to access the default route/Gateway</td>
</tr><tr>
<td>(config)#</td>
<td>ip nat pool test 30.0.0.120 30.0.0.120 netmask 255.0.0.0</td>
<td> This creates an IP pool of a singular IP for devices to be able to pool from. </td>
</tr><tr>
<td>(config)#</td>
<td>access-list 1 permit [Private-IP] [Reflected-SubMask]</td>
<td>This command states that the Private-IP space should be added to a list of IP's.</td>
</tr><tr>
<td>(config)#</td>
<td>ip nat inside source list 1 pool test overload</td>
<td>This command takes the contents of your "access-list" [the private IP space] and sets it to use the pool created for its outgoing network.</td>
</tr><tr>
<td>#</td>
<td>Show ip nat translations</td>
<td>This command shows all of the IPs that have communicated with outgoing networks and on what port they have communicated from</td>
</tr>
</table>
<hr>
<h2>Configuring OSPF</h2>

<table>
  <tr>
    <th>CLI Section</th>
    <th>CLI command</th>
    <th>Purpose</th>
  </tr>
  <tr>
    <td>#(config)</td>
    <td>router ospf [Insert-Instance]</td>
    <td>This command enables OSPF on a router. Where it states [Insert-Instance] replace that with a number such as 1</td>
  </tr>
  <tr>
    <td>#(config-router)</td>
    <td>network [destination-network] [inverted-CIDR] area 0</td>
    <td>This command enables the destination address to be routed to as it is a member of area 0. area is simply a location to state where devices can listen and talk to each other</td>
  </tr>
</table>

<h2></h2>

<table>
<tr> 
    <th>CLI Section</th>
    <th>CLI command</th>
    <th>Purpose</th>
</tr><tr>
<td>#(config)</td>
<td>ipv6 general-prefix [Prefix-Name] [IPV6-Network-Adress::64]</td>
<td>Sets the general IPv6 network for a specific router. Must be done in CLI</td>
</tr>
<tr>
<td>#(config)#</td>
<td>ipv6 unicast-routing</td>
<td>Enables IPv6 Routing on the network router.</td>
</tr><tr>
<td>(config-if)#</td>
<td>ipv6 address [IPV6-Network-Address::64]</td>
<td>When done on a FA/GE port, it sets the IP of the connection to a IPv6 network address.</td>
</tr><tr>
<td>(config-if)#</td>
<td>ipv6 address autoconfig</td>
<td>When done on a FA/GE that has had the general-prefix set; the IPv6 address will be automatically configured</td>
</tr><tr>
<td>(config-if)#</td>
<td>ipv6 rip process[insert#] enable</td>
<td>Used to enable RIP routing with ipv6. This will allow for the creation of an ipv6 routing table</td>
</tr>

</table>
</body>
</html>
