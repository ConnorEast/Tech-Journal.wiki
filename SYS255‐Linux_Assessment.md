## General Setup:  
### Linux Machine Steps:  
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
  
  
  
  
  
  
  
## installing lamp (Linux, Apache, MySQL, php)  
### Setting up Apache:  
**Command 1:** ---> yum -y install httpd  
> This installs Apache. If asked for a yes it will automatically confirm.  
  
**Command 2:** ---> firewall-cmd --zone=public --permanent --add-port 80/tcp  
**Command 3:** ---> firewall-cmd --zone=public --permanent --add-port 443/tcp   
> Commands 2/3 allow for port 80 (http) and port 443(https) through the firewall. This will allow our server to show up.  
  ![image](https://github.com/ConnorEast/Tech-Journal/assets/157134218/2517b351-19ab-4d42-8aa8-3b86afed9154)  

**Command 4:** ---> "systemctl start httpd" do the same with enable and status  
**Command 5:** ---> create index.html  
**Command 6:** ---> firewall-cmd --reload  
![image](https://github.com/ConnorEast/Tech-Journal/assets/157134218/d293425d-7275-4129-a71a-20d4d9621eae)  

###PHP Setup.  
**Command 1:** ---> yum install -y php php-mysql  
**Command 2:** ---> systemctl restart httpd  

### Setting up MySql:  
**Command 1:** ---> yum -y install mariadb-server    
**Command 2:** ---> systemctl start mariadb   
**Command 3:** ---> systemctl enable mariadb.service   
**Command 4:** ---> mysql_secure_installation  
Once installation has completed, use the command "mysql -u root -p". This allows you to log into mysql as user root with the password you are about to type    
**Command 5:** ---> "CREATE DATABASE example_database"  
**Command 6:** ---> GRANT ALL ON exampe_database .* TO 'connor'@'localhost' IDENTIFIED BY 'helloworld' WITH GRANT OPTIONS  
**Command 7:** ---> FLUSH PRIVILEGES  
![image](https://github.com/ConnorEast/Tech-Journal/assets/157134218/c1fa78f3-3803-48a3-b8cc-aa91b0adf5f0)  
  
## Installing WordPress:
**Command 1:** ---> yum install php-gd  
**Command 2:** ---> systemctl restart httpd  
**Command 3:** ---> wget http://wordpress.org/latest.tar.gz  
**Command 4:** ---> tar xzvf latest.tar.gz  
**Command 5:** ---> sudo rsync -avP ~/wordpress/ /var/www/html/  
**Command 6:** ---> mkdir /var/www/html/wp-content/uploads  
**Command 7:** ---> sudo chown -R apache:apache /var/www/html/*  
  
## Setting up Wordpress:
**Command 1:** ---> cd /var/www/html  
**Command 2:** ---> cp wp-config-sample.php wp-config.php  
**Command 3:** ---> vi wp-config.php  
> Change the DB_Name, DB_USER, and DB_Password to the db name and user you created when setting-up mysql.  
![image](https://github.com/ConnorEast/Tech-Journal/assets/157134218/e1e3209b-f4e0-4147-8c34-236a23808465)

**Command 4:** ---> system restart httpd  
![image](https://github.com/ConnorEast/Tech-Journal/assets/157134218/a2faf5ce-3b00-4986-bf12-f622e56e95e5)




***Deliverables:  
**Deliverable 1:  
> Provide a screenshot of a successful SSH session from a Windows system to blog01 showing Login as a named user (not root), your elevation to root, and attempts to ping google.com, ad and fw  
![image](https://github.com/ConnorEast/Tech-Journal/assets/157134218/0642ca23-0721-4dc0-93ae-feb3b05cbbc6)  
  
**Deliverable 2:  
> Provide a screenshot of a successful SSH session from a Windows System to blog01 showing a nslookup for following addresses: 10.0.5.2, 10.0.5.6, and champlain.edu.  
![image](https://github.com/ConnorEast/Tech-Journal/assets/157134218/0ed5833d-35c6-4cdf-be04-ce434da0eeca)  
  
**Deliverable 3:  
> Provide a screenshot of your SSH session from a Windows System to blog01 showing the yourname-adm AD account login after joining it to your AD domain, its home directory creation, and the id command.  
![image](https://github.com/ConnorEast/Tech-Journal/assets/157134218/546bcf57-78c1-42f5-8d87-6074ed364933)  
  
**Deliverable 4:
>Provide a screenshot showing a browsing session from wks01 using your AD-adm account to your blog01’s home page (browse by hostname). Your blog home page should have a blog entry with your name prominently displayed, and include the original URL of the chosen blog solution. Meme’s are always appreciated.
![image](https://github.com/ConnorEast/Tech-Journal/assets/157134218/fcac6152-c570-42b1-97aa-64833fe6efb7)



