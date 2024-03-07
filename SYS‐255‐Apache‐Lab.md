## Apache Lab:  
### Setting up  
First I used the nmtui command in order to change the IP of my network. I then changed the name using the same command. From there I confirmed I had an IP address and added it to the pointers section of my AD. After this had been completed I logged into my webserver using the "ssh connor@web01-connor" command and logging in as connor. Connor is a wheel user. Below is my **first deliverable:**  
![image](https://github.com/ConnorEast/Tech-Journal/assets/157134218/6092af8b-5f89-4ada-900c-9a0a3f66ffa6)  
![image](https://github.com/ConnorEast/Tech-Journal/assets/157134218/36c83cb5-b101-4fdf-b550-bfd28bf464f6)  

### Adding firewall ports.  
I used the command "firewall-cmd --zone=public --add-port=80/tcp --permanent" and "firewall-cmd --zone=public --add-port=443/tcp --permanent" in order to allow http and https through my device. I then used the "systemctl restart firewalld" and the "systemctl restart httpd" command in order to allow for my firewall and ports to be updated. Below is my **second deliverable.  **
![image](https://github.com/ConnorEast/Tech-Journal/assets/157134218/b123f371-40e6-4125-a543-49c37f196ab4)  
  
### Navigating to my webserver on web01.  
I returned to VSphere and logged into wks01. Then I went to google and typed into the address bar 10.0.5.10. This led me to the apache HTTP server test page. and recieved the following page for** deliverable 3: ** 
![image](https://github.com/ConnorEast/Tech-Journal/assets/157134218/4d2941d9-32a7-478d-a2a1-b82cc86413ad)  
  
### Removing the default page:   
I went to /etc/httpd/conf.d and deleted "Welcome.conf" Then I went to /var/www/html/ and created a document titled index.html.  Below is **Deliverable 4:**
![image](https://github.com/ConnorEast/Tech-Journal/assets/157134218/acec861a-57ca-4486-bbb2-b6d70e4655a0)  
![image](https://github.com/ConnorEast/Tech-Journal/assets/157134218/59c73a5a-b15b-4db6-aef3-8742a2135861)  
  
### PHP.  
  
I downloaded PHP and by using the "yum install php" command. I then went and reedited my index.html file with the following information:  
![image](https://github.com/ConnorEast/Tech-Journal/assets/157134218/14625bc4-c86e-4654-8cd0-5f9dc2edcb27)  
**Deliverable 5:  **
![image](https://github.com/ConnorEast/Tech-Journal/assets/157134218/8f7e6069-356c-44f1-a551-08a3bc57a2e5)


### Joining the Linux Domain!

I ran the "sudo yum install -y realmd samba samba-common oddjob oddjob-mkhomedir sssd" command on my web01 system. Then I used the "realm join --user=connor-adm@connor.local connor.local" command. This allowed me to log in as my administrative level account. Once it was connected, I used the "realm list" command to see what domain I had been configured too. below is an image of said command.
![image](https://github.com/ConnorEast/Tech-Journal/assets/157134218/ee9f388d-ee28-4c84-87ef-01bbaf2e8df5)
  
### Logging into an AD account:  
On my AD device I used the command "ssh alice@connor.local@web01-connor" Then I inserted the password associated with the alice account located in [week 7](https://github.com/ConnorEast/Tech-Journal/wiki/Server-Core---Remote-Administrator-Tools). From there I then checked her ID, name, and pwd as seen in ** Deliverable 6** below.  
![image](https://github.com/ConnorEast/Tech-Journal/assets/157134218/972299ff-2db2-4785-a55e-c9bda1a1b1d2)  
  
## Deliverable 7:  
![image](https://github.com/ConnorEast/Tech-Journal/assets/157134218/02ed789b-ae36-419d-9d01-a76af6ae1134)  
  
## Deliverable 8  & Deliverable 9






