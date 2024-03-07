## **Mod_Security Attack Protection - Class Activity 2**  
  
First, I went onto my Kali Linux Device and sent a request for the following server **_"10.0.17.15/??<script>XXS_Attack</script>"_** this redirected me to the HTTP Server Test Page. Below is an image of the command **_"cat modsec_audit.log"_**
  
<img width="100%" alt="image" src="https://github.com/ConnorEast/Tech-Journal/assets/157134218/3ef171cc-5cb4-4405-a3f2-988b00227077">  
  
Firstly, the code was taken and tested against patterns, and it was rated with a paranoia level. A paranoia level is how on edge the system needs to be in order to properly protect the security of itself. For reference this server address gave a paranoia 1 warning and it saw the text as having a **_"severity: critical"_** level. Given the red flags, it was then terminated using code **403**. et-all.  
  
<img width="100%" alt="image" src="https://github.com/ConnorEast/Tech-Journal/assets/157134218/16455cda-9a22-4b15-9424-59906f18ec7a">

  
## **Simulating a Directory Traversal Attack:**  
  
To do this I went to my Kali Linux server and opened the following address **_"10.0.17.15/?../../boot"_** This was supposed to move me up two directories allowing me to get to the boot folder/file.  
  
<img width="100%" alt="image" src="https://github.com/ConnorEast/Tech-Journal/assets/157134218/f3ed22d6-15c1-4620-ad39-bb79d7807b55">  
  
  
<img width="100%" alt="image" src="https://github.com/ConnorEast/Tech-Journal/assets/157134218/1f817f12-a368-4ec0-bfc8-83832cd23912">
  
  It was detected that this was a path transversal attack and was given a severity level of "Critical" as such it was denied with code 403. Error code 403 essentially states that access to X site is restricted and or blocked. The file blocking it being /etc/httpd/modsecurity.d/activated_rules/REQUEST-930-APPLICATION-ATTACk-LFI.conf
 
![image](https://github.com/ConnorEast/Tech-Journal/assets/157134218/2cea4fce-02a2-4c0b-a5b3-6cbbd84457c5)  
  


## **Telnet Errors:**  
<img width="445" alt="image" src="https://github.com/ConnorEast/Tech-Journal/assets/157134218/b34ffc1a-027a-40c2-89cf-a4f5f9c0de66">
  
  The reason why we get a telnet error is due to the fact that the host header is a numerical address. This should be fixed by inserting the name of the site which in my case would be "tttxxxmmmlamma.com". I chose this name for my site because I was trying to figure out what site URL may not be in use as of the current moment. This however didn't help as the site is still being recognized by its IP address  
![image](https://github.com/ConnorEast/Tech-Journal/assets/157134218/1859ddbc-fb48-4f62-a581-5699511ccdb9)  
When I run the command "telnet tttxxxmmmlamma.com GET / HTTP/1.1 Host:tttxxxmmmlamma.com" it sends me to the 403 forbidden page with all of its html and ccs styling. Image seen below.
![image](https://github.com/ConnorEast/Tech-Journal/assets/157134218/81ed6bc7-608f-45cc-a2e9-32bf6e1753ae)  
REQUEST-949-BLOCKING-EVALUATION.conf  
  
To not violate mod security you must write proper Telnet commands. This means that your device must not be attempting to go through directories  unnecessarily and it must use valid syntax.




