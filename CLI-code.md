
Section | Command |  
-- | -- | --  
Router # enable |  
Router # Conf t |  
Router(config) # interface fastethernet 0/0   
Router(config-if) # Ip address 192.168.3.1 255.255.255.0   
Router(config-if) # No shutdown   
Router (config-if)# exit   
Router(config) # interface fastethernet 0/1   
Router(config-if) # ip address 192.168.1.1 255.255.255.0   
Router(config-if) # No shutdown   
Router (config-if)# exit   
Router(config) # exit   
Router# show ip int   
Router# show ip interface   
Router# copy run start   
