<!DOCTYPE html>
<html><head><body>
<h2>Champlain Router</h2>
<table><tr><th>CLI</th><th>CLI</th></tr>
<tr><td>champ-router(config)#</td><td>interface FastEthernet0/1</td></tr>
<tr><td>champ-router(config-if)#</td><td>ip address 172.16.84.1 255.255.255.0</td></tr>
<tr><td>champ-router(config-if)#</td><td>exit</td></tr>
<tr><td>champ-router(config)#</td><td>interface FastEthernet0/0</td></tr>
<tr><td>champ-router(config-if)#</td><td>ip address 216.93.144.2 255.255.255.0</td></tr>
<tr><td>champ-router(config-if)#</td><td>exit</td></tr>
<tr><td>champ-router(config)#</td><td>access-list 101 permit ip 172.16.84.0 0.0.0.255 192.168.25.0 0.0.0.255</td></tr>
<tr><td>champ-router(config)#</td><td>crypto isakmp policy 10</td></tr>
<tr><td>champ-router(config-isakmp)#</td><td>encryption aes 256</td></tr>
<tr><td>champ-router(config-isakmp)#</td><td>authentication pre-share</td></tr>
<tr><td>champ-router(config-isakmp)#</td><td>group 5</td></tr>
champ-router(config-isakmp)#</td><td>exit</td></tr>
<tr><td>champ-router(config)#</td><td>crypto isakmp key NET330 address 140.230.18.2</td></tr>
<tr><td>champ-router(config)#</td><td>crypto ipsec transform-set VPN-SET esp-aes esp-sha-hmac</td></tr>
<tr><td>champ-router(config)#</td><td> crypto map VPN-MAP 10 ipsec-isakmp</td></tr>
<tr><td>champ-router(config-crypto-map)#</td><td>description VPN connection to Middlebury</td></tr>
<tr><td>champ-router(config-crypto-map)#</td><td>set peer 140.230.18.2</td></tr>
<tr><td>champ-router(config-crypto-map)#</td><td>set transform-set VPN-SET</td></tr>
<tr><td>champ-router(config-crypto-map)#</td><td>match address 101</td></tr>
<tr><td>champ-router(config-crypto-map)#</td><td>exit</td></tr>
<tr><td>champ-router(config)#</td><td>interface FastEthernet 0/0</td></tr>
<tr><td>champ-router(config-if)#</td><td>crypto map VPN-MAP</td></tr>
<tr><td>champ-router(config-if)#</td><td>exit</td></tr>
<tr><td>champ-router(config)#</td><td>interface FastEthernet0/0</td></tr>
<tr><td>champ-router(config-if)#</td><td>crypto map VPN-MAP</td></tr>
<tr><td>champ-router(config-if)#</td><td>ip route 0.0.0.0 0.0.0.0 216.93.144.1</td></tr>
</table>
<hr>
<h2>Middlebury Router</h2>
<table><tr><th>CLI</th><th>CLI</th></tr>
<tr><td>mid-router(config)#</td><td>interface FastEthernet0/0</td></tr>
<tr><td>mid-router(config-if)#</td><td>ip address 140.230.18.2 255.255.255.0</td></tr>
<tr><td>mid-router(config-if)#</td><td>exit</td></tr>
<tr><td>mid-router(config)#</td><td>interface FastEthernet0/1</td></tr>
<tr><td>mid-router(config-if)#</td><td>ip address 192.168.25.1 255.255.255.0</td></tr>
<tr><td>mid-router(config-if)#</td><td>exit</td></tr>
<tr><td>mid-router(config)#</td><td>access-list 101 permit ip 192.168.25.0 0.0.0.255 172.16.84.0 0.0.0.255</td></tr>
<tr><td>mid-router(config)#</td><td>crypto isakmp policy 10</td></tr>
<tr><td>mid-router(config-isakmp)#</td><td>encryption aes 256</td></tr>
<tr><td>mid-router(config-isakmp)#</td><td>authentication pre-share</td></tr>
<tr><td>mid-router(config-isakmp)#</td><td>group 5</td></tr>
<tr><td>mid-router(config-isakmp)#</td><td>exit</td></tr>
<tr><td>mid-router(config)#</td><td>crypto isakmp key NET330 address 216.93.144.1</td></tr>
<tr><td>mid-router(config)#</td><td>no crypto isakmp key NET330 address 216.93.144.1</td></tr>
<tr><td>mid-router(config)#</td><td>crypto isakmp key NET330 address 216.93.144.2</td></tr>
<tr><td>mid-router(config)#</td><td>crypto ipsec transform-set VPN-SET esp-aes esp-sha-hmac</td></tr>
<tr><td>mid-router(config)#</td><td>crypto map VPN-MAP 10 ipsec-isakmp</td></tr>
<tr><td>mid-router(config-crypto-map)#</td><td>description VPN connection to Champlain</td></tr>
<tr><td>mid-router(config-crypto-map)#</td><td>set peer 216.93.144.2</td></tr>
<tr><td>mid-router(config-crypto-map)#</td><td>set transform-set VPN-SET</td></tr>
<tr><td>mid-router(config-crypto-map)#</td><td>match address 101</td></tr>
<tr><td>mid-router(config-crypto-map)#</td><td>exit</td></tr>
<tr><td>mid-router(config)#</td><td>int fa0/0</td></tr>
<tr><td>mid-router(config-if)#</td><td>crypto map VPN-MAP</td></tr>
<tr><td>mid-router(config-if)#</td><td>exit</td></tr></table>
<hr>






</body></html>