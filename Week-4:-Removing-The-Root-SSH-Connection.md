** #Removing the root shh connection**

***
*  Turn on your DHCP server and log in as your wheeled account.
*  Use the following command "_**sudo nano /etc/ssh/sshd_config**_"
*  Locate "PermitRootLogin" and change its variable equal to "no"; (uncomment it if applicable).
  
![Capture](https://github.com/ConnorEast/Tech-Journal/assets/157134218/7447b67c-e098-4636-ab21-fab5860883d7)
*  Save document and exit.
*  next use the command "sudo systemctl restart sshd" and attempt to log onto your device using an ssh connection.
