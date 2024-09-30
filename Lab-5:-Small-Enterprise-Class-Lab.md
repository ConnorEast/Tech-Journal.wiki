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