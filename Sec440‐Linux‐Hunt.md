<h2>Lab Setup</h2>
<h5>Install Podman:</h5>
<pre>   ~~~ sudo apt install podman</pre>

<h5>Edit "/etc/containers/registry.conf" and add:</h5>
<pre>   ~~~ unqualified-search-registries = ["docker.io"]</pre>

<h5>Install python3-pip and podman-compose:</h5>
<pre>   ~~~ sudo apt install python3-pip</pre>
<pre>   ~~~ pip install podman-compose</pre>

<h5>Install malware sample using git:</h5>
<pre>   ~~~ sudo apt install git</pre>
<pre>   ~~~ git clone https://github.com/thedunston/LinuxContainerAnalysis</pre>

<h5>Get the malware:</h5>
<pre> ~~~ wget https://research.cyfidant.com/thuglyfeLinux.zip</pre>
<pre> ~~~ unzip thuglyfeLinux.zip </pre> 
<pre> cd thuglyfeLinux </pre>

<h5>Begin the testing process for the sample:</h5>
<pre>   ~~~ bash linux_malware_analysis_container samples/thuglyfe/thug_simulator</pre>

<h5>Use the Ltrace command:</h5>
<pre>   ~~~ ltrace-full samples/thuglyfe/thug_simulator</pre>



<h5>Copy ltrace_behavior file to host:</h5>
<pre> podman cp d6386143ff06:/tmp/ltrace_analysis/trace_behavior_20251106_162130.txt trace_analysis.txt</pre>
<img width="100%" alt="image" src="https://github.com/user-attachments/assets/a894781b-b573-4a63-96f8-c802a2713546" /><br><br>

<h3>Existing File Contents:</h3>
<h5>scvhost.exe</h5>
<span><i>This is an executable file so the contents can not be viewed normally. Permissions are viewable within the image below.</i></span>
<img width="100%" alt="image" src="https://github.com/user-attachments/assets/69fdc7c9-26b5-4b3f-bf21-7ff54e5dcaf4" />
<hr>
<h5>thuglyfe.service</h5>
<span><i>This is a .service file which is focused on executing the malicious SVCHost file upon start. The file thuglyfe.service having "-rwxr-xr-x" permissions.</i></span>
<img width="100%" alt="image" src="https://github.com/user-attachments/assets/f049b19d-7a47-4d51-b36c-5fce7dfbc13d" />
<hr>
<h5>thuglyfe.log</h5>
<span><i>Lists the file permissions "RW" and the contents of the file. This file shows when the environment was setup, when the ssh brute force attempt was simulated, and the malicious binary deployment.</i></span>
<img width="100%" alt="image" src="https://github.com/user-attachments/assets/ed113de2-fafc-49f5-b1a1-2be9dff3bf70" />
<hr>
<h5>config.dat</h5>
<span><i>This document holds the contents of the basic system information. its a generic ubuntu Linux box created September 29th.</i></span>
<img width="100%" alt="image" src="https://github.com/user-attachments/assets/86de6b67-2eb4-448a-a978-37c243289963" />
<hr>
<h5>network.dat</h5>
<span><i>This file would typically hold IP configuration information. Given it was run in a podman instance, it does not have a networking interface.</i></span>
<img width="100%" alt="image" src="https://github.com/user-attachments/assets/cab0b13d-222f-4d32-a805-b624dd68716b" />
<hr>
<h5>connections.dat</h5>
<span><i>This section would typically house the networking information such as local and remote connections as well as active ports. this is empty due to being in a podman instance</i></span>
<img width="100%" alt="image" src="https://github.com/user-attachments/assets/a9cfc2de-532f-4e1e-88a7-48830ce08d70" />
<hr>
<h5>userlist.dat</h5>
<span><i>This lists all of the current user accounts on the system prior to the implementation of the malicious user account.</i></span>
<img width="100% alt="image" src="https://github.com/user-attachments/assets/880384f8-e307-453b-b305-cb3c6f0e3803" />
<hr>
<h5>accounts.dat</h5>
<span><i>This shows the user accounts as well as their respective home directory locations.</i></span>
<img width="100%" alt="image" src="https://github.com/user-attachments/assets/81676dd0-4f34-4c46-8b72-af5c87c75b84" />
<hr>
<h5>services.dat</h5>
<span><i>When run within the podman instance it shows</i></span>
<img width="100%" alt="image" src="https://github.com/user-attachments/assets/cd5d1a97-d8f4-4b84-aac0-4768069bf6f0" />
<hr>
<h5>cronjobs.dat</h5>
<span><i>When run within the podman instance it shows</i></span>
<img width="100%" alt="image" src="https://github.com/user-attachments/assets/6a2d02d3-29ea-4209-8485-1bf0434311d4" />
<hr>
<h5>startup.dat</h5>
<span><i>When run within the podman instance it shows</i></span>
<img width="595" height="119" alt="image" src="https://github.com/user-attachments/assets/71c813ab-7e9c-4da9-92ec-d88ecac7f9dd" />
<hr>
<h5>packages.dat</h5>
<span><i>Shows all currently install packages</i></span>
<img width="100%" alt="image" src="https://github.com/user-attachments/assets/2f953f23-a106-4fa1-aa56-ca87a1004080" />
<hr>
<h5>autorun.dat</h5>
<span><i>When run within the podman instance it shows</i></span>
<img width="100%" alt="image" src="https://github.com/user-attachments/assets/29dbb455-c836-4800-a859-6a53e4507ff6" />
<hr>
<h5>data.txt</h5>
<span><i>When run within the podman instance it shows Nothing</i></span>
<img width="100%" alt="image" src="https://github.com/user-attachments/assets/ebeae58d-1b59-4379-b3ab-dbd5093b2183" />

<span><i></i></span>