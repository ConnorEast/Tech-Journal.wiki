To begin: I opened fs01-SYS-255-01-connor.east and created a new password for my local admin. Following that I was shown to a terminal prompt. The first command I did on this page was _"sconfig"_  
sconfig opened up a "Server configuration" prompt. This prompt consisted of 15 lines. First I chose number #8 "network settings" and "index 1". This brought up the network adapter settings section where I proceeded to attach the static network address, subnet address, gateway, and DNS server as seen below  
![image](https://github.com/ConnorEast/Tech-Journal/assets/157134218/5dffc541-3c4a-4967-b18d-b194c6855331)  
After I had set up the neccessary components I then pressed "4" return to main menu where I choose #2 "Computer name" and set it to FS01-connor. once the name had been implemented I restarted the device.  
![image](https://github.com/ConnorEast/Tech-Journal/assets/157134218/f377af5f-a671-4886-868a-24d242ea42e4)
After relogging into my admin profile I used the _"sconfig"_ command again where I chose option 1 "Domain/Workgroup"...   
This section took me an hour because I did not change my Wan to LAN. After figuring out this error I set my FS to Lan and pinged 10.0.5.5. Below is an image of said ping  
![image](https://github.com/ConnorEast/Tech-Journal/assets/157134218/9d264aa1-bb62-47ef-91ab-1aecb9c94084)  
  
Back to the topic on hand, I joined connor.local and reset my device.  
![image](https://github.com/ConnorEast/Tech-Journal/assets/157134218/508abc44-fa40-4e34-8c38-49127ebe1f58)  
From there I then signed on under a second account I made when trying to figure out what was wrong with my system.  Only to realize I needed to quit and log in as admin to do deliverable 1.
![image](https://github.com/ConnorEast/Tech-Journal/assets/157134218/60f022fc-8b04-4a82-a536-3fed08447324)

## **Deliverable 1: **  
![image](https://github.com/ConnorEast/Tech-Journal/assets/157134218/c800fefa-14da-4da2-8f0f-5d2921b20229)
    
  
  
Next I went to my AD device and went to its add roles and features wizard. On the Features page I went to the drop down for "Remote Server Administration Tools (4 of 26)" Then I located the "File Services Tools" and selected the radio box labeled "File Server Resource Manager Tools". I the clicked next until I could install said feature.  
![image](https://github.com/ConnorEast/Tech-Journal/assets/157134218/3922cb74-58d1-4853-87ae-36447c8a9921)

Next I returned to the server manager and right clicked on "All Servers", this gave me the choice to "Add Servers". I clicked "Add Servers" and in the name section I types fs and hit find now. This brought up "FS01-connor". I double clicked on my file server and hit ok.  
![image](https://github.com/ConnorEast/Tech-Journal/assets/157134218/2e6466e3-48b8-489b-b536-c1664f19961c)
  
## **Deliverable 2**  
![image](https://github.com/ConnorEast/Tech-Journal/assets/157134218/bdf638bc-c596-45c6-b4bf-c2da9b0a9ce5)
  
The next thing we needed to do was to add a new Organizational unit structure named SYS-255 with three seperate organizational units. These units being "Computers", "Users", and "Groups" respectively. In the groups OU I created a global security group names Sales-Users. In the Users Section I created two accounts "Alice" and "Bob"   
> Username: Alice ----> Password: Pepp3ron1-P1zza  
>Username: Bob ----> Password: Santa-A1nt-R3al  
  
![image](https://github.com/ConnorEast/Tech-Journal/assets/157134218/b1f982ec-ad56-4029-91a4-c2d343b06e98)  
  
I then added Alice to the Sales-Users Group   
![image](https://github.com/ConnorEast/Tech-Journal/assets/157134218/3174ede6-9ec7-4412-b5ec-3278656aa9b9)
  
Next I went back to the Server manager and Right clicked on FS01. From the drop down I selected "Add Roles and Features" I then pressed Next until I reached the Server Roles section. In this section I located the "File and Storage Services" dropdown and selected ""File Server" and "File Server Resource Manager". This can be seen in the image below.

![image](https://github.com/ConnorEast/Tech-Journal/assets/157134218/5f33fe36-65da-49de-803b-dd452da97d75)  

I then opened the firewall for managing the file server with the command _**"netsh advfirewall firewall set rule group=”Remote File Server Resource Manager Management” new enable=yes"**_  
![image](https://github.com/ConnorEast/Tech-Journal/assets/157134218/989bf3a1-7019-4582-a7a2-2e827406f2c5)  

Next I went to my AD's server manager. Clicked on the folder icon at the bottom. This took me to the "File and Storage Services > Servers" I then right clicked on FS01 and clicked on the File Server Resource Manager  
## **_Deliverable 3_**  
![image](https://github.com/ConnorEast/Tech-Journal/assets/157134218/c8951b01-0fa2-49a8-b9d9-11329f1e5296)

  
The next Step was to go to "Shares" and right click on the shares page and choose "New Share..." Select from the file share profile "SMB share - quick" and click next. On the next page select FS01-connor.  
![image](https://github.com/ConnorEast/Tech-Journal/assets/157134218/ce78b10f-2a00-4bfb-baaa-86910d2f29fe)
  
On the Share name Page, label your share "Sales", and note down the Local and Remote Paths Associated:  
![image](https://github.com/ConnorEast/Tech-Journal/assets/157134218/87c922dd-f8fa-4fa3-8a80-cab370112a37)
  
Click Next until you can press create.
![image](https://github.com/ConnorEast/Tech-Journal/assets/157134218/0b751a14-4b86-4b5c-8d9d-427410687d26)  
  
On the "Server Manager > File and Storage Services > Shares" Page right click on "sales" and choose properties. From there, click the permissions box and the box labeled "Customize Permissions". On this page click on the Share button and remove "Allow | Everyone | Full control". Once the group has been removed click "Add". A new popup box should appear. First click "select a princible" and in the "enter the object name to select" box type in your sales-users group. Next hit ok. On the main page confirm the type is set to "Allow" and that they have full control over the permissions.  
![image](https://github.com/ConnorEast/Tech-Journal/assets/157134218/f0135539-8eea-4197-9d62-ce5913062708)  
  
  
## **Deliverable 4: Alice and Bob**  
![image](https://github.com/ConnorEast/Tech-Journal/assets/157134218/5ecc02fd-ec45-4bd7-bcf1-66243164c847)
![image](https://github.com/ConnorEast/Tech-Journal/assets/157134218/38ee6d5d-a69b-4965-8b9e-49a7a88302f0)


## ** Deliverable 5**.
https://github.com/ConnorEast/Tech-Journal/wiki/Tech-Journal,-Class-7 


