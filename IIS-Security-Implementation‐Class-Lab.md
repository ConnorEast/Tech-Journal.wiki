## IIS Security Implementation-Class Lab  
### Enabling Logging  
Description: Logging is essentially when your system puts together a list of all of the actions that occur on a device or on a service run by said system. This is typically saved in a readible file so actions done on a machine can easily be found. In the case of IIS this can be found under the %SystemDrive%\inetpub\logs\LogFiles directory. Its main use is to improve the security of your system due to the fact security minded individuals can confirm what should and should not be available on their systems.
Screenshots:  
<img width="100%" alt="image" src="https://github.com/ConnorEast/Tech-Journal/assets/157134218/98fd0081-87f6-4dec-97f5-73c0c5a1b97f">  
<img width="100%" alt="image" src="https://github.com/ConnorEast/Tech-Journal/assets/157134218/55d755be-3a0d-43b6-9a7e-c42a44c74776">

  
### Disable Directory Browsing
Description: Directory browsing, shows all of the directories present for a server. This is bad because any individual can gain access to the list of all of the sites held under a specific address. This allows for hackers to gain information about your server which allows for multiple different forms of attacks. In the end just confirm this has been set to off.   
Screenshot:  
![image](https://github.com/ConnorEast/Tech-Journal/assets/157134218/198bffd4-1488-4f54-a87e-2fac8ed7b92b)

  
### TLS Cipher Suite Configuration
Description: This essentially works by allowing the server to use cyphers to create keys and encrypt information with said keys. This protects the servers confidentiality and integrity by decreasing the likelihood of tampering.  
Screenshot:  
![image](https://github.com/ConnorEast/Tech-Journal/assets/157134218/da1e1fd5-0538-4655-b838-0c133725a17b)

  
### Issue and Install an SSL certificate
Description: Using a mixture of steps from [this document](https://github.com/ConnorEast/Tech-Journal/wiki/Cert-Authority-Creation-Prep-and-Lab) as and [This document](https://cheapsslweb.com/resources/how-to-setup-a-self-signed-certificate-in-iis) create a CA cert and attach it to the website. The main purpose of the SSL certificate is to allow for HTTPS. HTTPS is a securer version of http.  
Screenshot:  
![image](https://github.com/ConnorEast/Tech-Journal/assets/157134218/1037eb40-ad89-474d-ac35-48c69fab0273)
