<!DOCTYPE html>
<html><head></head><body>
<h2>Adhoc VPN with SSH</h2>
<h3>Task overview</h3>
<span>This project is a large-scale project which requires the installation of new firewall accounts, RDP integration and external accessibility for a individual for MGMT02 Access from the WAN. This needs to be secured with multiple forms of authentication add needs to use a Local admin account. </span>
<h3>Goals:</h3>
<ul>
<li>Enable RDP on MGMT02: <a href="">source</a></li>
<li>Create named local Admin account: <a href="">source</a></li>
<li>Create DMZ->LAN rules for RDP [Source port: 3389]: <a href="">source</a></li>
<li>Create LAN->MGMT rules for RDP [Source port: 3389]: <a href="">source</a></li>
<li>Transfer SSH from Wan DFGW to connect to mgmt02: <a href="https://github.com/DefiantCoder/Tech-Journals/wiki/SEC-350-Lab-9.1-----*-RDP-over-SSH-*">source</a></li>
</ul>
<hr><br>
<h3>Configuration</h3>
<p><b>Step 1:</b> On MGMT02 enable "Remote Desktop through settings"</p>
<img src="https://github.com/user-attachments/assets/3593f4e7-61b5-4780-8047-6df0e7962747">
<p><b>Step 2:</b> Go to the MGMT02 Firewall and add port rules for 3398</p>
<img src="https://github.com/user-attachments/assets/851d230c-e719-48b7-a8c8-1cee500f3013">
<img src="https://github.com/user-attachments/assets/60e1d6a4-204f-46ea-88bc-5b95748ef87c">
<p><b>Step 3:</b> Create a named user.</p>
<span>The named user already exists</span>
<p><b>Step 4:</b> Vyos Rules Interface</p>
<table><tr><th>Interface</th><th>Command</th></tr>
<tr><th>edge02: DMZ <-> LAN</th><td>
<ul><li>set firewall name DMZ-to-LAN rule 10 action accept</li>
<li>set firewall name DMZ-to-LAN rule 10 description "RDP to LAN"</li>
<li>set firewall name DMZ-to-LAN rule 10 destination address 172.16.150.3</li>
<li>set firewall name DMZ-to-LAN rule 10 destination port 3389</li>
<br><br><tr><th>Nat Rules</th><td>
<li>set nat destination rule 20 inbound-interface eth0</li>
<li>set nat destination rule 20 translation address 172.16.150.3</li>
<li>set nat destination rule 20 protocol tcp</li>
<li>set nat destination rule 20 translation port 3389</li>
<li>set nat destination rule 20 destination port 3389</li>
</ul>
</td>
</tr>
<tr><th>edge02: LAN <-> MGMT</th><td>
<ul><li>set firewall name LAN-to-MGMT rule 10 action accept</li>
<li>set firewall name LAN-to-MGMT rule 10 protocol tcp</li>
<li>set firewall name LAN-to-MGMT rule 10 destination port 3389</li>
<li>set firewall name LAN-to-MGMT rule 10 source address 172.16.150.0/24</li>
<li>set firewall name LAN-to-MGMT rule 10 destination address 172.16.200.11</li>
<tr><th>Nat Rules</th><td>
<li>set nat destination rule 10 inbound-interface eth0</li>
<li>set nat destination rule 10 translation address 172.16.200.11</li>
<li>set nat destination rule 10 protocol tcp</li>
<li>set nat destination rule 10 translation port 3389</li>
<li>set nat destination rule 10 destination port 3389</li>
</ul>
</td>
</tr>
</table>

<h3>Deliverable 1:</h3>

<span>this should be a google drive based video that illustrates your successful RDP connection and that shows your SSH command [putty or openssh].  Make sure to document this because it is a commonly used method to access windows systems via an SSH jump box.
</span>


<h3>Images:</h3>
<h4>Command: <i>ssh -v -N -L 3390:172.16.200.11:3389 connor@10.0.17.132</i></h4>
<img src="https://github.com/user-attachments/assets/50061a5c-bbfa-46ec-8335-5b9e745ffd47">
<img src="https://github.com/user-attachments/assets/db3b6158-02a6-471e-94db-54e2b9ffd80f">




</body></html>