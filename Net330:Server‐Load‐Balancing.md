<!DOCTYPE html>
<html>
<head></head>
<body>
<h2><b><i>Definitions</i></b></h2>
<ul><li>RAID [Redundant Array of Independent Devices]:</li>
<li>SLB [Server Load Balancing]:</li>
<li>VIP [Virtual Server / Front End]: A term created to specify a website</li>
<li>Zoning: Network segmentation to reduce backend exposed attack surfaces</li>
<li>F5/NetScaler: The two most popular vendors for SLB Software and Devices.</li>
<li>NGINX/HAProxy: Open-source software based Load Balancer's</li>
</ul>
<hr>
<h2><b><i>Load-Balancing Concepts</i></b></h2>
<p>Load balancing is the distribution of workload across multiple computing resources to increase Efficiency, Performance, Availability [Redundancy], Elasticity [Growth], and Security [Zoning]. Load balancing can include network links, computer/servers, cpu's, and disk drives.</p>

<h2><b><i>Network VS Server/Service Load Balancing</i></b></h2>
<p>Load-Balancers are pieces of hardware focused on communication distribution Many Load-Balancers provide ssl/tls "offload" while handling cryptographic functions and communication to the back end servers.</p>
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
<ul>
<li>Multiple A records for same hostname</li>
<li>Queries yield different answers so different servers are contacted</li>
<li>Do an nslookup on google.com. You should get different IP's then your neighbor.</li>
</ul>
<img src="https://github.com/user-attachments/assets/853627c1-48b1-49b9-8573-b8265fa57e88">
<hr>
<h2><b><i>Layer 4 SLB</i></b></h2>
<ul>
<li>TCP/UDP ports operate at layer 4</li>
<li>Layer 4 SLB's use dedicated load balancers</li>
<li>Load balancers host "virtual IPs"(aka front-end) with the ip and port that end user uses to access a server</li>
<li>The load-Balancer than broker the connection with a server in the "backend"</li>
</ul>
<img src="https://github.com/user-attachments/assets/41f2b2d4-7978-4e07-a8e8-9410fd9bb0ce">
<hr>
<h2><b><i>Layer 7 SLB</i></b></h2>
<ul><li>Does a full-packet inspection to parse URL's and or Headers/Content-Metadata</li>
<li>Can be used to create a sacrificial lamb server [Specifically against DoS] to improve the reliability and security of internal systems.</li>
</ul>
<img src="https://github.com/user-attachments/assets/e59640cc-9d6c-47e7-93fc-a51afacc7ea2">
<hr>
<h2><b><i>SLB Service Monitoring</i></b></h2>
<p>Load-Balancers can also monitor servers/services to make sure they are running. If a server/service has been found to have gone done it will be removed from the pool.</p>
<p>This monitoring (aka health checks) can include:</p>
<ul><li>Simple IP, TCP, or UDP connectivity</li>
<li>Particular Protocol Response (SMTP, HTTP, FTP...)</li>
<li>Presence of a certain resource (web page) or successful completion of a transaction</li></ul>
<hr>
<h2><b><i>Load Balancing Issues</i></b></h2>
<p>Issue 1: The backend server will not be able to gain information to that of the IP address of the source of a packet due to the fact that the source IP is changed to that of the load balancer. <i>This causes issues for troubleshooting & incident response</i></p>
<p>Fix:</p>
<ul>
<li>For HTTP: -create the X-Forwarded-For header that adds the original source IP to the request.</li>
<li>For other protocols: - need extensive logging on the Load Balancer that correlates with the backend server logs. [Use Splunk]</li>
</ul>
<img src="https://github.com/user-attachments/assets/0f73160c-ee69-46b1-9abe-0ba391a2b46b">
<p>Issue 2: Some applications require servers to store information for the user. If user is directed to other servers that information may be lost.</i></p>
<p>Fix:</p>
<ul>
<li><b>Session Persistence</b> directing a client's requests to the same backend server for the duration of a session</li>
<li>Types of persistence: Simple [Based on IP], Cookies [http cookie set by LB], SSL [the use of SSL session IP]</li>
</ul>
</body>
</html>