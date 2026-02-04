<!DOCTYPE html><html><head></head><body>
<pre>Install "ESXI-Installer-8.0.iso and transfer it to ISO storage."</pre>
<img width="730" height="457" alt="image" src="https://github.com/user-attachments/assets/ab9a7a7f-42a4-4c38-90ad-412a634664a9" />
<pre>Install "Mount installer to live Xubuntu-wan box"</pre>
<img width="784" height="547" alt="image" src="https://github.com/user-attachments/assets/dce44ccc-b10c-4311-8ef3-e2e303fc0443" />
<pre>Edit Netplan to search for your AD</pre>
<img width="711" height="379" alt="image" src="https://github.com/user-attachments/assets/de23538c-53a1-4da8-bacd-bcf80a4da9e4" />
<pre>sudo nano /etc/hosts</pre>
<img width="619" height="267" alt="image" src="https://github.com/user-attachments/assets/55cfca52-7aa9-4c7c-98ad-5d40486b1edc" />
<pre>Edit NTP Settings</pre>
<img width="1036" height="404" alt="image" src="https://github.com/user-attachments/assets/b743454b-3c9b-473f-bfbf-d7769e829dfe" />
<img width="800" height="368" alt="image" src="https://github.com/user-attachments/assets/5afa465c-2263-42bb-8966-8616ea99d918" />
<pre>Install the ESXI host iso and install it</pre>
<img width="677" height="491" alt="image" src="https://github.com/user-attachments/assets/ad4f8ff9-e326-4f5c-8973-9232a36e9ee0" />
<img width="1024" height="676" alt="image" src="https://github.com/user-attachments/assets/5e297837-91f9-4a0b-8de6-505f443fe160" />
<img width="658" height="294" alt="image" src="https://github.com/user-attachments/assets/6bfcf50d-f8af-45da-be6e-888ff665514a" />
<img width="655" height="240" alt="image" src="https://github.com/user-attachments/assets/256fb74c-3cb4-4df7-b8d9-f642a1424cff" />
<pre>run " ./installer --no-sandbox"</pre>
<img width="1160" height="734" alt="image" src="https://github.com/user-attachments/assets/93055d74-04fa-4dc1-884e-193cd1ca09c1" />
<img width="1049" height="754" alt="image" src="https://github.com/user-attachments/assets/d0c00a7a-496f-48eb-929a-6992c9ccd0b9" />
<img width="1068" height="778" alt="image" src="https://github.com/user-attachments/assets/b43e72b1-9a7d-4a12-9439-e4788638e907" />
<img width="1026" height="549" alt="image" src="https://github.com/user-attachments/assets/7d8470a3-1eec-474e-9b5e-35d525e9ff5f" />
<img width="569" height="371" alt="image" src="https://github.com/user-attachments/assets/9e337650-3464-452e-9ee7-14566e2bb664" />
<img width="1013" height="783" alt="image" src="https://github.com/user-attachments/assets/1c7c0c00-e5ff-4764-b585-42391686ef3f" />
<img width="1023" height="775" alt="image" src="https://github.com/user-attachments/assets/e8fb4969-c8bc-43ae-b744-ea49bed5a2a3" />
<img width="693" height="655" alt="image" src="https://github.com/user-attachments/assets/1380b2eb-0602-4e4d-98d3-b036a815e9c7" />
<img width="969" height="286" alt="image" src="https://github.com/user-attachments/assets/09b76cc8-435b-4943-9f8f-78eed4771d74" />
<img width="1179" height="360" alt="{404CD2DE-5950-4D6A-8CE2-430B8098B405}" src="https://github.com/user-attachments/assets/c2464306-4d20-48ad-81b1-0dc59b7110ed" />
<img width="1277" height="830" alt="{1C2CF4FC-140E-4919-976D-179DA988F148}" src="https://github.com/user-attachments/assets/643696b4-4d5f-4b5c-ba42-661281d26ca6" />
<img width="928" height="319" alt="{7CC78474-8F64-4C15-874F-31DB0ECEA359}" src="https://github.com/user-attachments/assets/7aa923ed-f21a-402b-82c7-d3301ef44f18" />
<img width="964" height="680" alt="{134AE2E5-6606-48FD-AEEE-3FEDB0FAEC7C}" src="https://github.com/user-attachments/assets/7fa7c7a4-90d6-44c1-8eff-1ef718c72155" />
<img width="1290" height="789" alt="{94004913-9AED-4C49-8F52-C587672A822F}" src="https://github.com/user-attachments/assets/634ad932-e2c2-4353-97a8-f0bdb4a7c8af" />
<img width="1152" height="295" alt="image" src="https://github.com/user-attachments/assets/693cc6bb-ba48-4921-84fa-6bf1af668f44" />
<pre>at this point I could finally go to the vcenter page located at:
vcenter.east.local</pre>
<img width="1220" height="772" alt="image" src="https://github.com/user-attachments/assets/bd98b797-b757-4ba2-b7ad-d8758a5195e9" />
<img width="1272" height="646" alt="image" src="https://github.com/user-attachments/assets/a4c0f344-86be-4317-8cc3-a62c9a736666" />
<img width="1261" height="664" alt="image" src="https://github.com/user-attachments/assets/bbdab687-1a13-46f6-a960-81af623979b8" />
<pre>I logged in with "root" and the secondary password I created</pre>
<img width="1278" height="302" alt="image" src="https://github.com/user-attachments/assets/4511f420-8d31-46cd-8f9f-4ae68d103a44" />
<pre>Got an Error</pre>
<hr>
<h3>Error Fix</h3>
<pre>ssh into root account</pre>
<img width="623" height="280" alt="{ABFF5C70-2717-4CE1-974F-7072C3B2A5CF}" src="https://github.com/user-attachments/assets/ad7eb31a-39ec-4370-99f8-bcc2d7ef9a33" />
<img width="482" height="243" alt="{F83F6EC5-5037-4A02-9BE5-4B403D82F030}" src="https://github.com/user-attachments/assets/8d775e3c-3788-4646-9474-6c34ac7234b4" />
<pre>> Command "/usr/lib/vmware-vmafd/bin/dir-cli password change --account administrator@vcenter.east.local --current YourRandomPassword --new C0mplexP@ss123!"</pre>
<img width="1215" height="657" alt="{8D1960D6-7F11-4B18-9545-018627C1583C}" src="https://github.com/user-attachments/assets/1a83a08f-8513-48cf-a102-9656f1850fd2" />
<pre>log in with account "Administrator@vcenter.east.local"</pre>



</body>