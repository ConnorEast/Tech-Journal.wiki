### Pre device checks:  
- on ad01, Confirm that the network adapter is set to SYS-255-01-LAN.  
- on DHCP01, Confirm that the network adapter is set to SYS-255-01-LAN.  
- On FW01, confirm network adapter 1 is set to SYS-255-01-WAN.Create a second network adapter on this device that is set up for SYS-255-01-LAN.  
- On wks01, Confirm that the network adapter is set to SYS-255-01-LAN.  
  
## Setting up the firewall:  
Startup FW01 in a remote box and assign the LAN to em1 and the Wan to EM2. To do this follow the steps below.  
1. Type 1 and hit enter to go to the assign interfaces page.
2. type n for VLANS set up. When it says enter Wan Interface name type em0 and hit enter.
3. When it says Enter the LAN interface name type em1 and hit enter.
4. When it asks to confirm type y and hit enter.  
Next we are going to be setting up the interfaces IP address. To do this start by typing 2 and hitting enter (this should bring you to "Set interface(s) IP address).  
1. To set up the Wan IP address type 1: then go through the setup process ignoring dhcp as well as ipv6. The only major thing to update would be the IPV4 address which in my case will be 10.0.17.106/24
2.To set up the LAN address select 2: then go through the setup process. Once you reach the IPV4 section select the number 10.0.5.2/24

## Setting up the client.  
Reopen your vSphere client, select wk01 and Boot it up. Given it is going to be reset you will have to use the Champuser account and its respective password.  

Next go to your system properties settings and change your Devices name. I will choose wks01-connor to keep it consistent with previous labs.  

Next create a admin account by going to lusrmgr.msc and follow the next steps.
1. Add a local users by right clicking on Users, select new local user and create an account called connor.adm-loc. Choose a password you can remember. and select password never expires. and select ok.
2.Right click on connor.adm-local and go to properties. From their go to "Members Of" and add the account to WKS01-CONNOR\Administrators. Hit ok.
3.Log out of your device and log back in under connor.adm-local  
  
Once you have logged into your admin account you should go to https://10.0.5.2. This page should be the pfsense login page. login to the page using the username being Admin, and the password being pfsense. 
- On the general information page append the following information
> Hostname : fw1-connor  

> Domain : connor.local  

> primary DNS server : 8.8.8.8
- Continue through the next pages until you set your account password and then your firewall should generally be configured.  
  
Before moving onto the next step confirm internet accessibility by using the Ping command on your terminal.

## Setting up ADDS:  
Step one is to go to the ethernet adapter settings and edit the IPV4 information to the following:  
> Ip Address: 10.0.5.5  
> Subnet Mask: 255.255.255.0  
> Default Gateway: 10.0.5.2  
> Preferred DNS server: 10.0.5.2  
Once that has been complete hit "ok" Next your going to want to change the name of the device. Do this by following the steps before:  
1. Go to System, System Properties, Click the "Change" button and that should bring up a box. Insert the name ad01-connor into the section asking for your computer name. Select Workgroup and confirm the box has the word WORKGROUP in it. then press ok.  
2. Reboot your device.  
  
Once the device has been rebooted you should try pinging google.com to confirm your connection. If this has worked, then next you should open the Windows server manager.



