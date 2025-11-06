<h1>Podman Version Linux Hunt</h1>
<h2>Lab Setup</h2>
<h4>Install Podman:</h4>
<pre>   ~~~ sudo apt install podman</pre>

<h4>Edit "/etc/containers/registry.conf" and add:</h4>
<pre>   ~~~ unqualified-search-registries = ["docker.io"]</pre>

<h4>Install python3-pip and podman-compose:</h4>
<pre>   ~~~ sudo apt install python3-pip</pre>
<pre>   ~~~ pip install podman-compose</pre>

<h4>Install malware sample using git:</h4>
<pre>   ~~~ sudo apt install git</pre>
<pre>   ~~~ git clone https://github.com/thedunston/LinuxContainerAnalysis</pre>

<h4>Get the malware:</h4>
<pre> ~~~ wget https://research.cyfidant.com/thuglyfeLinux.zip</pre>
<pre> ~~~ unzip thuglyfeLinux.zip </pre> 
<pre> cd thuglyfeLinux </pre>

<h4>Begin the testing process for the sample:</h4>
<pre>   ~~~ bash linux_malware_analysis_container samples/thuglyfe/thug_simulator</pre>

<h4>Use the Ltrace command:</h4>
<pre>   ~~~ ltrace-full samples/thuglyfe/thug_simulator</pre>



<h4>Copy ltrace_behavior file to host:</h4>
<pre> podman cp d6386143ff06:/tmp/ltrace_analysis/trace_behavior_20251106_162130.txt trace_analysis.txt</pre>
<img width="100%" alt="image" src="https://github.com/user-attachments/assets/a894781b-b573-4a63-96f8-c802a2713546" /><br><br>

<h3>Existing File Contents:</h3>
<h4>scvhost.exe</h4>
<span><i>This is an executable file so the contents can not be viewed normally. Permissions are viewable within the image below.</i></span>
<img width="100%" alt="image" src="https://github.com/user-attachments/assets/69fdc7c9-26b5-4b3f-bf21-7ff54e5dcaf4" />
<hr>
<h4>thuglyfe.service</h4>
<span><i>This is a .service file which is focused on executing the malicious SVCHost file upon start. The file thuglyfe.service having "-rwxr-xr-x" permissions.</i></span>
<img width="100%" alt="image" src="https://github.com/user-attachments/assets/f049b19d-7a47-4d51-b36c-5fce7dfbc13d" />
<hr>
<h4>thuglyfe.log</h4>
<span><i>Lists the file permissions "RW" and the contents of the file. This file shows when the environment was setup, when the ssh brute force attempt was simulated, and the malicious binary deployment.</i></span>
<img width="100%" alt="image" src="https://github.com/user-attachments/assets/ed113de2-fafc-49f5-b1a1-2be9dff3bf70" />
<hr>
<h4>config.dat</h4>
<span><i>This document holds the contents of the basic system information. its a generic ubuntu Linux box created September 29th.</i></span>
<img width="100%" alt="image" src="https://github.com/user-attachments/assets/86de6b67-2eb4-448a-a978-37c243289963" />
<hr>
<h4>network.dat</h4>
<span><i>This file would typically hold IP configuration information. Given it was run in a podman instance, it does not have a networking interface.</i></span>
<img width="100%" alt="image" src="https://github.com/user-attachments/assets/cab0b13d-222f-4d32-a805-b624dd68716b" />
<hr>
<h4>connections.dat</h4>
<span><i>This section would typically house the networking information such as local and remote connections as well as active ports. this is empty due to being in a podman instance</i></span>
<img width="100%" alt="image" src="https://github.com/user-attachments/assets/a9cfc2de-532f-4e1e-88a7-48830ce08d70" />
<hr>
<h4>userlist.dat</h4>
<span><i>This lists all of the current user accounts on the system prior to the implementation of the malicious user account.</i></span>
<img width="100% alt="image" src="https://github.com/user-attachments/assets/880384f8-e307-453b-b305-cb3c6f0e3803" />
<hr>
<h4>accounts.dat</h4>
<span><i>This shows the user accounts as well as their respective home directory locations.</i></span>
<img width="100%" alt="image" src="https://github.com/user-attachments/assets/81676dd0-4f34-4c46-8b72-af5c87c75b84" />
<hr>
<h4>services.dat</h4>
<span><i>When run within the podman instance it shows</i></span>
<img width="100%" alt="image" src="https://github.com/user-attachments/assets/cd5d1a97-d8f4-4b84-aac0-4768069bf6f0" />
<hr>
<h4>cronjobs.dat</h4>
<span><i>When run within the podman instance it shows</i></span>
<img width="100%" alt="image" src="https://github.com/user-attachments/assets/6a2d02d3-29ea-4209-8485-1bf0434311d4" />
<hr>
<h4>startup.dat</h4>
<span><i>When run within the podman instance it shows</i></span>
<img width="595" height="119" alt="image" src="https://github.com/user-attachments/assets/71c813ab-7e9c-4da9-92ec-d88ecac7f9dd" />
<hr>
<h4>packages.dat</h4>
<span><i>Shows all currently install packages</i></span>
<img width="100%" alt="image" src="https://github.com/user-attachments/assets/2f953f23-a106-4fa1-aa56-ca87a1004080" />
<hr>
<h4>autorun.dat</h4>
<span><i>When run within the podman instance it shows</i></span>
<img width="100%" alt="image" src="https://github.com/user-attachments/assets/29dbb455-c836-4800-a859-6a53e4507ff6" />
<hr>
<h4>data.txt</h4>
<span><i>When run within the podman instance it shows Nothing</i></span>
<img width="100%" alt="image" src="https://github.com/user-attachments/assets/ebeae58d-1b59-4379-b3ab-dbd5093b2183" />
<hr>
<h4>ASEFA item proof</h4>
<span><i></i></span>
<img width="100%" alt="image" src="https://github.com/user-attachments/assets/4a0391e1-b208-40ed-ade1-908234e54f7a" />
