DHCP Server in PT   
* Attach your DHCP server to a router. Select an IP for said server. Set up ip helper-address on all routers pointing to the DHCP servers ip address.  
* 
Lab 4.1  
* 
Network in PT  
* Major Notes:
> Packet tracer can take a while to work, just because it isn't working now doesn't mean it wont work later.  
> Command: "erase startup-config" sets the switch to default.   
>
>
>
>
> 
  
  

<table>
<tr> <th> CLI commands </th> </tr>
<tr><td> > Switch# Conf t </td></tr>   
<tr><td> > switch (config)# ip routing </td></tr>   
<tr><td> > switch(config)# router rip </td></tr>   
<tr><td> > switch(config-router)# version 2 </td></tr>   
<tr><td> > switch (config)# int vlan 100 </td></tr>   
<tr><td> > switch (config-if)# ip address 10.10.0.1 255.255.254.0 </td></tr>   
<tr><td> > switch (config-if)# ip helper-address 10.10.6.2 </td></tr>   
<tr><td> > switch (config-if)# no shut </td></tr>   
<tr><td> > switch (config-if)#exit </td></tr>   
</table>

