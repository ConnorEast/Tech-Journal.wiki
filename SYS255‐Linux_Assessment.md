### Linux Machine Steps:  
First Command "nmptui";  
![image](https://github.com/ConnorEast/Tech-Journal/assets/157134218/6fa6ae29-0120-403b-8d0a-0638de8daa29)  
Next set the name to blog01-connor and Hit OK. 
Second Command:"systemctl restart network";  
Next use the "exit" command and relog in.  
Use the "ifconfig" command to confirm if your IP has been set.  
use the command "ping -c 1 8.8.8.8" to confirm you are connected to the internet.
  
  
### Active Directory Steps:
Go to the DNS manager of your Active Directory and create a lookup address pointer for your blog. Below is an image of that.  
![image](https://github.com/ConnorEast/Tech-Journal/assets/157134218/4f54dbbd-e905-4528-898d-55f3239905dc)  
Go to Reverse lookup zones and refresh to confirm your blog has been added to the list of address pointers.  
![image](https://github.com/ConnorEast/Tech-Journal/assets/157134218/06600207-6c30-45a5-ab04-821f4a707c2f)  
  
### linux blog device step 2:
Use the command "yum install sssd realmd oddjob oddjob-mkhomedir adcli samba-common samba-common-tools krb5-workstation openldap-clients policycoreutils-python"
