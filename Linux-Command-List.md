### System Properties  

**Command 1:** ["free"](https://man7.org/linux/man-pages/man1/free.1.html)  
- Description: Shows the total amount of free/used physical/swap information for a Linux distribution system below is a list of the options:  
  
**Command 2:** ["lspci"](https://man7.org/linux/man-pages/man8/lspci.8.html)   
- Description: A command used to show the available and used PCI buses in the system. A PCI, Peripheral Component Interconnect, bus are high performance buses meant for high speed data transfer.  
  
  
***

### File Transfer  
**Command 1:** ["mv"](https://linux.die.net/man/1/mv)  
- Description: This command stands for move, the main purpose of this command is to move a the contents of a file to a different file (regardless of if the name is the same or different).  
  
**Command 2:** ["cp"](https://ss64.com/bash/cp.html)  
- Description: This command copies files across your main host. It is similar to the mv command however it does not rename the file; it only copies the file.  
  
**Command 3:** ["scp"](https://linux.die.net/man/1/scp)  
- Description: This command securely copies files across hosts in a network. SCP uses ssh in order to improve security.  
  
**Command 4:** ["pscp"](https://www.tecmint.com/copy-files-to-multiple-linux-servers/)  
- Description: This command is a part of the [Pssh](https://docs.deistercloud.com/content/Tutorials.100/Linux.80/Configuration.20/Install%20PSSH.xml?embedded=true) daemon. The main purpose of this command is to send copies of files to multiple hosts in a network.  
  
**Command 5:**["rsync"](https://ss64.com/bash/rsync.html)  
- Description: the rsync command is used to recursively synchronize data transfer on its own or to other hosts on the network. The main use of this is to transfer only the parts of the data that have been updated rather then the full file. This allows for quicker transfers. The major issue with this is that any files that have been updates will not include have a backup of the previous file version. to download this you would use "yum/apt install -y rsync". To see [more click here](https://depts.washington.edu/sociolab/labmembers/documents/rsync-handout.pdf)
  

***

### File Division:  
**Command:** ["split"](https://www.scaler.com/topics/split-command-in-linux/)  
- Description: A command used to take one file and divide it into more manageable sections. This is useful for if you want are making a bash script that compiles a large quantity of data into a more manageable document structure. 
  

***

### Automation:
**Command 1:** ["cron"](https://man7.org/linux/man-pages/man8/cron.8.html)  
- Description: This command is a daemon used to automate scripts to occur at specific times.  
  

**Command 2:** ["alias"](https://ss64.com/bash/alias.html)  
- Description: This command is used to create a new command using other commands to simplify it for the specific user who is using the linux based system  
  
**Command 3:** [""]()

***

### Data Recovery: 
**Command 3:** ["ddrescue"](https://ss64.com/bash/ddrescue.html)  
- This command can copy optical drives to ISO files. This is useful for when an error occurs on an optical device and you need to collect as much data as possible from it.  
