<!DOCTYPE html>
<html>
<head></head>
<body>
<h2><b><i>Definitions</i></b></h2>
<ul><li>RAID [Redundant Array of Independent Devices]:</li>
<ul><li>SLB [Server Load Balancing]:</li>
<hr>
<h2><b><i>Load-Balancing Concepts</i></b></h2>
<p>Load balancing is the distribution of workload across multiple computing resources to increase Efficiency, Performance, Availability [Redundancy], Elasticity [Growth], and Security [Zoning]. Load balancing can include network links, computer/servers, cpu's, and disk drives.</p>

<h2><b><i>Network VS Server/Service Load Balancing</i></b></h2>
<table><tr><th>Network Load Balancing</th><th>Server Load Balancing</th></tr>
<tr><td><ul>
<li>Balance Traffic across network links</li>
<li>Handled with routing and other protocols</li>
<li>provides redundancy</li>
<li>Provides link selection based on criteria (Bandwidth, Load, Cost $)</li>
</ul></td>
<td><ul>
<li>Provides a single service using multiple servers on the back end</li>
<li>Highly customizable and widely-used in modern enterprises</li>
<li>Performance, Security, Elasticity, Redundancy all popular reasons</li>
</ul></td></tr>
</table>
<hr>
<h2><b><i>Layer 3 SLB</i></b></h2>
<p>Layer 3 SLB's work with IP addresses. They only use the IP addresses of different servers</p>
<p>DNS RoundRobin is an example of Layer 3 SLB</p>
<img src="https://github.com/user-attachments/assets/853627c1-48b1-49b9-8573-b8265fa57e88">
<ul>
<li>Multiple A records for same hostname</li>
<li>Queries yield different answers so different servers are contacted</li>
<li>Do an nslookup on google.com. You should get different IP's then your neighbor.</li>
</ul>

  








</body>
</html>