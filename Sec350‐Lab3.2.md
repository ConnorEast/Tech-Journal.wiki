<!DOCTYPE html>
<html>
<head></head><body>
<p><a href="https://github.com/ConnorEast/Tech-Journal/wiki/SEC%E2%80%90350-Enterprise-&-Net-Security"><< <i>Previous page</i></a></p>
<h2> Commands run on Wazuh-East</h2>
<table><tr></tr>
<tr><td>wget https://packages.wazuh.com/4.7/wazuh-install.sh && sudo bash ./wazuh-install.sh -a</td><td></td><td></td></tr>
<tr><td>sudo bash ./wazuh-install.sh -i -o -a</td><td></td><td></td></tr>
<tr><td>cd /usr/share/wazuh-indexer/plugins/opersearch-security/tools</td><td></td><td></td></tr>
<tr><td>sudo bash ./wazuh-passwords-tool.sh -u admin -p [Insert Password]</td><td></td><td></td></tr>
<tr><td>systemctl restart wazuh-dashboard</td><td></td><td></td></tr>
<tr><td>systemctl restart filebeat</td><td></td><td></td></tr>
<tr><td>Open page at 172.16.200.10:443 on a web browser</td><tr>
</table>
<h2> Commands run on web01-East</h2>
<tr>
<td><ul>
<li>curl -o wazuh-agent-4.7.5-1.x64.rpm https://packages.wazuh.com/4.x/yum/wazuh-agent-4.7.5-1.x86_64.rpm && sudo WAZUH_MANAGER='172.16.200.10' WAZUH_AGENT_GROUP='linux' WAZUH_AGENT_NAME='web01-agent' rpm -ihv wazuh-agent-4.7.5-1.x86_64.rpm</li>
<li>sudo systemctl daemon-reload</li>
<li>sudo start wazuh-agent</li>
</ul></td>
<tr>




</body>
</html>