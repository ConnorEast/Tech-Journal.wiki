<!DOCTYPE html>
<html><head></head>
<a href="https://github.com/ConnorEast/Tech-Journal/wiki/SYS%E2%80%90265:-SysADM-&-Net-Services"><< <i>Previous Page</i> </a>
<table>
<tr><th>Command</th><th>Image if applicable</th></tr>
<tr><td>sudo vi 00-installer-config.yaml</td><td>
<img src="https://github.com/user-attachments/assets/4abce238-f5b3-4705-9ac5-78b196f53811">
</td></tr>
<tr><td>sudo netplan apply</td><td></td></tr>
<tr><td>sudo hostname set-hostname docker-east</td><td></td></tr>
<tr><td>sudo adduser connor</td><td></td></tr>
<tr><td>sudo usermod -aG connor</td><td></td></tr>
<tr><td>sudo apt update</td><td></td></tr>
<tr><td>sudo apt upgrade</td><td></td></tr>
<tr><td>sudo apt install apt-transport cs-certificates curl software-properites-common</td><td></td></tr>
<tr><td>curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg -deamor -o</td><td></td></tr>
<tr><td>sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu focal stable"</td><td></td></tr>
<tr><td>apt-cache policy docker-ce</td><td></td></tr>
<tr><td>sudo apt install docker-ce</td><td></td></tr>
<tr><td>sudo reboot</td><td></td></tr>
<tr><td>sudo usermod -aG docker connor</td><td></td></tr>
<tr><td>sudo systemctl status docker</td><td></td></tr>
<tr><td>docker version</td><td></td></tr>
<tr><td>docker run hello world</td><td></td></tr>
<tr><td>sudo curl -L "https://github.com/docker/compose/releases/download/1.29.2/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose</td><td></td></tr>
<tr><td>sudo chmod +x /usr/local/bin/docker-compose</td><td></td></tr>
<tr><td>docker run -it archlinux /bin/uname -a</td><td></td></tr>
<tr><td>docker run -d -p 5000:5000 python:3.10 python -m http.server 5000</td><td></td></tr>
<tr><td>docker stop interesting_maxwell</td><td></td></tr>
</table>
<br><br><br><hr>
<h2>Deliverables:</h2>
<h3>Deliverable 1: ssh</he>
<img src="https://github.com/user-attachments/assets/2b76467e-e4c4-4355-a6f5-2a0fd76c4053">
<h3>Deliverable 2: docker status</he>
<img src="https://github.com/user-attachments/assets/3047e387-0708-445e-ac5e-947ba47af493">
<h3>Deliverable 3: Docker version [functional]</h3>
<img src="https://github.com/user-attachments/assets/8f891699-7d6f-41ef-89c9-5635c9494871">
<h3>Deliverable 4:</h3>
<img src="https://github.com/user-attachments/assets/2e8b874b-b3e6-4332-b5a1-b6ff2e58cc8f">
<h3>Deliverable 5:</h3>
<img src="https://github.com/user-attachments/assets/7c7faca1-f197-4bb5-bdf0-46907253282b">
<h3>Deliverable 6:</h3>
<img src="https://github.com/user-attachments/assets/97986309-01d9-4283-8827-d53fd7eb5e56">
<h3>Deliverable 7:</h3>
<img src="https://github.com/user-attachments/assets/537daba9-d6ba-4bdd-b537-456ca016418e">



</body>
</html>