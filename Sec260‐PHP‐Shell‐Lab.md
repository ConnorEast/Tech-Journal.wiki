### Testing the machine:  
Using the ISO provided in the lab I navigated to "var/www/html". I then deleted index.html and replaced it with index.php. Next I used the command "$name = $_GET["name"]". This means to set the variable of name to the value of name when applied to the server url. Below you can see the code as well as the site.  
![image](https://github.com/ConnorEast/Tech-Journal/assets/157134218/2196cdd7-9527-461b-bd92-d73e3cfd7c5c)  
![image](https://github.com/ConnorEast/Tech-Journal/assets/157134218/444d9337-2f7a-4182-b45f-d33ffb37ec48)  
![image](https://github.com/ConnorEast/Tech-Journal/assets/157134218/1dd894e2-5516-4147-b433-f19a03692562)    
  
***
  
## Setting up the system variable:  
For this section I simply added in the command "system($name)" to the end of the document. This forced the system to print out any information that would be found by the internal system if said command were to be run. The two examples below are "whoami" and "IP ADDR" and their respective outputs  
![image](https://github.com/ConnorEast/Tech-Journal/assets/157134218/a58d8f68-abac-4f34-8d00-0a20b4b32f37)  
![image](https://github.com/ConnorEast/Tech-Journal/assets/157134218/fb7a4163-33ed-4cfd-b311-595742b4196f)  
![image](https://github.com/ConnorEast/Tech-Journal/assets/157134218/bbb4bc3f-16d7-4f2f-9f31-251628c34ad3)  
  
  
***

## Attacking my system:
For this section I created a new PHP document which prints out the output of the systemwide command. Below is an image, similar to section two, that features the whoami command. Following that we have access to the passwords account. You can do this by simply inserting the "cat /etc/passwd" command into the terminal.
![image](https://github.com/ConnorEast/Tech-Journal/assets/157134218/8bc0099f-d87d-4d34-80db-6ab989645673)  
![image](https://github.com/ConnorEast/Tech-Journal/assets/157134218/f66464e2-0ca8-42dd-be47-5fc9e30c8b09)  
![image](https://github.com/ConnorEast/Tech-Journal/assets/157134218/ae684d53-d2f0-4c7a-9374-9a574e5cfe99)


***

## Other System Commands:  
![image](https://github.com/ConnorEast/Tech-Journal/assets/157134218/4bb5d697-da1d-47ff-bbd3-4b9fba903b49)   
![image](https://github.com/ConnorEast/Tech-Journal/assets/157134218/6e03d7f1-4332-47da-94b7-44a75052cbfb)  
![image](https://github.com/ConnorEast/Tech-Journal/assets/157134218/88a7a7c9-3a06-42e3-8497-fb62c9e9edae)  



***
  
  
## Building a PHP script with minimal letters:  
### System as a static variable:  
![image](https://github.com/ConnorEast/Tech-Journal/assets/157134218/45bb3910-d049-411c-b03b-4af5aab67a6a)  
![image](https://github.com/ConnorEast/Tech-Journal/assets/157134218/a798d1cc-acc6-4fbc-bd53-392adfaa7ac1)  
  
### System as a non static variable:  
![image](https://github.com/ConnorEast/Tech-Journal/assets/157134218/b8f2f441-3548-4949-94ea-4045aa55a5d0)  
![image](https://github.com/ConnorEast/Tech-Journal/assets/157134218/4aa11d93-1c2c-4286-b51e-e38878a21592)  




