<!DOCTYPE html>
<html>
<head></head>
<body>
<h3> Install DHCP tools to windows AD core </h3>
<table>
<tr><th>Step</th><th>Section</th><th>Images [If needed]</th></tr>
<tr><td>In "Server manager" go to > "tools\add-roles-and-features"</td><td></td><td></td></tr>
<tr><td>Under Server Rules: Select "DHCP Server"</td><td></td><td></td></tr>
<tr><td>Continue to the "results" tab and hit install</td><td></td><td></td></tr>
<tr><td>Once the installation has completed select "complete DHCP configuration"</td><td></td><td>
<img width="800" alt="image" src="https://github.com/user-attachments/assets/f36503d5-f900-40dc-8cbd-217bcc50e6af" />
</td></tr>
<tr><td>On the page labeled "Post-Install configuration wizard" confirm an admin accounts credentials are used. IE:connor.east-adm</td><td></td><td></td></tr>
<tr><td>Right click on the server and select DHCP services</td><td></td><td></td></tr>
<tr><td>From the DropDown right click Ipv4 and select new scope</td><td></td><td>
<img width="800" alt="image" src="https://github.com/user-attachments/assets/6f6f79f8-3985-4dc3-8c96-e21bbe6a1fd4" />
</td></tr>
<tr><td>On the "New Scope Wizard" add a Name and description for your scope.</td><td></td><td>
<img width="800" alt="image" src="https://github.com/user-attachments/assets/c32abb36-85dd-45bf-8390-ccba32260a46" />
</td></tr>
<tr><td>On the page labeled "IP Address Range" insert the information neccessarry for your system</td><td></td><td>
<img width="800" alt="image" src="https://github.com/user-attachments/assets/5d2ce57c-918b-490d-bb39-23dfab45612d" />
</td></tr>
<tr><td>On the page labeled "Add Exclusions and Delay" Leave it blank unless you have devices that need a specific IP to function</td><td></td><td></td></tr>
<tr><td>On the page labeled "lease duration" feel free to leave it as is</td><td></td><td>
<img width="800" alt="image" src="https://github.com/user-attachments/assets/4f9d84be-21f3-458a-a432-2f2a4dbfd501" />
</td></tr>
<tr><td>On the page labeled "Configure DHCP Options" confirm yes is selected and hit next</td><td></td><td></td></tr>
<tr><td>On the page labeled "Router (Default Gateway)" insert 10.0.5.2 in the location labeled "ip address"</td><td></td><td>
<img width="800" alt="image" src="https://github.com/user-attachments/assets/8ffb0810-933e-45ac-9804-eef311b1db8e" />
</td></tr>
<tr><td>Complete the rest of the setup</td><td></td><td></td></tr>
</table>
<h3> On your Wks01 server change the ethernet IPv4 settings to automatic instead of manual. before running the following commands
<table><tr><th>Command</th><th>Sect</th><th>Image</th></tr>
<tr><td>ipconfig /release</td><td>CLI</td><td>
<img width="800" alt="image" src="https://github.com/user-attachments/assets/5e61d71b-628c-4437-b93c-e29f870c1a20" />
</td></tr>
<tr><td>ipconfig /renew</td><td>CLI</td><td>
<img width="800" alt="image" src="https://github.com/user-attachments/assets/65b064f3-2eeb-447e-9821-d22ac60ace1a" />
</td></tr>
<tr><td>ipconfig /all</td><td>CLI</td><td>
<img width="800" alt="image" src="https://github.com/user-attachments/assets/de1fb98a-1642-4ff7-b074-cdab947d3717" />
</td></tr>
</table>
<h3>Section 2: Create a script</h3>
<ul>
<li>Named Domain User: connor.east-adm</li>
<li>IPv4 Address: </li>
<li>DHCP Server IP: 10.0.5.5</li>
<li>Gateway IP: 10.0.5.2</li>
<li>DNS's IP: 10.0.5.5</li>
<li></li>






<hr>
<h3>Deliverable 1: IPconfig /all</h3>
<img width="100%" alt="image" src="https://github.com/user-attachments/assets/80a34ebf-defb-433a-a2b1-eed71a5f25b5" />
<h3>Deliverable 2: dhcp_check.ps1</h3>







</body>
</html>