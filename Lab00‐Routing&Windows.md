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
<tr><td></td><td></td></tr>
<tr><td></td><td></td></tr>
</table>

<table>
<tr><th>Steps</th><th>Purpose</th></tr>
<tr><td></td><td></td></tr>
<tr><td></td><td></td></tr>
</table>
</body>