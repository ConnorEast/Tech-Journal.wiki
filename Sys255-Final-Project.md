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
<img width="100%" alt="image" src="https://github.com/ConnorEast/Tech-Journal/assets/157134218/00068783-328d-4116-a049-625829082ac3">  
   
## Setting up the group management policy:  
  
<img width="428" alt="image" src="https://github.com/ConnorEast/Tech-Journal/assets/157134218/66246360-fb56-4076-a7ce-5e35e96b3265">  








https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-server-2012-r2-and-2012/jj717267(v=ws.11)




