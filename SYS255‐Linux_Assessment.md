###Linux Machine Steps:  
Step 1: Confirm your device is on the LAN and then log into blog01.  
**First Command:** "nmptui";   
  
![image](https://github.com/ConnorEast/Tech-Journal/assets/157134218/6fa6ae29-0120-403b-8d0a-0638de8daa29)  
Next set the name to blog01-connor and Hit OK.  
**Second Command:**"systemctl restart network";   
**Third Command:** "exit" + Relog into the system   
**Forth Command:** "ip addr"
use the command "ping -c 1 8.8.8.8" to confirm you are connected to the internet. 
  
  
### Active Directory Steps:
Go to the DNS manager of your Active Directory and create a lookup address pointer for your blog. Below is an image of that.  
![image](https://github.com/ConnorEast/Tech-Journal/assets/157134218/4f54dbbd-e905-4528-898d-55f3239905dc)  
Go to Reverse lookup zones and refresh to confirm your blog has been added to the list of address pointers.  
![image](https://github.com/ConnorEast/Tech-Journal/assets/157134218/06600207-6c30-45a5-ab04-821f4a707c2f)  
  
### linux blog device step 2:  
**Command 1:** --->  use the command if (centOS)" yum install sssd realmd oddjob-mkhomedir adcli samba-common samba-common-tools krb5-workstation openldap-clients policycoreutils-python"  
**Command 2:** ---> Use the command "realm join connor.local"
  
  
  
  
  
  
  
  
### Setting up Apache:  
- sudo yum install httpd  
- sudo firewall-cmd --zone=public --permanent --add-port 80/tcp  
- sudo firewall-cmd --zone=public --permanent --add-port 443/tcp  
- systemctl start httpd  
- systemctl enable httpd  
- systemctl status httpd  
- rm welcome.conf from /var/www/html/  
- create index.html  
### Secure SSH
- vi /etc/ssh/sshd_config  
- change PermitRootLogin parameter to "no"  
- service sshd restart  
https://github.com/joseph-thetford/Tech-Journal/wiki/Apache-Web-Server-and-Blog-Services-Setup