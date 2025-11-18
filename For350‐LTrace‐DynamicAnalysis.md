<html><body>
<h3>Transfering the malware</h3>
<pre> I had to enable ssh on my linux host and then transfer the file to the samples folder.</pre>
<img width="100%" alt="image" src="https://github.com/user-attachments/assets/59fd386e-b6e7-48a1-9309-83d9bca9c033" />
<img width="100%"  alt="image" src="https://github.com/user-attachments/assets/c4f2f345-a06a-44cf-a36c-90f08266f71f" />
<br><hr>
<h3>LTrace Command:</h3>
<pre>I first ran "bash linux_malware_analysis_container.sh samples/sample1" which opens up a remote podman instance for dynamic analysis</pre>
<img width="100%" alt="image" src="https://github.com/user-attachments/assets/5593eebf-3005-41e3-ba0a-d7203bb78dea" />
<br>
<pre>I then ran the Ltrace command</pre
<img width="801" height="635" alt="image" src="https://github.com/user-attachments/assets/2b8ee6b0-d75a-4b23-8d77-c3296b461256" />
<br>
<pre>I then copied both the output of the raw ltrace output and the behavioral report to my main device. I opened a terminal with "CNTR + ALT +F3" and ran the following command syntax to copy the files 
~~~ "podman cp [podmanID]:/tmp/ltrace_analysis/[FILENAME].txt [FileName].txt"</pre>
<img width="1425" height="131" alt="image" src="https://github.com/user-attachments/assets/a54402ca-2d0e-477b-830a-6251a5101f76" />
<img width="891" height="148" alt="image" src="https://github.com/user-attachments/assets/f9b73793-4f96-4701-a420-cb0b5d823df3" />
<br><hr><br>
<h3>Browmal Testing:</h3>
<img width="563" height="274" alt="{12226367-F2ED-4EC3-A723-183D8889A119}" src="https://github.com/user-attachments/assets/e042b3aa-8586-4542-b847-b61f7ac98743" />
<img width="1384" height="828" alt="{A050FD66-6FD6-40EA-8AC9-72DE3A315633}" src="https://github.com/user-attachments/assets/dc5134bc-723c-4cd5-8d19-5c8c41ebeac2" />
<pre>MD5:
SHA1:
Sha256:
SSDeep:

File Entopy: 6.2642
Sections: 31
</pre>














</body></html>