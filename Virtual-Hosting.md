Step 1: Open your LWS1 Sever;  
Step 2: Confirm your LWS1 Server has a IP using "ip addr" or "ifconfig";  
Step 3: Install Apache Web Services and allow it through the firewall:  
> **Command 1:** "yum install -y httpd";  
> **Command 2: **"firewall-cmd --permanent --add-port=80/tcp";  
> **Command 3:** "firewall-cmd --permanent --add-port=443/tcp";  
> **Command 4: **"firewall-cmd --reload";  
> **Command 5:** "systemctl start httpd";    
  
Step 4: Go to http://10.0.5.6 on your WRK1 or AD01 server;