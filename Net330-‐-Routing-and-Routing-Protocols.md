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
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
</table>


</body>
</html>