## Subnetting Reference Guide.  
### IP ADDR-Classes  
> Class A ---> Range: 0.0.0.0 - 127.255.255.255 ---> Default Subnet: 255.0.0.0  
> Class B ---> Range: 128.0.0.0 - 191.255.255.255 ---> Default Subnet: 255.255.0.0  
> Class C ---> Range: 192.0.0.0 - 223.255.255.255 ---> Default Subnet: 255.255.255.0  
> Class D ---> Range: 224.0.0.0 - 239.255.255.255 ---> Default Subnet: NA  
> Class E ---> Range: 240.0.0.0 - 255.255.255.255---> Default Subnet: NA    
  

### ~ Bit Subnet Conversion ~   
Class A Conversion:  
![image](https://github.com/ConnorEast/Tech-Journal/assets/157134218/07ace479-4618-4939-8167-0a003e801712)  
Class B Conversion:  
> Class B has the following binary values - 128, 64, 32, 16, 8, 4, 2, 1, 128, 64, 32, 16, 8, 4, 2, 1.  
> Class B has the following Subnet number - 2, 4, 8, 16, 32, 64, 128, 256, 512, 1024, 2048, 4096, 8192, 16384, 32768, 65536.  
> Class B has the following Hosts per Sub - 65636, 32768, 16384, 8192, 4096, 2048, 1024, 512, 256, 128, 64, 32, 16, 8, 4, 2.  
  
Class C conversion  
> Class C has the following binary values - 128, 64, 32, 16, 8, 4, 2, 1.  
> Class C has the following Subnet number - 2, 4, 8, 16, 32, 64, 128, 256.  
> Class C has the following Hosts per Sub - 256, 128 64, 32, 16, 8, 4, 2.  
  
### How Does network segmentation work?  
Network segmentation through subnetting is essentially the act of taking a network and setting limits based upon the devices IP. This allows for packets to remain localized between each subsection of the network and decreases network congestion while increasing security.

### Switches & Routers in subnetting:  
switches allow for network devices to communicate while mitigating network congestion. Switches work by memorizing either the MAC or IP address of the system and then checking if packets were being sent to a IP/MAC address on their network. A router connects all of the subnets within the network in order to allow for communication between the different subnets, as well as external communications.  
  
### CIDR (Classless Inter-Domain Routing) Notation  
CIDR notation is essentially the addition of a "/X" after an IP address. The X is calculated by the number of ones in the subnet mask. If the subnet mask was 255.255.255.255 the /X would be 32. If the subnet mask was 255.224.0.0 The X would be 11. Below is a caluclation of an IP address into Binary.  
> 198.10.5.0 == 11000000|00001010|000000101|00000000  
  
Let's say we wanted this address to be divided into 6 subnets. Given it is a C Address that means its base subnet would be 255.255.255.0 (/24). Given we want 6 subnets that must mean we will be taking 3 bits (3 bits will give us 8 subnets which covers the 6 subnets needed).  the first bit will have a value of 128, second 64, and third 32. This means the edited subnet would be 255.255.255.224. Below is said subnet in binary.  
> 255.255.255.224 == 11111111.11111111.11111111.11100000  
  
If we count the number of Bits set to 1 then the answer for our cider notation subnet would be /27. This is a lot simpler to read and calculate from instead of the basal subnet and is easier to look at and understand for non-tech Savey individuals.  
  
_If you were to make a subnet for a large company, you would want a class A network (CIDR between 8/22). If you were working with a medium sized corporation, you would want a class b network (CIDR between 16/24). Small networks can use a type C network (CIDR between 25/30)_  
  
### [Creating a VSwitch](https://docs.vmware.com/en/VMware-vSphere/7.0/com.vmware.vsphere.networking.doc/GUID-D21B3241-0AC9-437C-80B1-0C8043CC1D7D.html#:~:text=In%20the%20vSphere%20Client%2C%20right-click%20a%20data%20center,select%20a%20distributed%20switch%20version%20and%20click%20Next.)

