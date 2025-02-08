<h3>Installing Docker for Wazuh Implementation</h3>
<table><tr>Step:<th></th><th>Command</th><th>Image/Reason:</th></tr>
<tr><td>Command 1:</td><td> "curl -sSL https://get.docker.com" | sh</td><td> </td>
<tr><td>Command 2:</td><td> systemctl start docker</td><td> </td>
<tr><td>Command 3:</td><td> systemctl status docker</td><td> 
![image](https://github.com/user-attachments/assets/b5c052a5-4d5d-4223-8000-02c3bec471e4)</td>
command 4:</td><td> curl -L "https://github.com/docker/compose/releases/download/v2.12.2/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose</td><td>
![image](https://github.com/user-attachments/assets/e1352365-6ff6-4d73-b68e-7508600fb893)</td></tr>
<tr><td>command 5:</td><td> chmod +x /usr/local/bin/docker-compose</td><td></td></tr>
Command 6: docker-compose --version
![image](https://github.com/user-attachments/assets/7275fd21-0273-4dc4-8d47-60ca9d85cd08)
<table>
<tr><th>Source <a href="https://documentation.wazuh.com/current/deployment-options/docker/docker-installation.html">documentation.wazuh.com</a></th></tr>
</table>
<h3>Installing Single Node Wazuh installation/h3>
Command 1: git clone https://github.com/wazuh/wazuh-docker.git -b v4.10.1
Command 2: cd /wazuh-docker/single-node
Command 3: docker-compose -f generate-indexer-certs.yml run --rm generator
![image](https://github.com/user-attachments/assets/5adb4e2a-8d72-407a-bbaf-adbad4b68f20)
Command 4: docker-compose up -d
<img src="https://github.com/user-attachments/assets/5adbe180-5049-4f01-84fa-4998f5b165b0">
Reason:Given I dont have any self signed certificates I skip passed the indexer, management, and dashboard ssl certificate self instillation

<h3>Navigate to docker</h3>
<p>Docker can be accessed by going to "https://[local IP]:443" The base install uses the username admin and the password "SecretPassword". Once the page has loaded you should see something akin to the following:</p>
![image](https://github.com/user-attachments/assets/d750905a-6243-4791-b54e-0c4b56ed6890)
Step 1: Select Deploy New Agent
Step 2:Under Select Package to download and install choose your distro. In my case Windows MSI 32/64 bits
![image](https://github.com/user-attachments/assets/601a760e-2ed6-4c77-8133-fa460113c5f6)
Step 3:  Insert the IP address of your Wuzuh server as seen in the image below
![image](https://github.com/user-attachments/assets/b84b0a80-ae78-4d23-bb01-8637e81688bd)
Step 4: Select a name for your agent and a group. Given this is only an example I will simply be doing default
![image](https://github.com/user-attachments/assets/d81f7309-3d99-4444-a56b-80be2e3213f7)
Step 5: take the new code shown under "Run the following commands and install the agent". Sample below
![image](https://github.com/user-attachments/assets/9396dbb3-a8bf-4653-9bea-b993997e486f)
Step 6: on the windows server in powershell use the command: "Net Start WazuhSvc"
![image](https://github.com/user-attachments/assets/22b37e3a-ff3f-45e0-80c7-1663fe2119c3)


Deliverable 1: Active device on network:
![image](https://github.com/user-attachments/assets/b06c93d1-5136-4282-8f3d-080fd6c3fa62)
Deliverable 2: Lists security checks:
![image](https://github.com/user-attachments/assets/e04e001a-2c40-40a4-808d-c46d31c87b2d)

<h3>Delivering emails through SMTP Server Relay</h3>
<table><tr><th>Source: <a href="https://wazuh.com/blog/how-to-send-email-notifications-with-wazuh/"</th></tr></table>