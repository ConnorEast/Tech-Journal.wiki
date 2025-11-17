<html><body>
<h3>Transfering the malware</h3>
<span>I had to enable ssh on my linux host and then transfer the file to the samples folder.</span>
<img width="100%" alt="image" src="https://github.com/user-attachments/assets/59fd386e-b6e7-48a1-9309-83d9bca9c033" />
<img width="100%"  alt="image" src="https://github.com/user-attachments/assets/c4f2f345-a06a-44cf-a36c-90f08266f71f" />
<br><hr>
<h3>LTrace Command:</h3>
<span>I first ran "bash linux_malware_analysis_container.sh samples/sample1" which opens up a remote podman instance for dynamic analysis</span>
<img width="100%" alt="image" src="https://github.com/user-attachments/assets/5593eebf-3005-41e3-ba0a-d7203bb78dea" />
<br>
<span>I then ran the Ltrace command</span>
<img width="801" height="635" alt="image" src="https://github.com/user-attachments/assets/2b8ee6b0-d75a-4b23-8d77-c3296b461256" />
<br>
<span>I then copied both the output of the raw ltrace output and the behavioral report to my main device. I opened a terminal with "CNTR + ALT +F3" and ran the following command syntax to copy the files "podman cp [podmanID]:/tmp/ltrace_analysis/[FILENAME].txt [FileName].txt"</span>
<img width="1425" height="131" alt="image" src="https://github.com/user-attachments/assets/a54402ca-2d0e-477b-830a-6251a5101f76" />
<img width="891" height="148" alt="image" src="https://github.com/user-attachments/assets/f9b73793-4f96-4701-a420-cb0b5d823df3" />















</body></html>