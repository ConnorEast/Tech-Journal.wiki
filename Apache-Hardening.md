## Apache Hardening  
To begin I went into the developer tools section of my apache site located at 10.0.17.15. I then clicked on the network tab in order to look for the Server type in my response header. Below is an image of said header  
  
![image](https://github.com/ConnorEast/Tech-Journal/assets/157134218/af13b608-a8f0-4675-8cdd-711a0a2500d3)   
  
As can bee seen in the image above my server is running on "Apache/2.4.37(rocky) OpenSSL1.1.1k". It is important to note that by exposing this, you are putting your servers at risk by letting potential hackers know what versions of an attack they should try in order to access your system.  
## Removing Server Signatures.  
On your Apache host you should go to your webservers configuration file and modify the httpd.conf file to house the following code.  
> ServerToken Prod.  
> ServerSignature Off.  
Here is an image showing the code of my XXXVVVMMMLAMMA.com site made in the previous class.  
![image](https://github.com/ConnorEast/Tech-Journal/assets/157134218/a304abd7-77c4-4bc3-bd91-eb262989dbb5)
  
Next you should restart apache by using the command _ "systemctl restart httpd" _. below is an image showing the server for my Connor.com site (XXXVVVMMMLAMMA.com) has been properly set up to no longer show the server information.   
![image](https://github.com/ConnorEast/Tech-Journal/assets/157134218/812afc76-9712-4736-8029-d52acfe0cf03)
  
## Disabling directory browser listing:  
Return to your apache server and go to the subroot of "/var/www/html" inside that folder I will create a directory called test. Inside that folder I touched a hi and a hello document. After doing that  I went to and edited the httpd.conf file and changed the Options section to none as seen below.  
![image](https://github.com/ConnorEast/Tech-Journal/assets/157134218/090a6679-5dd8-486c-a3af-baf2960a128c) 
Which gave me this error upon boot up.  
 
![image](https://github.com/ConnorEast/Tech-Journal/assets/157134218/66361454-44e8-4ae6-90f7-891ed8340d12)  

  
## Disable Trace HTTP Request  
Why should we remove the trace? If the trace is allowed it comes with the potentiality that a Cross Site Tracing attack may occur allowing hackers to steal cookie information. To begin lets install Telnet. You can install telnet by using the "yum -y install telnet" command.  
Testing telnet  
![image](https://github.com/ConnorEast/Tech-Journal/assets/157134218/7ec46693-459e-490c-8ce9-1b6aa73a347d)  
Telnet command + Scripting  

![image](https://github.com/ConnorEast/Tech-Journal/assets/157134218/ecf564a5-1c9b-416c-8bfc-391a2d266220)  

To put an end to traces do the following:  

![image](https://github.com/ConnorEast/Tech-Journal/assets/157134218/c63047b6-d87d-4dbb-9099-9be9f107c5c6)






