DHCP Server in PT   
* Attach your DHCP server to a router. Select an IP for said server. Set up ip helper-address on all routers pointing to the DHCP servers ip address.  
* 
Lab 4.1  
* 
Network in PT  
*   
  
  
  

<table>
<tr> <th> CLI commands </th> </tr>
<tr>
<td> > Switch# Conf t </td>   
<td> > switch (config)# ip routing </td>   
<td> > switch(config)# router rip </td>   
<td> > switch(config-router)# version 2 </td>   
<td> > switch (config)# int vlan 100 </td>   
<td> > switch (config-if)# ip address 10.10.0.1 255.255.254.0 </td>   
<td> > switch (config-if)# ip helper-address 10.10.6.2 </td>   
<td> > switch (config-if)# no shut </td>   
<td> > switch (config-if)#exit </td>   
</tr>
