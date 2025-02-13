<a href="https://github.com/ConnorEast/Tech-Journal/wiki/SYS%E2%80%90265:-SysADM-&-Net-Services"><< <i>Previous Page</i> </a>
<h3> Installing Docker for Wazuh Implementation </h3>
<table><tr><th>Step:</th><th>Command</th><th>Image/Reason:</th></tr>
<tr><td>Command 1:</td><td> "curl -sSL https://get.docker.com" | sh</td><td> </td></tr>
<tr><td>Command 2:</td><td> systemctl start docker</td><td> </td></tr>
<tr><td>Command 3:</td><td> systemctl status docker</td><td>
<img src="https://github.com/user-attachments/assets/b5c052a5-4d5d-4223-8000-02c3bec471e4"></td></tr>
<tr><td>command 4:</td><td> curl -L "https://github.com/docker/compose/releases/download/v2.12.2/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose</td><td>
<img src="https://github.com/user-attachments/assets/e1352365-6ff6-4d73-b68e-7508600fb893"></td></tr>
<tr><td>command 5:</td><td> chmod +x /usr/local/bin/docker-compose</td><td></td></tr>
<tr><td>Command 6:</td><td> docker-compose --version</td><td>
![image](https://github.com/user-attachments/assets/7275fd21-0273-4dc4-8d47-60ca9d85cd08)</td></tr>
<table>
<tr><th>Source <a href="https://documentation.wazuh.com/current/deployment-options/docker/docker-installation.html">documentation.wazuh.com</a></th></tr>
</table>
<h3> Installing Single Node Wazuh installation </h3>
<table><tr><th>Step:</th><th>Command</th><th>Image/Reason:</th></tr>
<tr><td>Command 1:</td><td>git clone https://github.com/wazuh/wazuh-docker.git -b v4.10.1</td><td></td></tr>
<tr><td>Command 2:</td><td>cd /wazuh-docker/single-node</td><td></td></tr>
<tr><td>Command 3:</td><td>docker-compose -f generate-indexer-certs.yml run --rm generator</td><td>
<img src="https://github.com/user-attachments/assets/5adb4e2a-8d72-407a-bbaf-adbad4b68f20"></td></tr>
<tr><td>Command 4:</td><td>docker-compose up -d</td><td>
<img src="https://github.com/user-attachments/assets/5adbe180-5049-4f01-84fa-4998f5b165b0"></td></tr>
</table>
<div><b>Reason: <i>Given I dont have any self signed certificates I skip passed the indexer, management, and dashboard ssl certificate self instillation</i></b></div>

<h3>Navigate to docker</h3>
<p>Docker can be accessed by going to "https://[local IP]:443" The base install uses the username admin and the password "SecretPassword". Once the page has loaded you should see something akin to the following:</p>
<img src="https://github.com/user-attachments/assets/d750905a-6243-4791-b54e-0c4b56ed6890">
<table><tr><th>Step:</th><th>Command</th><th>Image/Reason:</th></tr>
<tr><td>Step 1:</td><td>Select Deploy New Agent</td><td></td>
<tr><td>Step 2:</td><td>Under Select Package to download and install choose your distro. In my case Windows MSI 32/64 bits</td><td>
<img src="https://github.com/user-attachments/assets/601a760e-2ed6-4c77-8133-fa460113c5f6"></td></tr>
<tr><td>Step 3:</td><td>Insert the IP address of your Wuzuh server as seen in the image below</td><td>
<img src="https://github.com/user-attachments/assets/b84b0a80-ae78-4d23-bb01-8637e81688bd">
<tr><td>Step 4:</td><td>Select a name for your agent and a group. Given this is only an example I will simply be doing default</td><td>
<img src="https://github.com/user-attachments/assets/d81f7309-3d99-4444-a56b-80be2e3213f7"></td></tr>
<tr><td>Step 5:</td><td> take the new code shown under "Run the following commands and install the agent".</td><td>
<img src="https://github.com/user-attachments/assets/9396dbb3-a8bf-4653-9bea-b993997e486f"></td></tr>
<tr><td>Step 6:</td><td> on the windows server in powershell use the command: "Net Start WazuhSvc"</td><td>
<img src="https://github.com/user-attachments/assets/22b37e3a-ff3f-45e0-80c7-1663fe2119c3"></td>
</table>

Deliverable 1: Active device on network:
<img src="https://github.com/user-attachments/assets/b06c93d1-5136-4282-8f3d-080fd6c3fa62">
Deliverable 2: Lists security checks:
<img src="https://github.com/user-attachments/assets/e04e001a-2c40-40a4-808d-c46d31c87b2d">

<h3>Delivering emails through SMTP Server Relay</h3>
<table><tr><th>Step:</th><th>Command</th><th>Image/Reason:</th></tr>
<tr><td>Step 1:</td><td>vi /home/docker/docker-compose.yml</td><td>
<p><b><i>Add the following under services:</i></b></p>
<ul><li>smtp-relay:</li>
<li>image: jaunluisbapatiste/postfix</li>
<li>enviornment:</li>
<li>SMTP_SERVER=${SMTPS_EAST}</li>
<li>SMTP_USERNAME=${SMTPU_EAST}</li>
<li>SMTP_PASSWORD=${SMTPP_EAST}</li>
<li>SERVER_HOSTNAME=${SMTPH_EAST}</li>
<li>ports:</li>
<li>- 25:25</li>
</ul>
</td></tr>
<tr><td>Step 2:</td><td>sudo vi .env</td><td>
<p><b><i>Add the following into .env and save</i></b></p>
<ul>
<li>SMPTS_EAST=smtp-mail.gmail.com</li>
<li>SMTPU_EAST=[INSERT_EMAIL]</li>
<li>SMTPP_EAST=[INSERT_Email/APP_PASSWORD]</li>
<li>SMPTH_EAST=wazuh.com</li>
</ul>
</td></tr>
<tr><td></td><td></td><td></td></tr>
<tr><td></td><td></td><td></td></tr>
<tr><td></td><td></td><td></td></tr>
<tr><td></td><td></td><td></td></tr>
<tr><td></td><td></td><td></td></tr>
<tr><td></td><td></td><td></td></tr>
<tr><td></td><td></td><td></td></tr>
<tr><td></td><td></td><td></td></tr>
<tr><td></td><td></td><td></td></tr>
<tr><td></td><td></td><td></td></tr>
</table>
<table style="width=100%;"><tr><th>Sources:</th></tr><tr><th> <a href="https://wazuh.com/blog/how-to-send-email-notifications-with-wazuh/">Wazuh.com Email Notification doc</a></th></tr> <tr><th>
<a href="https://opensourcesecurityblogs.com/configure-emails-in-wazuh-docker-docker-compose-outlook-smtp/"> Open Source Security Blogs </a>
</th></tr>
</table>
