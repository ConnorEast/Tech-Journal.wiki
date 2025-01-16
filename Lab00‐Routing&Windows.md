<!DOCTYPE html>
<html><head></head><body>
<div><h3>Goal: Implementation of a realisting environment [Lan & WAN] with Windows Server Core 2019<h3></div>
<hr>
<h3><i>Section 1: Firewall implementation</i></h3>
<table>
<tr><th>Steps</th><th>Purpose</th></tr>
<tr><td>Step 1: Confirm the firewall has access to both WAN & LAN Network Adapters</td><td>Allows for communication between networks</td></tr>
<tr><td>Step 2: Launch the Web Console</td><td></td></tr>
<tr><td>Step 3: go through the Wan interface setup and restart the box</td><td>Allows data to transfer from my WAN ip: 10.0.17.107 to the upstream gateway 10.0.17.2</td></tr>
<tr><td>Step 4: Select "Ping Host" and ping google</td><td> Confirms network connectivity</td></tr>
</table>
<h3>Section 2: Basic Windows Host Setup</h3>
<table>
<tr><th>Steps</th><th>Purpose</th></tr>
<tr><td>Step 1: "open lusmgr.msc"</td><td>This is where users are stored and the area in which one would go to create a new super user account.</td></tr>
<tr><td>Step 2: "under users, right click and select new user"</td><td>Once the new user is made you can log in with it</td></tr>
<tr><td>Step 3: "right click on the new user, select properties, select add group, select administrators"</td><td>This gives the account administartive level privileges.</td></tr>
<tr><td>Step 4: Set wks01 with a static IP </td><td></td></tr>
<tr><td>Step 5: change the device host name</td><td></td></tr>
<tr><td>Step 6: Go to the PFSense Firewall IP and complete the setup</td><td></td></tr>
</table>
<img src="https://github.com/user-attachments/assets/63970c33-c2ff-435a-92fa-d841d32ef135">

<h3>Section 2: AD01 Server Core Basics</h3>
<table>
<tr><th>Steps</th><th>Purpose</th></tr>
<tr><td>Step 1: Confirm the VM is on the LAN adapter</td><td>Allows internal network communication</td></tr>
<tr><td>Step 2: use the command "sconfig" and go through the setup of section 8</td><td>This allows for you to specify the Ip address, default gateway, and dns servers neccessary for proper network functionality.</td></tr>
<tr><td>Step 3:Install AD on Server Core <ul>
<li>"powershell"</li>
<li>"Install-WindowsFeature AD-Domain-Services -IncludeManagementTools"</li>
<li>"install-ADDSForest -DomainName east.local"</li>
</ul></td><td>The first command invokes powershell. The second command installs Active directory domain tools which allows for powershell compatability. The final command creates a new forest called "east.local"</td></tr>
</table>
<img src="https://github.com/user-attachments/assets/7c5c40c5-a42c-45e6-bfbe-7cb0a6bf2ccc">

<h3>Configuring MGMT01</h3>
<table>
<tr><th>Steps</th><th>Purpose</th></tr>
<tr><td>
<ul><li>"cmd"</li>
<li>"sconfig"</li>
<li>"5 > Manual"</li></ul></td><td>Opens a command prompt and disables automatic windows updates as new updates may break AD services.</td></tr>
<tr><td>Step 2: Manually set ip [10.0.5.10], gateway [10.0.5.2] & DNS [10.0.5.5]</td><td></td></tr>
<tr><td>Step 3: Change the host name and attach to the newly created domain.</td><td></td></tr>
<tr><td>Step 4: Open Server Manager, Select Manage > Add Rules and Features, and select "Remote Server Administration Tools", "Role Administration Tools", "AD DS and AD LDS Tools", "DHCP Server Tools", "File Services Tools" </td><td></td></tr>
<tr><td>Step 5: Select "Manage" > "add servers" > "[Name of Core]" </td><td>This adds the core server to the list of managable devices.</td></tr>
</table>

<img src="https://github.com/user-attachments/assets/cb1f6362-399e-469a-a9ab-d901a8dd7eae">

<table>
<tr><td></td><td></td></tr>
<tr><td></td><td></td></tr>
<tr><td></td><td></td></tr>
</table>
<hr>
<h2>Deliverables
<h3> Deliverable 1: Query for active connections
<img src="https://github.com/user-attachments/assets/2e5db491-8d66-4ae8-be04-64f6099621b9">
<h3> Deliverable 2: Enumerate Users</h3>
<img src="https://github.com/user-attachments/assets/af653490-e335-4154-8f2c-103aca875162">
<h3> Deliverable 3: DNS A Records </h3>
<img src="https://github.com/user-attachments/assets/ff2fee2d-dbab-415c-b649-bf43b6d168df">
<h3>Deliverable 4: Tracert</h3>
<img src="https://github.com/user-attachments/assets/14630cb8-82e7-4ec3-a035-563d2a45c4d1">
<h3>Deliverable 5: A Record List</h3>
![image](https://github.com/user-attachments/assets/1f5e299c-c860-4f7d-ad20-5bed05ed5e04)


</body>