## Machine Stats:  
| clone1 ---> 10.0.5.70/24 --> GW: 10.0.5.2 --> DNS: 10.0.5.5 |  
| clone2 ---> 10.0.5.71/24 --> GW: 10.0.5.2 --> DNS: 10.0.5.5 |  
| clone3 ---> 10.0.5.72/24 --> GW: 10.0.5.2 --> DNS: 10.0.5.5 |  
![image](https://github.com/ConnorEast/Tech-Journal/assets/157134218/6bfedac3-7911-4fb2-a73a-5140b609e20f)  
  

***

## Device Setup
after using the "nmtui" do the following. On each device use the command: "systemctl restart network", Then confirm each address has been properly allocated using the "ip addr" command. Once you have checked that; use the "ping -c 1 8.8.8.8 command to confirm connectivity."  
![image](https://github.com/ConnorEast/Tech-Journal/assets/157134218/c0afa5ee-17bd-455b-bc0b-d27b916756c1)  
Once that has been done. Go to your AD System and attempt to SSH into each of them. This can be done with the following commands:   
>"ssh connor@10.0.5.70"  
>"ssh connor@10.0.5.71"  
>"ssh connor@10.0.5.72"  
  
Below are images associated with the commands above:
![image](https://github.com/ConnorEast/Tech-Journal/assets/157134218/6866dcfd-71bf-4946-aa4d-0f1dee7b1c24)   
![image](https://github.com/ConnorEast/Tech-Journal/assets/157134218/ff66bf4c-a000-4336-91ec-4e2377bfe7f5)  
![image](https://github.com/ConnorEast/Tech-Journal/assets/157134218/9bff5a1f-b27b-4466-be79-4de17899a8f4)  
  
## Deliverable 1:
![image](https://github.com/ConnorEast/Tech-Journal/assets/157134218/627571db-1b99-443c-85fb-4dfc04fe3b69)  
![image](https://github.com/ConnorEast/Tech-Journal/assets/157134218/3789f8c9-e417-4251-9f34-27a541b38851)  
![image](https://github.com/ConnorEast/Tech-Journal/assets/157134218/1f2df55d-bd43-4424-b084-f7ba5c82fa4b)  

  
***
  
## Daemon Downloads + RSA Keys:  
On each server you should use the following two Commands on Server 1:  
> sudo yum -y install epel-release  
> sudo yum -y install pssh    
  
To make the RSA key do the following:
Step 1 ---> Create the directory of "\home\connor\.ssh\"
Step 2 ---> use the command "ssh-keygen"
Step 3 ---> Choose a password: HelloW0rdle  
![image](https://github.com/ConnorEast/Tech-Journal/assets/157134218/78247b32-9188-4e71-82d2-d9edfeb0ff7b)  
Step 4 ---> Go to the directory location "/home/connor/.ssh" and use the "ls-l" command.  
Step 5 ---> Use the command "ssh-copy-id connor@10.0.5.71 -f"  
![image](https://github.com/ConnorEast/Tech-Journal/assets/157134218/26dac0a2-d2a6-413b-bea7-70cc89002c9c)  
Step 6 ---> Go to Clone 2 and use the command "cd .ssh/"  
Step 7 ---? use the ls command to confirm the file transfer and cat out its contents with "cat authorized_keys"  
![image](https://github.com/ConnorEast/Tech-Journal/assets/157134218/fc23971f-aaaa-4341-a535-2cd1645dcd49)
  
***
Note: I originally accidentally did the previous content as root and as such everthing broke. I fixed this by going back to my root account and using "chown connor:connor /home/connor/.ssh" and "chown connor:connor /home/connor/.ssh/*"  
***

## Deliverable 2: SSH RSA Key loggin:  
![image](https://github.com/ConnorEast/Tech-Journal/assets/157134218/70b316eb-e818-460a-9aff-88167c495fa6)  

***
## Setting up an ssh agent time limit.  
The following code will make login into systems easier as they won't require the password to be inserted every time. For this demonstration we will set the timer to an hour long.   
Step 1 ---> Use the command "eval `ssh-agent`"  
Step 2 ---> use the command "ssh-add -t 1h"  
Step 3 ---> Insert the password associated with the id_rsa file made previously.  
![image](https://github.com/ConnorEast/Tech-Journal/assets/157134218/554fa53e-62b9-492c-be87-ae8574f3f7ea)  
  
### Deliverable 3: Password-less Login:  
![image](https://github.com/ConnorEast/Tech-Journal/assets/157134218/f48b5d45-34ec-4a3b-b05d-c019a5815084)  
  

***
## Setting up Password-less sudo for wheel.  
Step 1 ---> Use the sudo command to gain root privilege's.  
Step 2 ---> use the command "vi /etc/sudoers"  
Step 3 ---> Located the section that states "Allow all people in group wheel to run all commands". Beneath that says "/wheel ALL=(ALL) ALL". Change that to "/wheel ALL=(ALL) NOPASSWD: ALL".  
Step 4 ---> Save the file. Log out of root and log back in to confirm.  

### Deliverable 4: 
![image](https://github.com/ConnorEast/Tech-Journal/assets/157134218/46e5bf94-4aea-47a8-a947-48cdd60d376c)
![image](https://github.com/ConnorEast/Tech-Journal/assets/157134218/7b24099d-13f1-4468-bc6b-9ad6d438eb01)


***

  
## Setting up PSSH  
To craft a pssh command you must first create a hosts file. I created my hosts file @ /home/connor/.ssh and I touched a file named hosts. Inside this file I inserted the following information:  
![image](https://github.com/ConnorEast/Tech-Journal/assets/157134218/e232420c-ae97-4643-95be-422bd125ef9a)  

***

### Deliverable 5:  
![image](https://github.com/ConnorEast/Tech-Journal/assets/157134218/812d574c-0740-41b8-9386-a0e6dd352e4a)  
![image](https://github.com/ConnorEast/Tech-Journal/assets/157134218/4c7fdc28-3348-462c-9cbb-a2c0de5dc573)  
![image](https://github.com/ConnorEast/Tech-Journal/assets/157134218/c04ab728-0c8b-4ee6-b317-221e63efc0b5)   
![image](https://github.com/ConnorEast/Tech-Journal/assets/157134218/46470a06-e694-45d2-bfbd-e9419d84c5f4)  

***

### Deliverable 6: Ping and Pong
![image](https://github.com/ConnorEast/Tech-Journal/assets/157134218/fbe789de-8f68-4000-913c-5864d1858101)

***

### Deliverable 7: Ansible root cat /etc/shadow
![image](https://github.com/ConnorEast/Tech-Journal/assets/157134218/200ec79d-d43e-4173-9ef3-a50ce9a1d098)  

***

### Deliverable 8: Using Ansible Add arbitrary port 266 to Clone2/3.
![image](https://github.com/ConnorEast/Tech-Journal/assets/157134218/924b1227-0489-4254-814a-97729ce76a2d)  
![image](https://github.com/ConnorEast/Tech-Journal/assets/157134218/07d30bab-bd9c-4230-a3ab-a92d9e0f9cdb)
 
***
 
### Deliverable 9: Using Ansible, Curl Clone2 and Clone3's index page.

  


