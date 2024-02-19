### Pre device checks:  
- on ad01, Confirm that the network adapter is set to SYS-255-01-LAN.  
- on DHCP01, Confirm that the network adapter is set to SYS-255-01-LAN.  
- On FW01, confirm network adapter 1 is set to SYS-255-01-WAN.Create a second network adapter on this device that is set up for SYS-255-01-LAN.  
- On wks01, Confirm that the network adapter is set to SYS-255-01-LAN.  
  
## Setting up the firewall:  
- Startup FW01 in a remote box and assign the LAN to em1 and the Wan to EM2. To do this follow the steps below.  
1. Type 1 and hit enter to go to the assign interfaces page.
2. type n for VLANS set up. When it says enter Wan Interface name type em0 and hit enter.
3. When it says Enter the LAN interface name type em1 and hit enter.
4. When it asks to confirm type y and hit enter.  
- Next we are going to be setting up the interfaces IP address. To do this start by typing 2 and hitting enter (this should bring you to "Set interface(s) IP address).  
1. To set up the Wan IP address type 1: then go through the setup process ignoring dhcp as well as ipv6. The only major thing to update would be the IPV4 address which in my case will be 10.0.17.106/24
2.To set up the LAN address select 2: then go through the setup process. Once you reach the IPV4 section select the number 10.0.5.2/24

