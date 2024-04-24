Login to websrv-ceast using:  
_**Command --->**_ "ssh -l connorEast 192.168.201.64"  
Password is known.  
***
![image](https://github.com/ConnorEast/Tech-Journal/assets/157134218/c8cd6365-6add-4f7f-b183-7c9f29269f28)  
_**Command --->**_ "openssl req -new -newkey rsa:2048 -nodes -keyout key_name.key -out certificate_request_name.csr
-config config.txt"   
![image](https://github.com/ConnorEast/Tech-Journal/assets/157134218/d1503800-e466-4549-93e7-685adb03f431)    
Next go to Redacted.Redacted to Create a CA using the leahycenters CA server and use the specified CA Classified username and password.  
Username: **Redacted**  
Password: **Redacted**  
![image](https://github.com/ConnorEast/Tech-Journal/assets/157134218/ef3837c6-e229-41b8-bfea-dbf37a676874)  
Copy the contents of your CSR file and paste it as seen in the image below: From there click submit. See the image below for refrence.  
![image](https://github.com/ConnorEast/Tech-Journal/assets/157134218/12a2becb-f91f-4d88-a8ae-22f4161e3d65)  
Download the base 64 version, Copy and paste the file into a new crt file as seen in the image below.  
![image](https://github.com/ConnorEast/Tech-Journal/assets/157134218/d32eb927-fdf7-4c39-82c9-d0c77a748742)  
![image](https://github.com/ConnorEast/Tech-Journal/assets/157134218/efc4b200-d07f-4c23-9f4e-39d20ea7a413)  
## Error handling:  
--> If you get the error stating the "bind() to 0.0.0.0:80 failed (98: Address already in use)". Confirm that Apache is stopped and not online. Once its done use the systemctl restart nginx command and you should now be able to access your https: based website as seen below.
![image](https://github.com/ConnorEast/Tech-Journal/assets/157134218/a16d053e-faaf-4c8c-9663-af704fe936c5)


