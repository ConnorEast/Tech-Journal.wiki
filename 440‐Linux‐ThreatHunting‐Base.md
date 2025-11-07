<!DOCTYPE html><html><head></head><body>
<h2>finder.sh script</h2>
<table><tr><th>
<p>echo "List User Accounts"</p>
<p>awk -F: '{print $1}' /etc/passwd | sort</p>
<p>echo "-------------------------------- Networks opening"</p>
<p>netstat -tulwnp</p>
<p>echo "--------------------------------- Local Groups Information"</p>
<p>cat /etc/group</p>
<p>echo "--------------------------------- services"</p>
<p>systemctl list-units --type=service</p>
<p>echo "--------------------------------- List Processes"</p>
<p>ps aux</p>
<p>echo "--------------------------------- List files:"</p>
<p>ls -la /tmp</p>
<p>ls -la /opt</p>
<p>echo "--------------------------------- List Update.custom"</p>
<p>systemctl list-units</p>
<p>echo "--------------------------------- CronJob"</p>
<p>crontab -l</p>
<p>echo "--------------------------------- suid"</p>
<p>find / -perm -4000</p>
<p>echo "--------------------------------- Malicious Commands"</p>
<p>cat ~/.bash_history</p>
</th></tr></table>







</body></html>