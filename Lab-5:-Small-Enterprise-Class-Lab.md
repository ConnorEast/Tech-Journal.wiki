<p><b>Network Table used</b></p>
<table>
  <tr>
    <th>Vlan Name</th>
    <th>Vlan #</th>
    <th>Network</th>
    <th>Net Mask</th>
    <th>Needed Hosts </th>
    <th>Hosts</th>
    <th>Default Gatewate</th>
  </tr>
  <tr>
    <td>Default</td>
    <td>1</td>
    <td>10.10.6.0</td>
    <td>/24</td>
    <td>150</td>
    <td>256</td>
    <td>10.10.6.0</td>
  </tr>
  <tr>
    <td>Clinic</td>
    <td>100</td>
    <td>10.10.0.0</td>
    <td>/23</td>
    <td>300</td>
    <td>512</td>
    <td>10.10.0.1</td>
  </tr>
<tr>
      <td>Visitor</td>
    <td>110</td>
    <td>10.10.2.0</td>
    <td>/23</td>
    <td>300</td>
    <td>512</td>
    <td>10.10.2.1</td>
</tr>
<tr>
    <td>Office</td>
    <td>120</td>
    <td>10.10.4.0</td>
    <td>/23</td>
    <td>300</td>
    <td>512</td>
    <td>10.10.4.1</td>
  </tr>
<tr>
    <td>Counseling</td>
    <td>130</td>
    <td>10.10.7.0</td>
    <td>/24</td>
    <td>150</td>
    <td>256</td>
    <td>10.10.7.1</td>
  </tr>
</table>
<br>
<p> The IP ranges available for each section are as follows </p>
<ul>
<li>Clinic Range: 10.10.0.1 - 10.10.1.254</li>
<li>Visitor: 10.10.2.1 - 10.10.3.254</li>
<li>Office: 10.10.4.1 - 10.10.5.254</li>
<li>Counseling: 10.10.7.1 - 10.10.7.254</li>
<li>Default: 10.10.6.0 - 10.10.6.254</li>
</ul>
![image](https://github.com/user-attachments/assets/406296bf-f267-4c2c-a612-726c9ec238bd)
</br>
<h3><b>CLI Commands</b></h3>
<h4><b>Vlan IP Assignments</b></h4>
<table>
<tr><td>
<p>> Switch#Conf t</p>
<p>> switch (config)# int vlan 1</p>
<p>> switch (config-if)# ip address 10.10.6.1 255.255.255.0</p>
<p>> switch (config-if)# no shut</p>
<p>> switch (config-if)#exit</p>
</tr></td><tr><td>
<p>> switch (config)# int vlan 100</p>
<p>> switch (config-if)# ip address 10.10.0.1 255.255.254.0</p>
<p>> switch (config-if)# ip helper-address 10.10.6.2</p>
<p>> switch (config-if)# no shut</p>
<p>> switch (config-if)#exit</p>
</tr></td><tr><td>
<p>> switch (config)# int vlan 110</p>
<p>> switch (config-if)# ip address 10.10.2.1 255.255.254.0</p>
<p>> switch (config-if)# ip helper-address 10.10.6.2</p>
<p>> switch (config-if)# no shut</p>
<p>> switch (config-if)#exit</p>
</tr></td><tr><td>
<p>> switch (config)# int vlan 120</p>
<p>> switch (config-if)# ip address 10.10.4.1 255.255.254.0</p>
<p>> switch (config-if)# ip helper-address 10.10.6.2</p>
<p>> switch (config-if)# no shut</p>
<p>> switch (config-if)#exit</p>
</tr></td><tr><td>
<p>> switch (config)# int vlan 130</p>
<p>> switch (config-if)# ip address 10.10.7.1 255.255.255.0</p>
<p>> switch (config-if)# ip helper-address 10.10.6.2</p>
<p>> switch (config-if)# no shut</p>
<p>> switch (config-if)#exit</p>
</td></tr>
</table>

<h4><b>Enabling Routing</b></h4>
<table>
<tr><td>
<p>> Switch# Conf t </p>
<p>> switch (config)# ip routing </p>
<p>> switch(config)# router rip </p>
<p>> switch(config-router)# version 2 </p>
</tr></td>
</table>

<h4><b>Config North Switch</b></h4>
<table>
<tr><td>
<p>> Switch# Conf t </p>
<p>> switch (config)# ip routing </p>
<p>> switch(config)# router rip </p>
<p>> switch(config-router)# version 2 </p>
</tr></td>
</table>

<h3>Deliverables</h3>
<h4>A1: Proper Leasing: </h4>
![image](https://github.com/user-attachments/assets/9c7fe355-c0c1-403e-a112-7eb64a65157a)
<h4>A2: ICMP ping subnet: </h4>
![image](https://github.com/user-attachments/assets/6189cc51-25bc-42f7-9966-602b221e554d)
