### Deliverable 1:  
![image](https://github.com/ConnorEast/Tech-Journal/assets/157134218/f1135552-7d30-460c-b1d2-2f406c1b1adc)    
### Deliverable 2:  
![image](https://github.com/ConnorEast/Tech-Journal/assets/157134218/5e283f3b-fca8-4f02-af2c-bed2b5d90f6d)  
> **Command Used:** _**" awk -F '[:]' '{print "System Users: "  " ---> File Location: " }' /etc/passwd "**_   
  
### Installing Tree Command using Yum:  
> "yum -y install tress"  
![image](https://github.com/ConnorEast/Tech-Journal/assets/157134218/162813d5-d5ab-4c94-803d-8614852d2974)  
  
### Deliverable 3:  
![image](https://github.com/ConnorEast/Tech-Journal/assets/157134218/4ab15224-3982-4af4-a136-ba3f0eec0d4e)


### Deliverable 4:  
![image](https://github.com/ConnorEast/Tech-Journal/assets/157134218/780fc31b-ae74-42d5-9412-17f3bedad4fe)  
The first part of the Script above translates to "Lets create a variable known as nslookup1/2/3/4 where each is equal to the content of it respective command _'nslookup'_ for each server listed (FW, Web, AD, FS)" 1 being FW, 2 being web, 3 being AD, and 4 being fs.  
The second part of the script translates too "Using the string stored in $nslookup1/2/3/4, print out the 8th variable and 6th variable." It is able to determine this based on whitespace. Below is how said code prints.  
![image](https://github.com/ConnorEast/Tech-Journal/assets/157134218/b84f1a26-124d-4691-8f9a-03d66dcd6674)  
  
### Deliverable 5:  
In the following document I have added a search functionality so that if you type in the specified address of a server, its name appears. This works by using taking only the 8th value from my nslookup command and then comparing it to the number that appeared.
Below is the script image
<img width="100%" alt="image" src="https://github.com/ConnorEast/Tech-Journal/assets/157134218/147f08ba-5ed7-4680-81a8-96e61054a189">
<img width="100%" alt="image" src="https://github.com/ConnorEast/Tech-Journal/assets/157134218/50fa02b0-9f54-4a57-b754-f870ffeaa6d7">





