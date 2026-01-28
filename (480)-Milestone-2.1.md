<!DOCTYPE html><html><head></head><body>
<h3>Installing Win Server 2019:</h3>
<ul><li>Install ISO. ---- ISOs: X:\ISOs\S25\SYS480</li>
<li>Create new VM - 2cpu 4gb RAM, 90gb HDD [thin provision], Network adapter on VMNet for now</li>
</ul>
<img width="942" height="591" alt="{C0AB6B22-7DB4-4B02-B77A-5DADE918D961}" src="https://github.com/user-attachments/assets/95bcbe80-2cc6-4610-be29-82571a572840" />
<img width="1274" height="901" alt="{90E133C6-6F8C-44B2-BF5F-D221EA5FC622}" src="https://github.com/user-attachments/assets/50f82ac3-91d0-4203-911e-92bd0a32164c" />

4gb sounds low, but we will be mostly just interfacing via SSH after install, you can always change these settings later on if it gets laggy
Standard - Desktop Experience
Don’t set the admin password yet
On the screen where you are prompted to set an admin password, use CTRL+SHIFT+F3 to enter audit mode
Do NOT touch the small open dialogue (‘system preparation tool) for now
Open Powershell, enter ‘sconfig’
Select 5: Change to manual windows updates
Select 9: Change timezone to Eastern
Select 6: Install updates - ALL (you will need an internet connection, or it will say ‘no applicable updates’)
This is going to take multiple reboots, continue rebooting, searching for more updates and installing until no more updates are found!
This may take up to an hour! Go get some coffee and clean up Tech Journals

Install VMware tools
Right click in host console, guest OS - install vmware tools, this mounts to VM, then run in OS
Typical is fine


After you have installed all updates, VMWare tools, and restarted, then pull down the following Sysprep script: Sysprep script link: https://tinyurl.com/480sysprep 
Use wget to download the file
It’s highly recommended to run each line individually in order
Some lines are commented, uncomment them before running
When you reach the following command, stop and reboot ‘C:\Windows\System32\Sysprep\sysprep.exe /oobe /generalize /unattend:C:\unattend.xml’
When run, you may encounter a pop-up saying ‘sysprep tool is already running’, if so reboot again and run that sysprep command again manually
Once you are booting into a normal windows login screen and can no longer enter audit mode, your sysprep has completed
Finally, shut down and remove the CD/ISO from the VM in VM settings in ESXI
Make sure you’re VM is powered off and take a snapshot, name it ‘Base’

You’re done! You now have a clean snapshot of a Windows Server 19 we will use in future labs. You will also continue to use the VM now to set up your DC1, but having that clean snapshot is crucial, especially for future deployment/provisioning labs. Hold on to that clean snapshot, but moving forward we will continue with this VM as normal for setting up AD.

For this part, there is no demo and I won’t outline the steps other than basic deliverables. You are expected to do the AD setup remotely from your Xubuntu management box via powershell commands and document all of them!

Using your new baseline (make sure you have that Base snapshot), start it up and then access it only via SSH from your Xubuntu 
Add the Administrative user password
Change the segment to 480-WAN give it an ip of 10.0.17.4/24 and a hostname of dc1, you will want DNS and Gateway pointing to vyos:10.0.17.2 initially
Do remember to rename the computer before installing the forest if you didn't set it already.
Complete configuration using powershell/ssh from xubuntu-wan
Document all commands in your tech journal!
install adds (yourname.local)
install dns
create A and PTR entries for 
vcenter.yourname.local at 10.0.17.3
480-fw as 10.0.17.2
xubuntu-wan at 10.0.17.100
dc1 (just PTR needs to be added) at 10.0.17.4
enable remote desktop via powershell
install dhcp services
this is a good [reference](https://medium.com/@droidmlwr/install-ad-ds-dns-and-dhcp-using-powershell-on-windows-server-2016-ac331e5988a7)
create a dhcp scope from 10.0.17.101-150
router should be 10.0.17.2
dns server should be 10.0.17.4
make sure to create a named domain admin (yourname-adm.yourlastname.local)
</body>