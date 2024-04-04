# Sys-255 Final Project Stats: Apache PHP Web Server
### Dictionary:  
*  CBK == Connor, Benjamin, Kerry;  
*  FW01 == Firewall 1;  
*  AD01 == Active Directory 1;  
*  LWS1 == Linux Web Server 1;  
*  LCA1 == Linux Certificate Authority 1;  
*  WRK1 == Work Station 1;
### Machine Stats.
AD Forest/Realm == CBK.local;  
* [FW01-CBK](https://github.com/ConnorEast/Tech-Journal/wiki/Assessment-preparation:--2-19-24#setting-up-the-firewall) ---> IP/LAN/EM1:10.0.5.2  ---> Subnet:255.255.255.0(/24)
* [AD01-CBK](https://github.com/ConnorEast/Tech-Journal/wiki/Assessment-preparation:--2-19-24#setting-up-adds-through-server-manager) ---> IP:10.0.5.4  ---> Subnet:255.255.255.0(/24) --> Gateway: 10.0.5.2 --> DNS: 10.0.5.2
* LWS1-CBK ---> IP:10.0.5.6  ---> Subnet:255.255.255.0(/24) --> Gateway: 10.0.5.2 --> DNS: 10.0.5.2
* LCA1-CBK ---> IP:10.0.5.8  ---> Subnet:255.255.255.0(/24) --> Gateway: 10.0.5.2 --> DNS: 10.0.5.2
* WRK1-CBk ---> IP:10.0.5.10  --> Subnet:255.255.255.0(/24) --> Gateway: 10.0.5.2 --> DNS: 10.0.5.2  
  
### General Network Diagram:
![image](https://github.com/ConnorEast/Tech-Journal/assets/157134218/30c9891c-14bd-457d-ae7c-e8450ae99b16)  

  
  
### [Setting Up Apache, MySql, and Virtual Hosting:](https://github.com/ConnorEast/Tech-Journal/wiki/Virtual-Hosting)

  