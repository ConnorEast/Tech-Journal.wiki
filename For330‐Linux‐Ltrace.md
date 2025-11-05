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
<pre>   ~~~ git clone [INSERT-REPOSITORY]</pre>

Begin the testing process for the sample
<pre>   ~~~ bash linux_malware_analysis_container samples/test_malware_simulator</pre>

Use the Ltrace command
<pre>   ~~~ ltrace-full samples/test_malware_simulator</pre>
<img width="796" height="381" alt="image" src="https://github.com/user-attachments/assets/15922b9a-6e2b-45f4-bb29-1a62fb10f8b2" />
<br><hr>
<h3>Contents of ltrace_behavior file</h3>
<img width="996" height="328" alt="image" src="https://github.com/user-attachments/assets/60856b23-c1e9-4189-99da-10cf0dae71de" />
<table>
<tr><th>Lines</th><th>Meaning</th></tr>
<tr><td>Example 1: fwrite("@reboot /tmp/test_script.sh\n", 1, 28, 0x60b6dbfc56b0)</td><td>
<ul>
<li><b><i>fwrite</i></b>: Writes content to a file/</li>
<li><b><i>"@reboot /tmp/test_script.sh\n"</i></b>: The string to be written/</li>
<li><b><i>1</i></b>: the size of each element/</li>
<li><b><i>28</i></b>: The number of items to write.</li>
<li><b><i>0x60b6dbfc56b0</i></b>: The file pointer</li>
</ul>
</td></tr>
<tr><td>[none] puts(" [+] Created Executable Script: /tmp/test_script.sh") = 53</td><td>
<ul>
<li><b><i>Output</i></b>: This script prints a success message to stdout.</li>
</ul>
</td></tr>
<tr><td>[none] chmod("/tmp/test_script.sh", 0755...) = 0</td><td>
<ul>
<li><b><i>chmod</i></b>: used to change read write and execute permissions.</li>
<li><b><i>/tmp/test_script.sh</i></b>: The file path</li>
<li><b><i>0755</i></b>: The permission mode (rwxr-xr-x)</li>
<li><b><i>0</i></b>: Return value indicating success</li>
</ul>
</td></tr>
<tr><td>[none] fopen("/tmp/test_script.sh", "w"...) = 0x60b6dbfc56b0</td><td>
<ul>
<li><b><i>fopen</i></b>: Opens a file</li>
<li><b><i>"/tmp/test_script.sh"</i></b>: The file path</li>
<li><b><i>W</i></b>: opens the file in write mode</li>
<li><b><i>0x60b6dbfc56b0</i></b>: The file pointer returned</li>
</ul>
</td></tr>
</table>
<img width="880" height="155" alt="image" src="https://github.com/user-attachments/assets/9bcc2fa5-5496-4ccd-bfa3-587c9d0e3189" />
<table>
<tr><th>Lines</th><th>Meaning</th></tr>
<tr><td>Example 1: fopen("/tmp/.bashrc_test", "W"...)</td><td>
<ul><li><b><i>fopen</i></b>: Opens a file</li>
<li><b><i>"/tmp/.bashrc_test"</i></b>: The file to open</li>
<li><b><i>W</i></b>:The file will be opened with write permissions</li>
</td></tr>
<tr><td>fopen("/tmp/.bashrc_test", "W"...) = 0x60b6dbfc56b0</td><td>
<ul><li><b><i>fopen</i></b>: Opens a file</li>
<li><b><i>"/tmp/.bashrc_test"</i></b>: The file to open</li>
<li><b><i>W</i></b>:The file will be opened with write permissions</li>
<li><b><i>0x60b6dbfc56b0</li>: The file saved location</ul>
</td></tr>
</table>
<img width="881" height="126" alt="image" src="https://github.com/user-attachments/assets/b40fdc89-984f-44b3-b5d3-2b9e59e6bb9c" />
<table>
<tr><th>Lines</th><th>Meaning</th></tr>
<tr><td>Example 1: fopen("/tmp/.test.service", "W"...)</td><td>
<ul><li><b><i>fopen</i></b>: Opens a file</li>
<li><b><i>"/tmp/.test.service"</i></b>: The file to open</li>
<li><b><i>W</i></b>:The file will be opened with write permissions</li>
</td></tr>
<tr><td>fopen("/tmp/.test.service", "W"...) = 0x60b6dbfc56b0</td><td>
<ul><li><b><i>fopen</i></b>: Opens a file</li>
<li><b><i>"/tmp/.test.service"</i></b>: The file to open</li>
<li><b><i>W</i></b>:The file will be opened with write permissions</li>
<li><b><i>0x60b6dbfc56b0</li>: The file saved location</ul>
</td></tr>
</table>
<img width="938" height="141" alt="image" src="https://github.com/user-attachments/assets/9ebf452a-96d6-4612-9191-78bb9321dfef" />
<table>
<tr><th>Lines</th><th>Meaning</th></tr>
<tr><td>Example 1: fopen("/tmp/crontab_test", "W"...)</td><td>
<ul><li><b><i>fopen</i></b>: Opens a file</li>
<li><b><i>"/tmp/crontab_test"</i></b>: The file to open</li>
<li><b><i>W</i></b>:The file will be opened with write permissions</li>
</td></tr>
<tr><td>fopen("/tmp/.test.service", "W"...) = 0x60b6dbfc56b0</td><td>
<ul><li><b><i>fopen</i></b>: Opens a file</li>
<li><b><i>"/tmp/crontab_test"</i></b>: The file to open</li>
<li><b><i>W</i></b>:The file will be opened with write permissions</li>
<li><b><i>0x60b6dbfc56b0</li>: The file saved location</ul>
</td></tr>
</table>
<img width="889" height="94" alt="image" src="https://github.com/user-attachments/assets/8ecddedc-7581-4bc9-96a0-b8334c8cace5" />
<table>
<tr><th>Lines</th><th>Meaning</th></tr>
<tr><td>[None] unlink("/tmp/temp_data.dat"...) = 0</td><td>
<ul>
<li><b><i>unlink</i></b>: Deletes a file from a filesystem.</li>
<li><b><i>/tmp/temp_data.dat</i></b>: The file being removed.</li>
<li><b><i>0</i></b>: The returned value indicating success.</li>
</ul></td></tr>
</table>
<img width="877" height="153" alt="image" src="https://github.com/user-attachments/assets/5f11b551-6c48-4817-9991-50a3acbbf5e9" />
<table>
<tr><th>Lines</th><th>Meaning</th></tr>
<tr><td>[None] fopen("/var/tmp/cache.dat", "w"...) = 0x60b6dbfc56b0</td><td>
<ul>
<li><b><i>fopen</i></b>: opens a file.</li>
<li><b><i>/var/tmp/cache.dat</i></b>: The file to be opened</li>
<li><b><i>W</i></b>: Allows for Write</li>
<li><b><i>0x60b6dbfc56b0</i></b>: Location of saved data</li>
</ul></td></tr>
<tr><td>[None] unlink("/var/tmp/cache.dat"...) = 0</td><td>
<ul>
<li><b><i>unlink</i></b>: Deletes a file from a filesystem.</li>
<li><b><i>/var/tmp/cache.dat</i></b>: The file being removed.</li>
<li><b><i>0</i></b>: The returned value indicating success.</li>
</ul></td></tr>
</table>
<img width="881" height="457" alt="image" src="https://github.com/user-attachments/assets/9d1d6edf-c742-44c3-ae6b-952f99caf8c2" />
<table>
<tr><th>Lines</th><th>Meaning</th></tr>
<tr><td>[None] fopen("/tmp/test_file", "w"...) = 0x60b6dbfc56b0</td><td>
<ul>
<li><b><i>fopen</i></b>: Opens a file</li>
<li><b><i>/tmp/test_file</i></b>: The file path</li>
<li><b><i>"w"</i></b>: The mode (write mode, creates or truncates file)</li>
<li><b><i>0x60b6dbfc56b0</i></b>: The file pointer returned</li>
</ul></td></tr>
<tr><td>[None] puts(" [+] File Write: /tmp/test_file"...) = 37</td><td>
<ul>
<li><b><i>Output</i></b>: Prints a string to the test_file and returns 37.</li>
</ul></td></tr>
<tr><td>[None] access("/tmp/test_file", "0") = 0</td><td>
<ul>
<li><b><i>access</i></b>: Checks file accessibility/existence</li>
<li><b><i>/tmp/test_file</i></b>: The file path to check</li>
<li><b><i>0</i></b>: Checks if file exists</li>
<li><b><i>0</i></b>: Returns that the file exists</li>
</ul></td></tr>
<tr><td>[None] chmod("/tmp/test_file", "0644"...) = 0</td><td>
<ul>
<li><b><i>chmod</i></b>: Changes file permissions</li>
<li><b><i>/tmp/test_file.txt</i></b>: The file path</li>
<li><b><i>0644</i></b>: The permission mode (rw-r--r--)</li>
<li><b><i>0</i></b>: Return value indicating success</li>
</ul></td></tr>
<tr><td>[None] rename("/tmp/test_file", "/tmp/test_renamed"...) = 0</td><td>
<ul>
<li><b><i>rename</i></b>:Renames/moves a file</li>
<li><b><i>/tmp/test_file.txt</i></b>: The original file</li>
<li><b><i>/tmp/test_renamed.tx</i></b>: The file path to the new file</li>
<li><b><i>0</i></b>: Return value indicating success</li>
</ul></td></tr>
</table>
<img width="902" height="69" alt="image" src="https://github.com/user-attachments/assets/0c93a0c6-51c1-4e4a-909c-40ea29e73ad5" />
<table>
<tr><td>[None] rename("/tmp/test_file", "/tmp/test_renamed"...) = 0</td><td>
<ul>
<li><b><i>rename</i></b>:Renames/moves a file</li>
<li><b><i>/tmp/test_file.txt</i></b>: The original file</li>
<li><b><i>/tmp/test_renamed.tx</i></b>: The file path to the new file</li>
<li><b><i>0</i></b>: Return value indicating success</li>
</ul></td></tr>
</table>
<img width="855" height="113" alt="image" src="https://github.com/user-attachments/assets/a9a68ca0-aefb-4e78-b72a-f3f37abb75d4" />
<table>
<tr><th>Lines</th><th>Meaning</th></tr>
<tr><td></td><td>
<ul>
<tr><td></td><td>
<ul>
<li><b><i></i></b>:</li>
<li><b><i></i></b>:</li>
<li><b><i></i></b>:</li>
</ul></td></tr>
<tr><td></td><td>
<ul>
<li><b><i></i></b>:</li>
<li><b><i></i></b>:</li>
<li><b><i></i></b>:</li>
</ul></td></tr>
<table>
<img width="649" height="299" alt="image" src="https://github.com/user-attachments/assets/370acebe-2b42-4cd9-a053-9eea269719d9" />
<table>
<tr><th>Lines</th><th>Meaning</th></tr>
<tr><td></td><td>
<ul>
<tr><td></td><td>
<ul>
<li><b><i></i></b>:</li>
<li><b><i></i></b>:</li>
<li><b><i></i></b>:</li>
</ul></td></tr>
<tr><td></td><td>
<ul>
<li><b><i></i></b>:</li>
<li><b><i></i></b>:</li>
<li><b><i></i></b>:</li>
</ul></td></tr>
<table>
<img width="838" height="463" alt="image" src="https://github.com/user-attachments/assets/a03d1e77-a14b-46a1-8379-82c96ddc2068" />
<table>
<tr><th>Lines</th><th>Meaning</th></tr>
<tr><td></td><td>
<ul>
<tr><td></td><td>
<ul>
<li><b><i></i></b>:</li>
<li><b><i></i></b>:</li>
<li><b><i></i></b>:</li>
</ul></td></tr>
<tr><td></td><td>
<ul>
<li><b><i></i></b>:</li>
<li><b><i></i></b>:</li>
<li><b><i></i></b>:</li>
</ul></td></tr>
<table>

<img width="819" height="387" alt="image" src="https://github.com/user-attachments/assets/26fe5e91-2d59-4ee5-bc5f-43f6731aa2aa" />
<img width="825" height="229" alt="image" src="https://github.com/user-attachments/assets/1dc30256-055a-455a-bceb-352b83ada42d" />
<h3>Copy ltrace_behavior file to host</h3>

<h3>Deliverables</h3>
<img width="370" height="285" alt="image" src="https://github.com/user-attachments/assets/1675b626-92bf-4989-9733-ee0e594ea2cb" />
<pre>Shows the files which are still present on the system</pre><br><hr>

<h3>Copying file</h3>
<img width="932" height="226" alt="image" src="https://github.com/user-attachments/assets/ea28ea1b-d790-4841-a8ff-59d937c0afaf" />
<pre>With the box open, select "CNTR + ALT +F3" in order to open a new terminal.</pre>
<img width="1446" height="331" alt="image" src="https://github.com/user-attachments/assets/694a8a0e-0b43-4ae9-8f42-660970afbed4" />
<pre>Run the command "podman cp [podmanID]:/tmp/ltrace_analysis/[FILENAME].txt trace_analysis.txt"</pre>
<img width="1091" height="1065" alt="image" src="https://github.com/user-attachments/assets/6af79a89-3ee5-4182-a223-625cc4c92b63" />
<pre>cat the file to confirm the output is correct.</pre><br><hr>
