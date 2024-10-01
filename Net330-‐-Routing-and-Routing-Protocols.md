# Routing and Routing Protocols  
## What are Routers?  
Routers are, layer 3, devices meant to transfer packets to the correct device using IP as its medium between seperated networks.
Items in a specified network that can receive traffic from one another are considered a part of the Broadcast Domain.  
  
## Why Routing?  
Routers inspect packets for the destination address in order to determine the location in which the packet should be transferred.   

## Switching And Routing Tables:  
Switches state the Mac Addressess and the Port its connected to Routers give you the IP / Mask, Next hop, and the interface connected.

## Build Routing Table: 
For this duplicate each section and state if its a direct or indirect connection. Hops only increases when gone through multiple routers.  
<!DOCTYPE html>
<html>
<body>
<table>
<tr>
<th>Router</th><th>Network</th><th>Mask</th><th>Next Hop</th><th>interface</th><th>Hops</th>
</tr>
<tr>
<td>Central</td>
<td>153.104.1.0</td>
<td>/24</td>
<td>Direct</td>
<td>G0</td>
<td>-</td>
</tr>
<tr>
<td></td>
<td>153.104.28.0</td>
<td>/22</td>
<td>Direct</td>
<td>G1</td>
<td>-</td>
</tr>
<tr>
<td></td>
<td>153.104.8.0</td>
<td>/21</td>
<td>WLAN-IP</td>
<td>G0</td>
<td>1</td>
</tr>
<tr>
<td></td>
<td>153.104.58.0</td>
<td>/23</td>
<td>West-IP</td>
<td>G0</td>
<td>1</td>
</tr>
<tr>
<td></td>
<td>153.104.60.0</td>
<td>/23</td>
<td>East-IP</td>
<td>G0</td>
<td>1</td>
</tr>
<tr>
<td>West</td>
<td>153.104.1.0</td>
<td>/24</td>
<td>Direct</td>
<td>G1</td>
<td>-</td>
</tr>
<tr>
<td></td>
<td>153.104.58.0</td>
<td>/23</td>
<td>Direct</td>
<td>G1</td>
<td>-</td>
</tr>
<tr>
<td></td>
<td>153.104.28.0</td>
<td>/22</td>
<td>Central-Router</td>
<td>G0</td>
<td>1</td>
</tr>
<tr>
<td></td>
<td>153.104.8.0</td>
<td>/21</td>
<td>Wireless Router</td>
<td>G0</td>
<td>1</td>
</tr>
<tr>
<td></td>
<td>153.104.8.0</td>
<td>/21</td>
<td>Wireless Router</td>
<td>G0</td>
<td>1</td>
</tr>
<tr>
<td>East</td>
<td>153.104.1.0</td>
<td>/24</td>
<td>Direct</td>
<td>G1</td>
<td>-</td>
</tr>
<tr>
<td></td>
<td>153.104.6.0</td>
<td>/23</td>
<td>East Router</td>
<td>G1</td>
<td>-</td>
</tr>
<tr>
<td></td>
<td>153.104.28.0</td>
<td>/22</td>
<td>Central-Router</td>
<td>G0</td>
<td>1</td>
</tr>
<tr>
<td></td>
<td>153.104.8.0</td>
<td>/21</td>
<td>Wireless Router</td>
<td>G0</td>
<td>1</td>
</tr>
<tr>
<td></td>
<td>153.104.58.0</td>
<td>/23</td>
<td>West-IP</td>
<td>G0</td>
<td>1</td>
</tr>
</table>
</body>
</html>
  
## Default Route / Gateway / Last Resort:  
All internet traffic is sent to the ISP so that companies don’t need to know every single IP address. This increases Bandwidth and allows for us to only know our internal network.  
<img width="317" alt="image" src="https://github.com/user-attachments/assets/0ab04d83-7a57-4c46-a261-3b9efd4276ae">
## IGP: Interior Gateway Protocols:  
- IGP protocols are used internally: RIPv2, OSPF, ISIS  
## EGP: External Gateway Protocols:  
- EGP protocols are externally allocated between organizations: BGP (Border Gateway Protocol).  
- Used to scale networks, Define Administrative boundaries, and policies  

**RIPv2**
RIPv2 (Routing Internet Protocol V2) is a Distance Vector Protocol:  
- Routers Broadcasts/Multicasts their routing tables every 30-60s in order to update the tables of each other router on the network.  
- Routing preference is based solely on hops. It is easy to configure but is noisy and does not scale.  
<img width="348" alt="image" src="https://github.com/user-attachments/assets/4e4e6896-2227-4dca-b215-79dd3b5ea6ca">  
  
# OSPF  
OSPF (Open Shortest Path First) is a Link state routing protocol.  

- Routers locate their neighbors and send keep-alives, every 10 seconds, to the other routers otherwise it drops the link. It is also focused on Bandwidth and the fastest way to get to and from a location  
- Routing preference is based solely on hops. It is easy to configure but is noisy and does not scale.  
<img width="336" alt="image" src="https://github.com/user-attachments/assets/6d66eaff-bfd5-444e-ad16-df569b29b41c">



