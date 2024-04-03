## Trouble Shooting Documentation:
  
### Routing Issues
If your Windows device loses access to its routers, open up an **administrative** level cmd prompt and use the commands **_"ipconfig release"_**, **_"ipconfig renew"_** 
   
If your Linux Device loses access to its routers, use  **_“route add default gw 10.0.17.2 ens192”_**

### Module issues:  
On Debian/Ubuntu Linux Distros use the following command to find out if the module is installed **_"apt list --installed [INSERT_MODNAME_HERE]"_**.  
  
On Fedora you can use the command **_"dnf list [INSERT_MODNAME_HERE]"_**

If the module is installed but isn't working, then use the "systemctl status" command and confirm it is enabled.