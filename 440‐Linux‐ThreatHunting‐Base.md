<!DOCTYPE html><html><head></head><body>
<h2>finder.sh script</h2>
<table><tr><th>
<pre>
echo "List User Accounts"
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
cat ~/.bash_history
</pre>
</th></tr></table>







</body></html>