<!DOCTYPE html><html><head></head><body><h3>Milestone 4: PowerCLI</h3>
<h4></h4>
<img width="747" height="642" alt="{1301E6CE-E072-4F72-9068-4959827B22F8}" src="https://github.com/user-attachments/assets/ccb835f8-59b5-442c-93a8-fb93e256272d" />
<h4>Installing Xubuntu Dependencies</h4>
<img width="654" height="259" alt="image" src="https://github.com/user-attachments/assets/bbcca36c-7c96-4391-91b4-eb8e42a3b695" />
<table><tr><pre>
sudo apt install sshpass python3-paramiko git
sudo apt-add-repository ppa:ansible/ansible
sudo apt update
sudo apt install ansible
ansible --version
sudo snap install powershell --classic
pwsh
Install-Module VMware.PowerCLI -Scope CurrentUser
Get-Module VMware.PowerCLI -ListAvailable
Set-PowerCLIConfiguration -InvalidCertificateAction Ignore
Set-PowerCLIConfiguration -Scope User -ParticipateInCEIP $false
sudo apt install remmina onboard
Connect-VIServer -Server 192.168.3.206
Get-VM
exit
</pre></tr></table>
<img width="464" height="172" alt="image" src="https://github.com/user-attachments/assets/ec315bd5-3171-4876-ba3e-3bceee174c9f" />
<hr></hr>
<h3>Cloning Script</h3>
<img width="1278" height="456" alt="image" src="https://github.com/user-attachments/assets/0e224c17-0618-43a7-9611-c2037a7dd94d" />




















</body></html>
