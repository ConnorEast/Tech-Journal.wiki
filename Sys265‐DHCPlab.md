<!DOCTYPE html>
<html>
<head></head>
<body>
<a href="https://github.com/ConnorEast/Tech-Journal/wiki/SYS%E2%80%90265:-SysADM-&-Net-Services"><< <i>Previous Page</i> </a>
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
<h3>Section 2: Create a script that locates the following information</h3>
<ul>
<li>Named Domain User: connor.east-adm</li>
<li>IPv4 Address: </li>
<li>DHCP Server IP: 10.0.5.5</li>
<li>Gateway IP: 10.0.5.2</li>
<li>DNS's IP: 10.0.5.5</li>
<li></li>
<h4>The Powershell Script Written out.</h4>
<table><tr><td>
<ul><li><i><b># locate Domain user and assign it to a variable</b></i></li>
<li> ~~~~ $domainUserName = [System.Security.Principal.WindowsIdentity]::GetCurrent().name</li>
<li><i><b># Locates the IPv4 address from the first network adapter available and assign it to a variable</b></i></li>
<li> ~~~~ $networkAddress = Get-NetIPAddress | Where-Object { $_.AddressFamily -eq 'IPv4'}</li>
<li><i><b># Get DHCP Server IP From network address and assign it to a variable</b></i></li>
<li> ~~~~ $dhcpServerIP = Get-WmiObject -Class Win32_NetworkAdapterConfiguration | Where-Object {$_.DHCPEnabled -eq $true} | Select-Object -ExpandProperty DHCPServer</li>
<li><i><b># Get DNS Server Address and set it equal to a variable</b></i></li>
<li> ~~~~ $dnsIP = Get-DnsClientServerAddress | Select-Object -ExpandProperty ServerAddresses</li>
<li><i><b># The following commands output the contents of the variables above</b></i></li>
<li> ~~~~ Write-Host "Domain User: $domainUserName"</li>
<li> ~~~~ Write-Host "IPv4 Address: $($networkAddress.IPAddress)"</li>
<li> ~~~~ Write-Host "DHCP Server: $dhcpServerIP"</li>
<li> ~~~~ Write-Host "Gateway IP: $gatewayIP"</li>
<li> ~~~~ Write-Host "DNS IP: $dnsIP"</li></ul>
</td></tr></table>




<hr>
<h3>Deliverable 1: IPconfig /all</h3>
<img width="100%" alt="image" src="https://github.com/user-attachments/assets/80a34ebf-defb-433a-a2b1-eed71a5f25b5" />
<h3>Deliverable 2: dhcp_check.ps1</h3>
<img width="100%" src="https://github.com/user-attachments/assets/432eebe7-3cf0-4f9a-972e-5a7d3033ecaf">

<img width="100%" src="https://github.com/user-attachments/assets/099a5557-9e7d-4e02-bc3c-ad26909ad53d">






</body>
</html>