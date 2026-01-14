<h2>Intro to Hypervisors</h2>
<h3>Assignment Prompt</h3>
<p>Do some self-guided research into the components and considerations of a hypervisor implementation. Start by thinking about what we discussed in the lecture and build on that by finding external sources (they don't have to be scholarly sources, but try to avoid heavily sponsored or AI generated content).</p>
<h3>Scenario</h3>
<p>You work for a medium sized business (200 employees) that has found itself in need of a home grown virtualization solution, on premises with physical hardware. You need to be able to host ~100 VMs & 100 containers, mostly Linux, that serve external web apps, internal services, and developer platforms. Keep the following in mind during your research.</p>
Consider the following (rough estimations for hardware are fine):
<pre>Hardware:

Server-grade rack-mounted solutions (can use resources from a second hand market like savemyserver, but don't worry about budget or pricing).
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