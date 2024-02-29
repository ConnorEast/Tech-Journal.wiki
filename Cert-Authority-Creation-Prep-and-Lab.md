## Section 1: Getting your Certificate Authority Prepped:  
**_Step 1:_** Take down the IP address of your CA --> _IPADDR: 10.0.17.45 _  
**_Step 2:_** Confirm SSHD is working by running the _"sudo systemctl status sshd command"_  
**_Step 3:_** Enable port 22 using the command _"sudo firewall-cmd --permanent --zone=public --add-port=22/tcp"_  
### Create the Authority.  
On your CA VM go to the directory labeled /etc/pki/CA and use the _"touch index.txt file"_ command. finally use the command echo 1000 > seial.  
### Creation of a private key  
to begin use the following command:  
>_“ openssl genrsa -des3 -out -private/cakey.pem”_  
  
If this command doesn't work it may be because you do not have a private folder in which to store cakey.pem; if this is the case use the mkdir command to create a "private folder". Using the openssl command generates an RSA private key. Said private key is then encrypted using -des3 and saved to the file named cakey.pem located in the private folder.
