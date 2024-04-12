## Introduction_to_powershell  
Step 1: ---> Open Powershell by clicking the magnifying glass icon in the bottom right hand corner. Then type "powershell" and hit enter. This should open a box as shown in the image below.  
![image](https://github.com/ConnorEast/Tech-Journal/assets/157134218/0c8d4a0f-c06d-41f9-a4f6-0b3158be5d80)
  

***
  
## Setting An Alis  
An Alias is essentially a named convention that has been added to the system by using a conglomeration of different command inputs. For instance, you could make a command called getIP and set it equal to the grep results of the ipconfig command. To begin we will use the following command.  
> Set-Alias -name ifconfig -value ipconfig  
  
The command above creates an alias with the name of ifconfig. ifconfig is then set to the function of ipconfig. ipconfig as a command shows you your devices IP configurations. That means that if you type in ifconfig into powershell it will now print out the network information related to your device. See below for an example in practice.  
![image](https://github.com/ConnorEast/Tech-Journal/assets/157134218/05ba7230-e1fb-474b-8aef-e13791982c26)
  
### Deliverable 1:  
![image](https://github.com/ConnorEast/Tech-Journal/assets/157134218/d949ecb8-0712-440f-98a0-8d0631147ac5)  
![image](https://github.com/ConnorEast/Tech-Journal/assets/157134218/2d7fd9f4-4cd4-4876-b696-ae6cb65ea65d)  

***  
  
## Creating a Powershell Profile.  
**Step 1:** ---> Check your profile location using "$profile"  
**Step 2:** ---> Check if there are any items in your profile with the command "test-path $profile"   
**Step 3:** ---> If the last step returned false create an item as follows: "New-Item -Path $profile -Type File -force"  
![image](https://github.com/ConnorEast/Tech-Journal/assets/157134218/c9d5e9f4-bcec-4f7a-b7bb-a6a21d63a71f)  
**Step 4:** ---> Edit your profile using the command: "ise $profile".  
**Step 5:** ---> add commands into your document as seen below and save using the hard-disk icon  
![image](https://github.com/ConnorEast/Tech-Journal/assets/157134218/292aad4e-a3a0-436b-9a80-f89bf280f774)

***

### Deliverable 2: Create a user, test password reset:  
![image](https://github.com/ConnorEast/Tech-Journal/assets/157134218/396a5966-e922-46a3-9944-8bfb033bf4a7)
![image](https://github.com/ConnorEast/Tech-Journal/assets/157134218/548c3c1c-1352-4d28-ab75-784d51c2c138)

### Deliverable 3: Self Made Functions:
![image](https://github.com/ConnorEast/Tech-Journal/assets/157134218/aeee1f1b-87e0-4d6f-bd3a-b781df797eaf)

***
  
### Create a script using a "for loop" of your choosing
![image](https://github.com/ConnorEast/Tech-Journal/assets/157134218/f6eb1ff9-1368-4ba4-951f-eb7f6668e8cd)  
![image](https://github.com/ConnorEast/Tech-Journal/assets/157134218/04fe2401-536d-4c86-accc-aebedca51c7c)  
![image](https://github.com/ConnorEast/Tech-Journal/assets/157134218/ff1cb721-742b-4dea-9b0e-49b4f4523ead)









