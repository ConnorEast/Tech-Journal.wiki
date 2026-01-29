<!DOCTYPE html><html><head></head><body>
<h3>Installing Win Server 2019:</h3>
<ul><li>Install ISO. ---- ISOs: X:\ISOs\S25\SYS480</li>
<li>Create new VM - 2cpu 4gb RAM, 90gb HDD [thin provision], Network adapter on VMNet for now</li>
</ul>
<img width="942" height="591" alt="{C0AB6B22-7DB4-4B02-B77A-5DADE918D961}" src="https://github.com/user-attachments/assets/95bcbe80-2cc6-4610-be29-82571a572840" />
<img width="1274" height="901" alt="{90E133C6-6F8C-44B2-BF5F-D221EA5FC622}" src="https://github.com/user-attachments/assets/50f82ac3-91d0-4203-911e-92bd0a32164c" />
<pre>Installation must be Desktop Experience Standard</pre>
<ul><li>Enter Audit mode [CTRL+SHIFT+F3] when asked for admin password</li>
<li>Open Powershell, enter ‘sconfig’</li>
<li>Select 5: Change to manual windows updates</li>
<li>Select 9: Change timezone to Eastern</li>
<li>Select 6: Install updates - ALL (you will need an internet connection, or it will say ‘no applicable updates’)
This is going to take multiple reboots, continue rebooting, searching for more updates and installing until no more updates are found!
This may take up to an hour! Go get some coffee and clean up Tech Journals</li></ul>
<img width="1021" height="737" alt="{6A06BB20-AD86-469F-BE6A-6962EEFA3D1E}" src="https://github.com/user-attachments/assets/f658c54b-6a56-44cd-bcdd-ba26a10a26ff" />


Install VMware tools
Right click in host console, guest OS - install vmware tools, this mounts to VM, then run in OS
Typical is fine
<img width="613" height="419" alt="{3DFF445B-343D-4B67-856D-55642EFC54B7}" src="https://github.com/user-attachments/assets/0f3dd0eb-53b4-47fc-9e43-95a8ea767305" />


After you have installed all updates, VMWare tools, and restarted, then pull down the following Sysprep script: Sysprep script link: https://tinyurl.com/480sysprep 
Use wget to download the file
It’s highly recommended to run each line individually in order
Some lines are commented, uncomment them before running
When you reach the following command, stop and reboot ‘C:\Windows\System32\Sysprep\sysprep.exe /oobe /generalize /unattend:C:\unattend.xml’
When run, you may encounter a pop-up saying ‘sysprep tool is already running’, if so reboot again and run that sysprep command again manually
Once you are booting into a normal windows login screen and can no longer enter audit mode, your sysprep has completed
<img width="636" height="497" alt="{4AEFB6D4-C6DD-412C-A63E-AE4F096EB584}" src="https://github.com/user-attachments/assets/ea9df0d1-f01b-4b24-8e86-40f975ef272a" />

Finally, shut down and remove the CD/ISO from the VM in VM settings in ESXI
Make sure you’re VM is powered off and take a snapshot, name it ‘Base’
<img width="476" height="358" alt="{8B661A91-2815-4FA1-A774-9EA13B1A0C61}" src="https://github.com/user-attachments/assets/919faf2c-ed62-45f0-9b86-690d8304968b" />


You’re done! You now have a clean snapshot of a Windows Server 19 we will use in future labs. You will also continue to use the VM now to set up your DC1, but having that clean snapshot is crucial, especially for future deployment/provisioning labs. Hold on to that clean snapshot, but moving forward we will continue with this VM as normal for setting up AD.

For this part, there is no demo and I won’t outline the steps other than basic deliverables. You are expected to do the AD setup remotely from your Xubuntu management box via powershell commands and document all of them!

Using your new baseline (make sure you have that Base snapshot), start it up and then access it only via SSH from your Xubuntu 
Add the Administrative user password
Change the segment to 480-WAN give it an ip of 10.0.17.4/24 and a hostname of dc1, you will want DNS and Gateway pointing to vyos:10.0.17.2 initially
Do remember to rename the computer before installing the forest if you didn't set it already.
Complete configuration using powershell/ssh from xubuntu-wan
<img width="851" height="326" alt="{E2078A9A-B2E9-4A5D-80C9-439D95332673}" src="https://github.com/user-attachments/assets/1aa510fc-9a57-4837-b979-3b0c993978a9" />
<br>
<h4>install adds (yourname.local)</h4>
<pre>
Install-WindowsFeature -name AD-Domain-Services -IncludeManagementTools
Import-Module ADDSDeployment
Install-ADDSForest -DomainName "east.local" -InstallDns
Add-DnsServerPrimaryZone -NetworkID "10.0.17.0/24" -ReplicationScope "Forest"
Add-DnsServerResourceRecordA -Name "vcenter" -ZoneName "east.local" -IPv4Address "10.0.17.3"
Add-DnsServerResourceRecordA -Name "480-fw" -ZoneName "east.local" -IPv4Address "10.0.17.2"
Add-DnsServerResourceRecordA -Name "dc1" -ZoneName "east.local" -IPv4Address "10.0.17.4"
Add-DnsServerResourceRecordA -Name "xubuntu-wan" -ZoneName "east.local" -IPv4Address "10.0.17.100"

</pre>
<img width="614" height="256" alt="{01AEE49A-5533-432E-884D-39709E885762}" src="https://github.com/user-attachments/assets/b0a986fc-5235-436a-b21a-e3e3a99ccbca" />
<img width="619" height="231" alt="{DA5B7C68-C253-45F9-97BA-D6C798D901CD}" src="https://github.com/user-attachments/assets/4fa69fa3-f80b-4d77-a0f9-8532d4b9683b" />
<img width="602" height="424" alt="{1C051433-66DE-4F84-ACD3-EE0F257B9595}" src="https://github.com/user-attachments/assets/d9136f89-c275-444b-852d-b94cd2bce238" />


install dns
<ul>
<li>create A and PTR entries for 
vcenter.yourname.local at 10.0.17.3
480-fw as 10.0.17.2
xubuntu-wan at 10.0.17.100
dc1 (just PTR needs to be added) at 10.0.17.4</li></ul>
<pre>Add-DnsServerResourceRecordA -Name "vcenter" -ZoneName "east.local" -IPv4Address "10.0.17.3" -CreatePtr
Add-DnsServerResourceRecordA -Name "480-fw" -ZoneName "east.local" -IPv4Address "10.0.17.2" -CreatePtr
Add-DnsServerResourceRecordA -Name "dc1" -ZoneName "east.local" -IPv4Address "10.0.17.4" -CreatePtr
Add-DnsServerResourceRecordA -Name "xubuntu-wan" -ZoneName "east.local" -IPv4Address "10.0.17.100" -CreatePtr</pre>
enable remote desktop via powershell

<img width="647" height="374" alt="image" src="https://github.com/user-attachments/assets/f2beba83-e2a4-4cb2-896b-f0d43074963b" />
<pre>
Set-ItemProperty -Path 'HKLM:\System\CurrentControlSet\Control\Terminal Server' -Name "fDenyTSConnections" -Value 0
Enable-NetFirewallRule -DisplayGroup "Remote Desktop"
Set-ItemProperty -Path 'HKLM:\System\CurrentControlSet\Control\Terminal Server\WinStations\RDP-Tcp' -Name "UserAuthentication" -Value 0
Get-ItemProperty -Path 'HKLM:\System\CurrentControlSet\Control\Terminal Server' -Name "fDenyTSConnections"
</pre>
install dhcp services
this is a good [reference](https://medium.com/@droidmlwr/install-ad-ds-dns-and-dhcp-using-powershell-on-windows-server-2016-ac331e5988a7)
create a dhcp scope from 10.0.17.101-150
router should be 10.0.17.2
dns server should be 10.0.17.4
<img width="652" height="156" alt="image" src="https://github.com/user-attachments/assets/91762a23-de38-45b2-89f7-8cc62b07889d" />
<img width="656" height="153" alt="image" src="https://github.com/user-attachments/assets/2ecfba6d-2e4f-4e05-b4ff-15c8d2464175" />
<img width="659" height="134" alt="image" src="https://github.com/user-attachments/assets/a9f71c6d-f68d-4ffb-8cbb-5cc6d3d04309" />
<img width="647" height="106" alt="image" src="https://github.com/user-attachments/assets/e4325c47-ba79-4879-b406-8d9df44c2ad8" />

<pre>
Add-DhcpServerv4Scope -Name "East Network" -StartRange 10.0.17.101 -EndRange 10.0.17.150 -SubnetMask 255.255.255.0 -State Active
Set-DhcpServerv4OptionValue -ScopeId 10.0.17.0 -Router 10.0.17.2
Set-DhcpServerv4OptionValue -ScopeId 10.0.17.0 -DnsServer 10.0.17.4
Set-DhcpServerv4OptionValue -ScopeId 10.0.17.0 -DnsDomain "east.local"
</pre>
make sure to create a named domain admin (yourname-adm.yourlastname.local)
<pre>New-ADUser -Name "connor.east-adm" -SamAccountName "connor.east-adm" -UserPrincipalName "yourname-adm@east.local" -AccountPassword (ConvertTo-SecureString "[insertpass]" -AsPlainText -Force) -Enabled $true -PasswordNeverExpires $true
Add-ADGroupMember -Identity "Domain Admins" -Members "yourname-adm"</pre>
<img width="653" height="592" alt="image" src="https://github.com/user-attachments/assets/125454a4-7582-443f-b22a-e6b6dd222d34" />
</body>