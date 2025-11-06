<h2>Lab Setup</h2>
Install Podman:
<pre>   ~~~ sudo apt install podman</pre>

Edit "/etc/containers/registry.conf" and add:
<pre>   ~~~ unqualified-search-registries = ["docker.io"]</pre>

Install python3-pip and podman-compose:
<pre>   ~~~ sudo apt install python3-pip</pre>
<pre>   ~~~ pip install podman-compose</pre>

Install malware sample using git:
<pre>   ~~~ sudo apt install git</pre>
<pre>   ~~~ git clone [[INSERT-REPOSITORY]](https://github.com/thedunston/LinuxContainerAnalysis)</pre>

Get the malware:
<pre> ~~~ wget https://research.cyfidant.com/thuglyfeLinux.zip</pre>
<pre> ~~~ unzip thuglyfeLinux.zip </pre> 
<pre> cd thuglyfeLinux </pre>

Begin the testing process for the sample
<pre>   ~~~ bash linux_malware_analysis_container samples/thuglyfe/thug_simulator</pre>

Use the Ltrace command
<pre>   ~~~ ltrace-full samples/thuglyfe/thug_simulator</pre>