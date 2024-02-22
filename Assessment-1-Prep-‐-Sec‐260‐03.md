## Setting up Apache.  
To begin, click this [link](https://drive.google.com/file/d/1FLSQj22jqsMnwf4EQNpj_3Np4TegVnle/view) to download CEnt0s7_minimal_Base.ova. Next open VMware, navigate to the .ova file and open it. Rename the VM name by adding -web at the end of the directory.  
in the terminal run the following code strings:  
> dhclient _ (This is needed in order to request an IP) _  
> ip addr  _ (This is to confirm your IP) _
> ping -c1 google.com _ (This confirms your server recognizes the IP) _  
> yum install -y httpd _ (This downloads apache) _  
> firewall-cmd --permanent -add-port=80/tcp _ (This permanently opens port 80 for access) _  
> firewall-cmd --reload  
> firewall-cmd --query-port=80/tcp _ (This command tests to confirm port 80 is online) _  
> systemctl start httpd _ (This command forces your system to start apache.) _    
  

On your main device go to the ip address specified in command 2.