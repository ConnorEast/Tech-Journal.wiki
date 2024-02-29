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
  
### CA Certificate Steps:  
> “Openssl req -new -x509 -days 365 -key private/cakey.pem -out cacert.pem”  
  
This command uses the Openssl command to create a new/process certificates. The -new stands for new document. -x509 stands for the specified input needed to view documentation, it should be open for 365 days and should be saved to cacert.pem in connection with cakey.pem.  
![image](https://github.com/ConnorEast/Tech-Journal/assets/157134218/880cbc58-8707-437e-8b4e-11ba20bcd3ef)  
  
### Creating the Certificate Request on your Web Server:
Step 1: On your Web Server use the command _**“openssl req -newkey rsa:2048 -keyout websrv.key -out websrv.csr”**_ ------ This command uses openssl to request a newkey using rsa:2048 for encryption for our websrv.key file. This file should then be saved to a new document called websrv.csr. Once this command has been run you will have to insert the information relevant to the previous cacert.pem file we created.  
![image](https://github.com/ConnorEast/Tech-Journal/assets/157134218/93d4c849-0857-48b4-9111-133cd3876cd2)  
Step 2: The command for this section was _**“scp websrv.crs root@10.0.17.45:~”**_. This command loosely translates to “Securely transfer file name websrv.crs to the user root located on the home directory of the device with IP 10.0.17.45”. The third image shows the completion of the websrv transfer.  
  
### Signing the Certificate:  
![image](https://github.com/ConnorEast/Tech-Journal/assets/157134218/17df0318-bff4-48b8-9a59-42ec070d92c3)
  
The command for signing the certificate is “openssl ca -out websrv.crt -infiles websrv.csr” this essentially states that openssl should sign the websrv.crt with the file named websrv.csr  

![image](https://github.com/ConnorEast/Tech-Journal/assets/157134218/90dba6fc-faf4-4222-9824-2e453d1f8568)  

The command above is “scp websrv.crt root@10.0.17.15:~”. This loosely translated to “securly copy file websrv.crt to the home folder of user root on IP address 10.0.17.15”

