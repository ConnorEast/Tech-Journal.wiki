
![image](https://github.com/user-attachments/assets/6d1ef732-f850-49d7-898b-ba0ab65c4709)

Assignment Specificaltions:  
-- Configure IP addressing/gateways on all PC's.  
-- Configure PAT on CC Border Router so that both subnet PC's can ping the BT server.  
-- demonstrate that NAT is working by showing ip nat translation table.    
-- Configure Static NAT on Border Router so that BT Server can access the Ireland Pub Web Server  
-- Web Server is assigned a 192.168.7.0/24 address use Nat to set it to a 219.93.144.0 address for external use.  

***




## Lab 1 Deliverable:  
![proof](https://github.com/user-attachments/assets/6cf03478-d366-4834-b9ce-a22e82266cea)  


## Lab 2 Deliverable:  
![proof2](https://github.com/user-attachments/assets/aaa1a380-5b96-4471-a4ee-be23367fdee4)  
  

## Lab 3:  
Routers were preconfigured. Devices needed to have IP's assigned to them.
![image](https://github.com/user-attachments/assets/25860055-9814-483f-a445-b696aa3503fe)  
Step 2: Configure PAT.

Major Commands:  
> ---> "ip route 30.0.0.0 255.0.0.0 20.0.0.1" _Allows for internal networs to access an external 20.0.0.1 address_  
> ---> "access-list 1 permit 192.168.0.0 0.0.0.255" _This command allows for internal networks to access the external test pool_  
> ---> "ip nat inside source list 1 interface fastethernet0/1 overload"  
> ---> "sh ip nat stat"  
> ---> "show ip nat translations"  
> ---> "show access-lists"  
> ---> "ip nat inside source static 192.168.7.6 219.93.144.15"  

### Deliverables:  
![image](https://github.com/user-attachments/assets/363807c2-0bfe-4401-a2bf-f80abecf4e2a)

