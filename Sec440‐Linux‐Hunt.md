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
<h5>thuglyfe.service</h5>
<span><i></i></span>
<h5>thuglyfe.log</h5>
<span><i></i></span>
<h5>config.dat</h5>
<span><i></i></span>
<h5>network.dat</h5>
<span><i></i></span>
<h5>connections.dat</h5>
<span><i></i></span>
<h5>userlist.dat</h5>
<span><i></i></span>
<h5>accounts.dat</h5>
<span><i></i></span>
<h5>services.dat</h5>
<span><i></i></span>
<h5>cronjobs.dat</h5>
<span><i></i></span>
<h5>startup.dat</h5>
<span><i></i></span>
<h5>packages.dat</h5>
<span><i></i></span>
<h5>autorun.dat</h5>
<span><i></i></span>
<h5>data.txt</h5>
<span><i></i></span>