<h3>Installing Docker for Wazuh Implementation</h3>
Command 1: "curl -sSL https://get.docker.com" | sh
Command 2: systemctl start docker
Command 3: systemctl status docker
![image](https://github.com/user-attachments/assets/b5c052a5-4d5d-4223-8000-02c3bec471e4)
command 4: curl -L "https://github.com/docker/compose/releases/download/v2.12.2/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
![image](https://github.com/user-attachments/assets/e1352365-6ff6-4d73-b68e-7508600fb893)
command 5: chmod +x /usr/local/bin/docker-compose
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
