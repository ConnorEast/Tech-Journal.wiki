<!DOCTYPE html><html><head></head><body><h3>Milestone 4: PowerCLI</h3>
<h4></h4>
<img width="747" height="642" alt="{1301E6CE-E072-4F72-9068-4959827B22F8}" src="https://github.com/user-attachments/assets/ccb835f8-59b5-442c-93a8-fb93e256272d" />
<h4>Installing Xubuntu Dependencies</h4>
<img width="654" height="259" alt="image" src="https://github.com/user-attachments/assets/bbcca36c-7c96-4391-91b4-eb8e42a3b695" />
<table><tr><ul><li>
sudo apt install sshpass python3-paramiko git
<li>sudo apt-add-repository ppa:ansible/ansible</li>
<li>sudo apt update</li>
<li>sudo apt install ansible</li>
<li>ansible --version</li>
<li>sudo snap install powershell --classic</li>
<li>pwsh</li>
<li>Install-Module VMware.PowerCLI -Scope CurrentUser</li>
<li>Get-Module VMware.PowerCLI -ListAvailable</li>
<li>Set-PowerCLIConfiguration -InvalidCertificateAction Ignore</li>
<li>Set-PowerCLIConfiguration -Scope User -ParticipateInCEIP $false</li>
<li>sudo apt install remmina onboard</li>
<li>Connect-VIServer -Server 192.168.3.206</li>
<li>Get-VM</li>
<li>exit</li>
</ul></tr></table>
<img width="464" height="172" alt="image" src="https://github.com/user-attachments/assets/ec315bd5-3171-4876-ba3e-3bceee174c9f" />
<hr></hr>
<h3>Cloning Script</h3>
<img width="1278" height="456" alt="image" src="https://github.com/user-attachments/assets/0e224c17-0618-43a7-9611-c2037a7dd94d" />
<img width="657" height="457" alt="image" src="https://github.com/user-attachments/assets/eab403f4-09c4-4e54-a7a0-ebb642f3ba4b" />
<img width="1146" height="526" alt="image" src="https://github.com/user-attachments/assets/f30aa4e6-42e5-4d09-acd0-1a546661c0f1" />
<pre>
$vserver="vcenter.east.local"
Connect-VIServer($vserver)
#Source VM
$vm=Get-VM -Name ad01-base
$snapshot = Get-Snapshot -VM $vm -Name "Base"
$vmhost = Get-VMHost -Name "192.168.3.206"
$ds=Get-DataStore -Name datastore2
$linkedname = "{0}.linked" -f $vm.name
#Create the tempory VM
$linkedvm = New-VM -LinkedClone -Name $linkedName -VM $vm -ReferenceSnapshot $s>
#Create the Full VM
$newvm = New-VM -Name "server.2019.base.v2" -VM $linkedvm -VMHost $vmhost -Data>
#A new Snap Shot
$newvm | new-snapshot -Name "Base"
#Cleanup the temporary linked clone
$linkedvm | Remove-VM
</pre>
<hr>
<h4>Organization</h4>
<img width="320" height="329" alt="image" src="https://github.com/user-attachments/assets/fef24566-d379-4922-a8e3-e49f096a44cb" />
<hr>
<h4>Creating Ubuntu Base Template</h4>
<img width="1163" height="513" alt="image" src="https://github.com/user-attachments/assets/54f0f749-e7e9-4373-b982-6b7f1dddedb2" />
<img width="892" height="528" alt="image" src="https://github.com/user-attachments/assets/6f2754df-423e-4d58-b98d-37a10d2fe01f" />
<img width="1019" height="579" alt="image" src="https://github.com/user-attachments/assets/544498a7-1ae0-47d3-9c5b-52c2c44bbbf5" />
<img width="952" height="613" alt="image" src="https://github.com/user-attachments/assets/7429dbd7-a31c-4380-a33f-2f696366732b" />
<img width="963" height="299" alt="image" src="https://github.com/user-attachments/assets/2ddfb8ae-3096-45cb-90a1-d2be27acf876" />
<img width="976" height="598" alt="image" src="https://github.com/user-attachments/assets/b6249540-526b-4245-942a-9015e734deb7" />
<img width="967" height="595" alt="image" src="https://github.com/user-attachments/assets/72f7bd29-1b50-4079-9eb4-151b189f75b3" />
<img width="969" height="251" alt="image" src="https://github.com/user-attachments/assets/70d2490c-ea1f-4ab2-ac69-dc098b2a58e6" />


<hr>
<h4>Creating Vyos Base Template</h4>
















</body></html>
