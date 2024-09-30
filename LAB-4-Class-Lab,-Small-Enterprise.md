
<html>
<body>
<p><b>Equipment used</b><p>
<table>
<tr><th><ul>
<li>1 Cisco CORE Switch </li>
<li>2 Cisco Access Switches (3750s)</li>
<li>1 Windows Desktop</li>
<li>2 Kali VMs</li>
<li>One Console Cable</li>
<li>4 Ethernet Cables</li>
<li>1 Power Strip</li> </ul> </th></tr>
</table>
<br>
<p><b>Network Table used</b></p>
<table>
  <tr>
    <th>Vlan Name</th>
    <th>Vlan #</th>
    <th>Net Mask</th>
    <th>Default Gatewat</th>
  </tr>
  <tr>
    <td>West Clinic</td>
    <td>100</td>
    <td>192.168.10.0/24</td>
    <td>192.168.10.1</td>
  </tr>
<tr>
    <td>West Admin</td>
    <td>110</td>
    <td>192.168.11.0/24</td>
    <td>192.168.11.1</td>
  </tr>
<tr>
    <td>Central Clinic</td>
    <td>200</td>
    <td>192.168.20.0/24</td>
    <td>192.168.20.1</td>
  </tr>
<tr>
    <td>Central Admin</td>
    <td>210</td>
    <td>192.168.21.0/24</td>
    <td>192.168.21.1</td>
  </tr>
<tr>
    <td>East Clinic</td>
    <td>300</td>
    <td>192.168.30.0/24</td>
    <td>192.168.30.1</td>
  </tr>
<tr>
    <td>East Admin</td>
    <td>310</td>
    <td>192.168.31.0/24</td>
    <td>192.168.31.1</td>
  </tr>
<tr>
    <td>Yonder Clinic</td>
    <td>400</td>
    <td>192.168.40.0/24</td>
    <td>192.168.40.1</td>
  </tr>
<tr>
    <td>Yonder Admin</td>
    <td>410</td>
    <td>192.168.41.0/24</td>
    <td>192.168.41.1</td>
  </tr>
<tr>
    <td>Backbone</td>
    <td>50</td>
    <td>192.168.50.0/24</td>
  </tr>
</table>
<br>
<p><b>Cisco Core Switch commands</b></p>
<table>
<tr><td>
<p>General Notes: Do not go into startup wizard -- If there is already data on the switch, run the command ‘write erase’ then ‘reload’</p>
<p> >Switch[config]# hostname East-MLS</p>
<p> > East-MLS(config)#ip routing</p>
<p> >int vlan300 </p>
<p> >ip address 192.168.30.1 255.255.255.0</p>
<p> >no shut</p>
<p> >int vlan310</p>
<p> >ip address 192.168.31.1 255.255.255.0</p>
<p> >no shut</p>
<p> >East-MLS(config)# vlan 300</p>
<p> >East-MLS(config-vlan)# name EastClinic</p>
<p> >East-MLS(config)# vlan 310</p>
<p> >East-MLS(config-vlan)# name EastAdmin</p>
<p> >East-MLS(config)#interface <interface name></p>
<p> >East-MLS(config-if)#switchport access vlan 310</p>
<p> >East-MLS(config-if)#switchport mode access</p>
<p> >East-MLS(config-if)#switchport mode encapsulation dot1q</p>
<p> >East-MLS(config-if)#switchport mode trunk</p>
</tr></td>
</table>
<br>
<p><b>Cisco Access Switch 1 commands</b></p>
<table>
<tr><td>
<p> >Router: Enable</p>
<p> >Switch[config]# hostname East-Clinic</p>
<p> >eastClinic>enable</p>
<p> >eastClinic#show run</p>
<p> >eastClinic(config)#interface GigabitEthernet1/0/1</p>
<p> >eastClinic(config-if)#no switchport access vlan 300</p>
<p> >eastClinic(config-if)#switchport trunk encapsulation dot1q</p>
<p> >eastClinic(config-if)#switchport mode trunk</p>
<p> >eastClinic(config-if)#no shut</p>
<p> >eastClinic(config-if)#exit</p>
<p> >eastClinic(config)#interface GigabitEthernet1/0/2</p>
<p> >eastClinic(config-if)#switchport mode access</p>
<p> >eastClinic(config-if)#switchport access vlan 300</p>
<p> >eastClinic(config-if)#no shut</p>
<p> >eastClinic(config-if)#exit</p>
<p> >eastClinic(config)#exit</p>
<p> >eastClinic#copy run</p>

</tr></td>
</table>

<br>
<p><b>Cisco Access Switch 1 commands</b></p>
<table>
<tr><td>
<p> >East-Admin>enable</p>
<p> >East-Admin#show run</p>
<p> >East-Admin#conf t</p>
<p> >East-Admin(config)#interface GigabitEthernet1/0/1</p>
<p> >East-Admin(config-if)#no switchport access vlan 310</p>
<p> >East-Admin(config-if)#no switchport trunk allowed vlan 1</p>
<p> >East-Admin(config-if)#$llowed vlan 1,100,110,200,210,300,310,400,410</p>
<p> >East-Admin(config-if)#exit</p>
<p> >East-Admin(config)#interface GigabitEthernet1/0/2</p>
<p> >East-Admin(config-if)#$rt trunk allowed vlan 100,110,200,210,300,310,400,410</p>
<p> >East-Admin(config-if)#exit</p>
<p> >East-Admin(config)#interface GigabitEthernet1/0/1</p>
<p> >East-Admin(config-if)#exit</p>
<p> >East-Admin(config)#interface GigabitEthernet1/0/2</p>
<p> >East-Admin(config-if)#switchport access vlan 310</p>
<p> >East-Admin(config-if)#no shut</p>
<p> >East-Admin(config-if)#exit</p>
<p> >East-Admin(config)#exit</p>
<p> >East-Admin#show run</p>
</tr></td>
</table>



























</div><br /><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;"><span style="border:none;display:inline-block;overflow:hidden;width:393px;height:525px;"><img src="https://lh7-rt.googleusercontent.com/docsz/AD_4nXe5oj21VvMfMub3DCDHO8U6jVgMVIqj6O08AhC7bhDrMSz7aZu0WCpahKf3iKdopL4hqgLXio2sF3NF-3U5T2KRY4Z_81fXL4BuXi2L1fOyqX-i07BwB-tjMrNeSkszzT0-HcUuqOMGN-jhKTJWoi_vGeY?key=OzaDbq3htd7qze28OkHZKw" width="393" height="525" style="margin-left:0px;margin-top:0px;" /></span></span></p><br /><br /><br /><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;"><span style="border:none;display:inline-block;overflow:hidden;width:624px;height:832px;"><img src="https://lh7-rt.googleusercontent.com/docsz/AD_4nXeO0IIBaX8C4seEiZIBL-vIzijsXmTAMgLfmyFtz2TsUKJzh1HXM1S-xY8N_hhJFt4qrQtXgL5q0AGQaOg8V6lhd3Qh5WxHdPkE7cbIkDd1ZG--6nxvjWevjOpFPIYIclTe96j_Z72ocBYHaNtsRSA1x1U?key=OzaDbq3htd7qze28OkHZKw" width="624" height="832" style="margin-left:0px;margin-top:0px;" /></span></span></p><br /><br /><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;"><span style="border:none;display:inline-block;overflow:hidden;width:624px;height:832px;"><img src="https://lh7-rt.googleusercontent.com/docsz/AD_4nXfhfRTGIvU-butkegnTQBah8c85umjdBtt6TXgjLii79_ew0KYb6AZE9CaI4KvHwrpUvEAk_rD5Z-D4PCrvqQM3V74NjaCz9siWDra1Rcstysvq_ypsjyuoNj31aSRXeSoKk6RJ71IbxGFczpX6JJU7Vao?key=OzaDbq3htd7qze28OkHZKw" width="624" height="832" style="margin-left:0px;margin-top:0px;" /></span></span></p><br /><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;"><span style="border:none;display:inline-block;overflow:hidden;width:624px;height:832px;"><img src="https://lh7-rt.googleusercontent.com/docsz/AD_4nXfl3j3bP6aKk5QIiBdJiEIL1iigL7JYsD19IpcMhI1bsSOCi50QTPT8EascL9_ke67L8g4Ep4nUXg-IWHt6vJj43J83vI6GLsd60I0kkouFStS9kwlszhtaHJE3DBI6T9GIKXy0ROuc2jrZbjyWdaznn0E?key=OzaDbq3htd7qze28OkHZKw" width="624" height="832" style="margin-left:0px;margin-top:0px;" /></span></span></p></b><br class="Apple-interchange-newline"><!--EndFragment-->
</body>
</html>