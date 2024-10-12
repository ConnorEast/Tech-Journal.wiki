## Network Protocol Overview:  
**Question 1:** Define a network protocol:   
  
**Answer 1:** A network protocol is a set of rules and functions that dictate how communication between devices are facilitated.  

  

**Question 2:** Define a protocol Suite:  
  
**Answer 2:** A collection of protocols which are used in tandem to facilitate a specific function. DHCP would be an example.  

  

**Question 3:** Network Layer Models: Types & Benefits?  
  
**Answer 3:** Unless I'm missing something this would be the OSI model correct? either way the benefits would be a logical structure which can be followed during the creation process of new applications thereby allowing new structures to function on the internet and with seperate protocols.  

  

**Question 4:** What are the layers of the OSI model and what are their purposes:  
1. **Physical:** Copper Cabling, Fiber Optic Cabling, et;all
2. **Data-link:** MAC addressing configuration routing
3. **Network:** IP addressing configuration routing
4. **Transport:** Data-Transfer between systems and hosts.
5. **Session:** Establishes and terminates connections.
6. **Presentation:** Data Encryption Translation + Compression
7. **Application:** Firewalls, UI, anything front facing pretty much.   

  
**Question 5:** What is encapsulation?:  
  
**Answer 5:** Encapsulation is the process of appending data at each layer of the osi model. This is essentially how packets are created and is done to confirm the packets have all of the neccessary information for internal and external routing.  

***
## Ethernet & ARP:  
**Question 1:** Frame Format:   
  
**Answer 1:** A frame format is the way in which a packet is organized. The first 6 bytes are the destination address, the Second 6 bytes are the source address and the final 2 bytes states what's in the header.   
   
  
**Question 2:** MAC address format and OUI.     
   
**Answer 2:** MAC addresses are written in hex. the first 3 bytes are the OUI, Organization Unit Identifier, while the final 3 are used to uniquely identify the device.  
   
  
**Question 3:** why do we need layer 2 and layer 3 address resolution?     
   
**Answer 3:** Without layer 2 address resolution, for IEEE802 Mac Addresses, Devices wouldn't be able to route data back to the original recipient. Without layer 3 address resolution, IP based, devices would not be able to communicate outside of their networks.  
   
  
**Question 4** What is ARPs order of request?    
   
**Answer 4:** Source device wants to send a IP datagram. Device must decide if it is on the network or off the network. If it is on the network it broadcasts asking for the mac address of the destination IP. If it is on a distant network it broadcasts the default gateways mac address. Originally query uses the mac address FF:FF:FF:FF:FF:FF   
   
  
**Question 5:** ARP general message Format:   
   
**Answer 5:** 16:Hard Address Type, 16: Protocol Address Type, 8: Header length, 8: Paddr Length, 16: Operation, 31: Sender HADDR, 16: Sender HADDR 16: Sender PADDR,16 Sender PADDR,16: Target HADDR,31: Target HADDR, 31: Target PADDR.  
   
  
**Question 6:** ARP and Default Gateway   
   
**Answer 6:** Communication on a secondary network requires the mac address of the default gateway. ARP will send out a message with a MAC address of FF:FF:FF:FF:FF:FF  
   
  
**Question 7:** ARP Bandwidth and performance issues:   
   
**Answer 7:** While ARP messages are not large they do cause performance issues as it requires constant broadcasting which eats up the CPU.  
   
  
**Question 8:** What is ARP caching:  
   
**Answer 8:** ARP Caching is the proccess of saving pre-routed location into the table per jump, this effectively decreases the broadcasting needs required.   
   
  
**Question 9:** What security concerns are associated with MAC spoofing   
   
**Answer 9:** Bypassing MAC based security rules, Impersonation, Denial of Service attacks, and redirecting traffic.   
    
  
**Question 10:** What security concerns are associated with ARP spoofing   
   
**Answer 10:** Someone sets their IP to a legitimate server so that their device can recieve traffic intended for the original recipient. 
     
  
**Question 11:** General ARP spoofing Mitigation Methods   
   
**Answer 11:** Use MAC to Port mapping, use switch features that protect against ARP spoofing, use static IP to MAC mapping, Dynamic ARP inspection/DHCP spoofing. 
 
***
**Question 1:** Important IP functions     
   
**Answer 1:** Layer 3 protocol which allows for communication between devices on separate networks. Without an IP devices wouldn't be able to send packets back to the recipient. The major functions are; Addressing, Routing, Fragmentation and reasembly (Layer 1/2).  
   
  
**Question 2:** IP header Fields     
   
**Answer 2:** Version, Header Length, Type of Service  , Total Length, Identification, IP Flags, Fragment OFfset, TTL, Protocol, Header Checksum, Source Address, Destination Address, IP option.
   
  
**Question 3:** Time to Live (TTL)      
   
**Answer 3:** upon each successful or unsuccessful hop, the TTL ticks down. Once it hits 0 then the packet    
   
  
**Question 4** Routing Princibles    
   
**Answer 4:**    
   
  
**Question 5:** Routing Tables    
   
**Answer 5:**   
   
  
**Question 6:** Need for Routing Protocols   
   
**Answer 6:**   
   
  
**Question 7:** Distance Vector VS Link state Routing Protocol  
   
**Answer 7:**   
   
  
**Question 8:** Interior VS Exterior Gateway routing protocols.  
   
**Answer 8:** 
***
**Question 1:** Purpose of NAT:     
   
**Answer 1:**    
   
  
**Question 2:** Functions of NAT'ing router:      
   
**Answer 2:**   
   
  
**Question 3:** IP masquerading:      
   
**Answer 3:**   
   
  
**Question 4** Port-Address-Translation:    
   
**Answer 4:**    