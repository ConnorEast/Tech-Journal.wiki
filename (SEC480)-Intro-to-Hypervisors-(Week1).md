<h2>Intro to Hypervisors</h2>
<h3>Assignment Prompt</h3>
<p>Do some self-guided research into the components and considerations of a hypervisor implementation. Start by thinking about what we discussed in the lecture and build on that by finding external sources (they don't have to be scholarly sources, but try to avoid heavily sponsored or AI generated content).</p>
<h3>Scenario</h3>
<p>You work for a medium sized business (200 employees) that has found itself in need of a home grown virtualization solution, on premises with physical hardware. You need to be able to host ~100 VMs & 100 containers, mostly Linux, that serve external web apps, internal services, and developer platforms. Keep the following in mind during your research.</p>
Consider the following (rough estimations for hardware are fine):
<pre>Hardware:

Server-grade rack-mounted solutions.
RAM & CPU resource needs.
Consider Intel VT & AMD-V
SSD vs HDD (and why)
RAID cards, NICS (what speeds?)
etc.
Compare at least 2 different hypervisor options

Licensing costs
Compatibility
Scalability
Features
Network and Storage

Research a basic network design for a small-mid scale hypervisor implementation
Compare options for VM storage
NFS, iSCSI, direct attached, etc.
Will there be separate vlans for storage
Redundancy considerations</pre>
<br><hr>
<h3>Deliverable:</h3>
<p>To begin, let's discuss hardware. I’d suggest a total of 4 servers, rack mounted, and hosting proxmox [type 1 hypervisor]. The servers should be Dell PowerEdge R720’s (12th gen, 2U form factor). Each of the Dell PowerEdge R720’s should be able to handle up to 80 boxes concurrently with minimal difficulty if configured with E5-2600 v1/v2 processors and 768GB DDR3 Ram. As such that would mean you should be able to host 320 VM’s leaving room for further expansion. If expansion was not an issue one R720 should be used as a redundant server for any and all necessary VM’s required for everyday functionality by hosting Proxmox Backup Server.</p><br>
<p>I'd suggest Intel vt over AMD-v because of its compatibility with the Dell servers which have been specified. In relation to storage I’d suggest SSD’s as they have quicker read write speeds as well as improved latency which are better for more unpredictable applications and services. Should you decide to run HDD’s the likelihood of system failure is high when enabling/starting multiple VMS at once.</p>

<h3>Hardware</h3>
<table><tr><th>Servers</th><th>Processor</th><th>Ram/Memory</th><th>RAID</th><th>COST</th></tr>
<tr><td><a href="https://i.dell.com/sites/content/shared-content/data-sheets/en/Documents/Dell-PowerEdge-R720-Spec-Sheet.pdf">Dell R720</a></td>
<td>Intel® Xeon® processor E5-2600 or E5-2600 v2 product family</td>
<td>DDR3 DIMMs
[24 slots]
</td>
<td>PERC Series [S110, H310, H710, H710P]</td>
<td>$465
[[Ebay](https://www.ebay.com/b/Poweredge-R720/11211/bn_7023333030)]</td></tr>
</table><br>
<p>For the raid controller it would be a PERC Series H710P as it has the ability to protect the write cache during power loss; protects integrity. <a href="https://i.dell.com/sites/csdocuments/shared-content_data-sheets_documents/en/dell-perc-h710p-spec-sheet.pdf">[dell-perc-h710]</a>. For storage I would do NFS as I use it personally, but here is a comparison table.</p>
<table>
<tr>
<td>NFS<br>
~ Simple and allows for heightened automatability
</td>
<td>ISCSI<br>
~Accessed via ethernet, great for clusters
</td>
<td>Das<br>
~ Local Storage [not feasible for this network]
</td>
<td>Ceph<br>
~ Hard to setup but high redundancy and availability
</td></tr>
</table>
<table><tr><td>Redundant Storage:<br>
— 2TB NFS SSD Drives, [Raid 1] (connected between 2 separate hosts for failover; available through proxmox nfs share)</td></tr></table><br><hr>
<h3>Proxmox Vs ESXI Comparison</h3>