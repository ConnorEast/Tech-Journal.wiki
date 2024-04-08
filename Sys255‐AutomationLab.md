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

## Deliverable 2:  


