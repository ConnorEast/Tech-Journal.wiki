

## Command Table:
<table>
  <tr>
    <th><b>#</b></th>
    <th><b> Section: </b></th>
    <th><b> Command: </b></th>
    <th><b> Logic: </b></th>
  </tr>
  <tr>
    <td><b>1.</b></td>
    <td>Router#</td>
    <td>enable</td>
    <td>This command Enables the Router</td>
  </tr>
  <tr>
    <td><b>2.</b></td>
    <td>Router#</td>
    <td>Conf t</td>
    <td>This command enters the config menu</td>
  </tr>
  <tr>
    <td><b>3.</b></td>
    <td>Router(config)#</td>
    <td>interface fastethernet0/0</td>
    <td>Go to the fastethernet0/0 port config menu</td>
  </tr>
  <tr>
    <td><b>4.</b></td>
    <td>Router(config)#</td>
    <td>interface range fastethernet0/0-4</td>
    <td>Allows you to edit ports 0-4 at the same time</td>
  </tr>
 <tr>
    <td><b>5.</b></td>
    <td>Router(config-if)#</td>
    <td>Ip address 192.168.3.1 255.255.255.0</td>
    <td>Set the fastethernet ip to 192.168.3.1/24</td>
  </tr>
  <tr>
    <td><b>6.</b></td>
    <td>Router(config-if)#</td>
    <td>no shutdown</td>
    <td>Keep fastethernet 0/0 up no matter what</td>
  </tr>
  <tr>
    <td><b>7.</b></td>
    <td>Router(config-if)#</td>
    <td>exit</td>
    <td>exits the current editing menu</td>
  </tr>
 <tr>
    <td><b>8.</b></td>
    <td>Router#</td>
    <td>show ip int</td>
    <td>This shows the interface including the IP address spaces leased</td>
  </tr>
  <tr>
    <td><b>9.</b></td>
    <td>Router #</td>
    <td>copy run start</td>
    <td>This saves the status of the router</td>
  </tr>
  <tr>
    <td><b>10.</b></td>
    <td>Router #</td>
    <td>show vlan</td>
    <td>shows the assigned vlan ports</td>
  </tr>
 <tr>
    <td><b>11.</b></td>
    <td>Router(config)#</td>
    <td>int vlan [insert vlan #]</td>
    <td>go to the editing menu for the vlan of the specified number</td>
  </tr>
  <tr>
    <td><b>12.</b></td>
    <td>Router(config-if) #</td>
    <td>Ip address 179.68.X.X 255.255.X.X</td>
    <td>Set the IP of the VLAN equal to the first IP address with hosts equal to the subnetmask</td>
  </tr>
  <tr>
    <td><b>13.</b></td>
    <td>Router #</td>
    <td>show ip int br | inc Vlan</td>
    <td>Shows the IP addressess assigned to the Vlans for comformation</td>
  </tr>
</table>

</body>
</html>