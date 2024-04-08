### Machine Stats:  
| clone1 ---> 10.0.5.72/24 --> GW: 10.0.5.2 --> DNS: 10.0.5.5 |  
| clone2 ---> 10.0.5.71/24 --> GW: 10.0.5.2 --> DNS: 10.0.5.5 |  
| clone3 ---> 10.0.5.72/24 --> GW: 10.0.5.2 --> DNS: 10.0.5.5 |  
![image](https://github.com/ConnorEast/Tech-Journal/assets/157134218/6bfedac3-7911-4fb2-a73a-5140b609e20f)  
  

***


On each device use the command: "systemctl restart network", Then confirm each address has been properly allocated using the "ip addr" command. Once you have checked that; use the "ping -c 1 8.8.8.8 command to confirm connectivity."  
![image](https://github.com/ConnorEast/Tech-Journal/assets/157134218/c0afa5ee-17bd-455b-bc0b-d27b916756c1)
