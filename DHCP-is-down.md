## DHCP is DOWN!   
Assignment: The DHCP server had a catastrophic failure, having been stolen from the server room! User workstation is unable to login to the domain.  Alice, the CIO, is very concerned and she needs it taken care of ASAP TODAY!! Alice wants the DHCP deployed on a Windows member server, and it needs to work exactly the same way as the old DHCP server. Now Figure it out.

### Setting up DHCP on AD.  
Step 1: Go to Server manager, Add roles and features, FS01-Connor, click the radio box next to DHCP Server, at the location "/Remote Server Administration Tools/Role Administration tools" click the radio box next to "DHCP Server Tools" and go to the install page. Install DHCP.  
Step 2: Once the download has completed, Go to Server Manager > DHCP and right click on FS01-connor. click dhcp manager.
Step 3: Once DHCP manager is opened click on the down arrow located next to FS01-connor.connor.local. and right click on IPv4 choosing new scope. Create a scope.
![image](https://github.com/ConnorEast/Tech-Journal/assets/157134218/45d696de-9d16-4dc1-8734-8efd85c758e9)


### Setting up the DHCP Core:  
Step 1: type "powershell" into the command prompt and press enter.   
Step 2: In PowerShell use the command: "_**Install-WindowsFeature DHCP -IncludeManagementTools" **_ 
Step 3: Use the command _** "dism.exe /Online /enable-feature /featurename:DHCPServer""**_ in the cmd.  
Step 4: I used the powershell command _**"netsh advfirewall firewall add rule name ="Open Port 68" dir=in action=allow protocol=tcp localport=68"**_ for both port 68 and 67  
Step 5: I used the command _**"Set-DhcpServer4OptionValue -DNSServer 10.0.5.5 -DNSDomain connor.local -Router 10.0.5.2"**_.
Step 6: use the command _**"sc queryex dhcp"**_ to confirm dhcp is running  
![image](https://github.com/ConnorEast/Tech-Journal/assets/157134218/9029f7ce-a315-4d3e-a7fd-9b6f40c462d5)
  
  
  

  
 
 ## Deliverable 1:  
![image](https://github.com/ConnorEast/Tech-Journal/assets/157134218/8787e2d3-24e0-4ec7-b1da-c882b4cbee97)  
## Deliverable 2:  
![image](https://github.com/ConnorEast/Tech-Journal/assets/157134218/2106329c-4c7b-4bb5-b1d2-fcc4a67b31a5)  
## Deliverable 3:  
https://github.com/ConnorEast/Tech-Journal/wiki/DHCP-is-down./_edit





