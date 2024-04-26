Device Name: w-assessment —-> Usage: Firewall —> IPADDR: 10.0.5.2  
Device Name: AD-assessment —> Usage: Active Directory —> IPADDR: 10.0.5.4  
Device Name: Clone2 —> Usage: Certificate Authority —> IPADDR: 10.0.5.71  
Device Name: Clone3 —> Usage: WebServer —-> IPADDR: 10.0.5.72  
Device Name: Wks-Assessment —> Usage: Workstation —> IPADDR: 10.0.5.100  

***
## Setting up the basics:  
First I added all of the servers to my DNS manager on My AD Server, This can be seen in the image below.  
![image](https://github.com/ConnorEast/Tech-Journal/assets/157134218/46128f8f-4a9c-491e-943b-5be757af08c5)  
  
Next I downloaded Apache and all of the subsidiaries I needed with the following command on Clone 3:  
> "yum install -y httpd mariadb-server php php-intl php-mbstring php-xml php-apcu php-curl php-mysqlnd"   
  
After That had completed I started and enabled httpd (webserver) and mariadb (database). I also opened firewall ports 80 (http) and 443(https) as seen in the following images.  
![image](https://github.com/ConnorEast/Tech-Journal/assets/157134218/37ad88c4-a909-4437-a280-3eb567c83967)  
![image](https://github.com/ConnorEast/Tech-Journal/assets/157134218/0d5a0069-9df1-49ae-8137-57ad214213ae)  
  
***

### Setting up Virtual Hosting:  
From there I then went to "var/www" and created 1 host folde3r with 4 sub folders. The host folder is labeled vhosts. The four subsequent folders are "sys255-ConnorEast.com","sys255-BenjaminPond.com","sys255-KerryAllen.com","sys255-MorganRees.com" as seen in the image below. I also created a html folder in each and an index.php document in each html folder.  
![image](https://github.com/ConnorEast/Tech-Journal/assets/157134218/5a619c3d-ec1c-49cd-856c-b5d7b017f94d)  
![image](https://github.com/ConnorEast/Tech-Journal/assets/157134218/f8c05076-921c-464a-b484-56588ed0abef)  
  
Next I went to "/etc/httpd/conf.d" and created a .conf file for each servername. In each of the .conf documents I inserted the following code:   
![image](https://github.com/ConnorEast/Tech-Journal/assets/157134218/ff4405ef-0ea5-4af4-a85c-01ecc5512a58)  

Following that I went to my AD server and added the following to "C:\Windows\System32\Drivers\etc\Hosts"  
![image](https://github.com/ConnorEast/Tech-Journal/assets/157134218/d6a236d6-87b9-4331-af3a-7a81c138fb27)  

Confirm all of your new pages are set as the owner being apache. I did this with the command "chown apache:apache sys255*.com.conf" && "chown apache:apache sys255*.com".  
  
### **Deliverable 1: Each individual php site:**  
![image](https://github.com/ConnorEast/Tech-Journal/assets/157134218/233e8619-42cd-45da-89f5-cabb498006e2)
![image](https://github.com/ConnorEast/Tech-Journal/assets/157134218/713440f2-b671-470a-81b2-ace1cde1f5f9)
![image](https://github.com/ConnorEast/Tech-Journal/assets/157134218/66920fea-dfb0-49ea-b59d-babdf75e255d)
![image](https://github.com/ConnorEast/Tech-Journal/assets/157134218/9dd51370-e8ae-4efb-b635-0e2a85b2ca40)


***
## Creating groups and site accessibility  
- User 1: Name: Samuel ---> Password: Test_AccOunt1 ---> Group ApUnneccessary  
- user 2: Name: Lilly ---> Password: Test_Acc0unt2 ---> Group: ApUnneccessary  
- User 3: Name: Sammy ---> Password: Test_Acc0unt3 ---> Group: ApUnneccessary  
<img width="600" alt="image" src="https://github.com/ConnorEast/Tech-Journal/assets/157134218/00068783-328d-4116-a049-625829082ac3">  
   
## Setting up the group management policy:  
  
<img width="600" alt="image" src="https://github.com/ConnorEast/Tech-Journal/assets/157134218/66246360-fb56-4076-a7ce-5e35e96b3265">  
- Connor East attempted to setup a group management policy regarding individuals abilities to access the apache site. This did not work and was ultimately scrapped from the project.


## Setting up a certificate authority for the web server:  
### On your CA device do the following:
_**step 1 --->**_ use the command "sudo yum -y install openssl";
_**step 2 --->**_ Create a folder named private in "/etc/pki/CA";  
_**step 3 --->**_ Inside the folder "/etc/pki/CA" use the command "echo 1000 > serial". This will create a document that can will be used to assign serial #’s to certs.  
_**step 4 --->**_ Use the command "openssl genrsa -des3 -out -private/cakey.pem":  
> If this command doesn't work it may be because you do not have a private folder in which to store cakey.pem; if this is the case use the mkdir command to create a "private folder". Using the openssl command generates an RSA private key. Said private key is then encrypted using -des3 and saved to the file named cakey.pem located in the private folder.  
![image](https://github.com/ConnorEast/Tech-Journal/assets/157134218/13a9302f-9427-4598-b918-8715b55c1f5e)  
    
_**step 5 --->**_ Use the command "Openssl req -new -x509 -days 365 -key private/cakey.pem -out cacert.pem"  
> This command uses the Openssl command to create a new/process certificates. The -new stands for new document. -x509 stands for the specified input needed to view documentation, it should be open for 365 days and should be saved to cacert.pem in connection with cakey.pem.  
  
![image](https://github.com/ConnorEast/Tech-Journal/assets/157134218/4fe39553-22a8-45fa-b667-601ed0965c93)  
  
### On your Websrv do the following:  
_**Step 1 --->**_ Use the command “openssl req -newkey rsa:2048 -keyout websrv.key -out websrv.csr”:   
>This command uses openssl to request a newkey using rsa:2048 for encryption for our websrv.key file. This file should then be saved to a new document called websrv.csr. Once this command has been run you will have to insert the information relevant to the previous cacert.pem file we created.  
  
![image](https://github.com/ConnorEast/Tech-Journal/assets/157134218/62e6893e-a84a-42a7-ad55-29a42e40973f)  
Step 2: Trasfer the websrv.csr file to your CA cert using the following command: "scp websrv.crs root@10.0.5.71:~"  
![image](https://github.com/ConnorEast/Tech-Journal/assets/157134218/18d45c6f-63c5-49dd-ad6b-83ce172aadc4)  
  
### On your CA server do the following:  
_**Step 1 --->**_ Transfer the .csr file to your CA folder using "mv ~/websrv.csr /etc/pki/CA"  
_**Step 2 --->**_ Use the command "openssl ca -out websrv.crt -infiles websrv.csr". *If it gives you an error; confirm you have made a index.txt file.
![image](https://github.com/ConnorEast/Tech-Journal/assets/157134218/f2848233-76f8-4e95-b0e8-ea913a130926)  
_**Step 3 --->**_ Transfer the outputted file back to the apache web server/:  
![image](https://github.com/ConnorEast/Tech-Journal/assets/157134218/199494ca-9763-480b-84bc-1c2e0171d384)  

### On the webserver do the following:  
_**Step 1: --->**_ Transfer the certificate and private key to the respective locations of"/etc/pki/tls/certs" && "/etc/pki/tls/private" as seen in the image below. Then set them to be owned by apache.  
![image](https://github.com/ConnorEast/Tech-Journal/assets/157134218/7b8e906b-bf8a-4b0b-87e4-3e30c313e7ff)  
_**Step 2: --->**_ Install the ssl daemon for apache with the command "yum -y install mod_ssl".  
_**Step 3: --->**_ next use the command "vi /etc/httpd/conf.d/ssl.conf" and locate the SSLCertificationFile and SSLCertificateKeyPath locations. Replace the information as seen in the image below.  
![image](https://github.com/ConnorEast/Tech-Journal/assets/157134218/9d14e90b-0dc5-494f-8865-e0901ba2d1f4)  
_**Step 4: --->**_ reload httpd after allowing 443 through the linux ports.  
_**Step 5: --->**_ Go back through all of your ".conf" files and add the following.  
![image](https://github.com/ConnorEast/Tech-Journal/assets/157134218/55a636d7-3204-4247-a624-e83e4a7c4281)  
_**Step 6: --->**_ Confirm this has worked by testing your site from your windows server as seen below.  
![image](https://github.com/ConnorEast/Tech-Journal/assets/157134218/67b8d365-d471-4014-a8a7-cc8ff80cd1b5)  
![image](https://github.com/ConnorEast/Tech-Journal/assets/157134218/2feb1883-0014-4857-8a2f-f99e054cc3f7)  

***
 [Connors Website Code](https://github.com/ConnorEast/Tech-Journal/wiki/sys255Final%E2%80%90Web-Page-Code) 

 
## CA-CERT ISSUE // Server Reset mess:  
---> https://docs.aws.amazon.com/linux/al2023/ug/disable-option-selinux.html




 






