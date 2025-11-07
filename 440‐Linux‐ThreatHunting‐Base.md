<!DOCTYPE html><html><head></head><body>
<h2>finder.sh script</h2>
<pre>echo "List User Accounts"
awk -F: '{print $1}' /etc/passwd | sort
echo "-------------------------------- Networks opening"
netstat -tulwnp
echo "--------------------------------- Local Groups Information"
cat /etc/group
echo "--------------------------------- services"
systemctl list-units --type=service
echo "--------------------------------- List Processes"
ps aux
echo "--------------------------------- List files:"
ls -la /tmp
ls -la /opt
echo "--------------------------------- List Update.custom"
systemctl list-units
echo "--------------------------------- CronJob"
crontab -l
echo "--------------------------------- suid"
find / -perm -4000
echo "--------------------------------- Malicious Commands"
cat ~/.bash_history</pre>
<hr>
<h3>Installing the Malware</h3>
<pre>
wget https://research.cyfidant.com/thuglyfeLinux.zip
unzip thuglyfeLinux.zip  (password is: password)
cd thuglyfeLinux
sudo ./thug_simulator
</pre>

<table><tr><th>Prior to Execution</th><th>Following Execution</th></tr>
<tr><td>
<pre>

</pre>
</td>
<td>
<pre>

</pre>
</td></tr>



</table>



</body></html>