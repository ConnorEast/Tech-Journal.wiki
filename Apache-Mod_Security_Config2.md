## Mod_Security Attack Protection - Class Activity 2  
  
First, I went onto my Kali Linux Device and sent a request for the following server "10.0.17.15/??<script>XXS_Attack</script>" this redirected me to the HTTP Server Test Page. Below is an image of the command "cat modsec_audit.log"
  
<img width="448" alt="image" src="https://github.com/ConnorEast/Tech-Journal/assets/157134218/3ef171cc-5cb4-4405-a3f2-988b00227077">  
  
Firstly, the code was taken and tested against patterns, and it was rated with a paranoia level. A paranoia level is how on edge the system needs to be in order to properly protect the security of itself. For reference this server address gave a paranoia 1 warning and it saw the text as having a "severity: critical" level. Given the red flags, it was then terminated using code 403. et-all.  
  
<img width="306" alt="image" src="https://github.com/ConnorEast/Tech-Journal/assets/157134218/16455cda-9a22-4b15-9424-59906f18ec7a">

  
## Simulating a Directory Traversal Attack:  
  
To do this I went to my Kali Linux server and opened the following address "10.0.17.15/?../../boot" This was supposed to move me up two directories allowing me to get to the boot folder/file.  
  
<img width="440" alt="image" src="https://github.com/ConnorEast/Tech-Journal/assets/157134218/f3ed22d6-15c1-4620-ad39-bb79d7807b55">  
  
  
<img width="299" alt="image" src="https://github.com/ConnorEast/Tech-Journal/assets/157134218/1f817f12-a368-4ec0-bfc8-83832cd23912">
  
 
## Telnet Errors:  
<img width="445" alt="image" src="https://github.com/ConnorEast/Tech-Journal/assets/157134218/b34ffc1a-027a-40c2-89cf-a4f5f9c0de66">


