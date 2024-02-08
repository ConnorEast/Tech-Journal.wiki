**## Removing the root shh connection**

***
return *  Turn on your DHCP server and log in as your wheeled account.
return *  Use the following command "_**sudo nano /etc/ssh/sshd_config**_"
return *  Locate "PermitRootLogin" and change its variable equal to "no"; (uncomment it if applicable).
return ![Capture](https://github.com/ConnorEast/Tech-Journal/assets/157134218/7447b67c-e098-4636-ab21-fab5860883d7)
return *  Save document and exit.
return *  next use the command "sudo systemctl restart sshd" and attempt to log onto your device using an ssh connection.
