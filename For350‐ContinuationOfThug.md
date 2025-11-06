<DOCTYPE html>
<head></head><body>
<h3>This forensic analysis compares two system audits: a baseline audit (SystemAudit-prior.csv) 
taken before malware execution and a post-infection audit (SystemAudit.csv) taken after running 
"thug_simulator.exe". The investigation reveals sophisticated malware behavior combining 
persistence mechanisms with aggressive anti-forensics techniques designed to conceal the attack.</h3><br>
<h3><b>KEY FINDINGS:</b></h3>
<span><i><b>Known THUG.Lyfe Malware:  </b></i></span>
<ul><li>svchost.exe (MD5: 5207fe630502c3ff2515dd49683c9b2e) - Masquerading as legitimate Windows 
service </li>
<li>SecurityAdvisory.docm - Malicious document</li>
<li>FrontPage.jpg - Suspicious image file</li></ul>
<span><i><b>System Activity:</b></i></span>
<ul><li>User Activity Concealment: 35 recent file shortcuts cleared </li>
<li>Persistence Established: 2 registry keys modified, 1 scheduled task created </li>
<li>Privilege Escalation: 2 administrative accounts created with hardcoded passwords </li>
<li>Service Manipulation: 6 legitimate Windows services activated for camouflage </li>
<span><i><b>Created Files: [C:\Users\All Users\*]</b></i></span>
<ul>
<li>account.dat</li>
<li>apps.dat</li>
<li>autorun.dat</li>
<li>config.dat</li>
<li>connections.dat</li>
<li>dns.dat</li>
<li>jobs.dat</li>
<li>network.dat</li>
<li>services.dat</li>
<li>userlist.dat</li></ul><br>
<span><b><i>ASSESMENT</i></b>: The attack demonstrates advanced threat actor capabilities with a clear focus on 
persistence, privilege escalation, and evidence destruction. The comprehensive anti-forensics measures 
indicate awareness of digital forensic techniques and deliberate attempts to evade detection and analysis.</span>
<h3><b>Original Evidence:</b></h3>
<span>The evidence which had been provided to me has the following data </span>
<table><tr><th>File</th><th>MD5 Hash</th></tr>
<tr><td>data1.bin</td><td>92910b8ec24ace49e3a6eecf3670ff57 </td></tr>
<tr><td>data2.bin</td><td>5207fe630502c3ff2515dd49683c9b2e</td></tr>
<tr><td>data3.bin</td><td>7fd126c4884e6d837e2ba80208163cfe </td></tr>
<tr><td>data4.bin</td><td>6a2366799b5474a70e782666fb074e9f </td></tr>
<tr><td>thug_simulator.exe</td><td>5682fbfe820380bb5ffcba682eacbc0a</td></tr>
<tr><td>thuglyfe.zip</td><td>b2662574a0ea125347cdab991829a913</td></tr></table>
<br><hr>
<h3><b>Analysis By Categories</b></h3>
<hr>
<h4><b><i>WINDOWS SERVICES</i></b></h4>
<span> Items Found 7 </span>
<span> Priority: High </span>
<span> Location: System Services && Tasks </span><br>
<p><b><i>Description</i></b></p>
<span>Six Windows services changed from 'Stopped' to 'Running' between audits. These are 
legitimate system services that typically start during Windows updates or maintenance activities. 
Under the context of these turning on following the installation of malware, there are a few 
potential reasons. Malware can hide inside legitimate processes so they don't get flagged by 
security software. The way in which this had been found was by comparing the services labeled 
on and those labeled off in the  There was also a malicious task which had been created. The 
services changed are as follows: </span>
<p><b><i>Task Created:</i></b></p><ul>
<li>WindowsUpdateCheck scheduled task</li></ul><br>
<p><i><b>Services Changed:</b></i></p><ul>
<li> “Capability Access Manager Service”</li>
<li> “Client License Service”</li>
<li> “Microsoft Password Container”</li>
<li> “Program Compatibility Assistant Server”</li>
<li> “Windows Backup”</li>
<li> “Windows Modules Installer”</li>
<p>While the Services themselves may be unrelated to this specific malware strain, which is part of 
the THUG.lyfe campaign, it is still notable and requires explanation. Below are outputs of each 
individual service prior to the execution of the malware.</p>
<img width="703" height="670" alt="image" src="https://github.com/user-attachments/assets/28906c5f-ac7c-439b-8e5d-d118bd1cd47d" />
<img width="705" height="347" alt="image" src="https://github.com/user-attachments/assets/7c1a48cb-a554-486d-9fc1-ca1bd2551f28" />
<p>Following the Execution of the malware the previous services were changed from “Stopped” to 
“Running. Below are images of the Post-execution SystemAudit.csv document. </p>
<img width="701" height="524" alt="image" src="https://github.com/user-attachments/assets/6e2a443a-57ad-463a-b2ac-9041adcf4d11" />
<img width="688" height="581" alt="image" src="https://github.com/user-attachments/assets/5dcdd5a0-afd9-4949-9397-78877bffb7a1" />
<p><b><i>Conclusion</i></b></p>
<span>All of the services which have been enabled are all legitimate Microsoft programs, as such this 
could simply not be malicious. However, it is good to note as these services can be used by 
malware in order to hide. The task created is a file which runs a malicious “svchost.exe” program 
under a malicious folder which had been created “C:\ProgramData\SecurityUpdate\” . The fact 
that both the folder and the svchost instance are obfuscated shows malicious intent.</span>
<br>
<h4>Users & Groups:</h4>
<span> Items Found: 2 </span>
<span> Priority: HIGH</span>
<span> Location: User Groups and Local Users </span>
<br><p><b><i>Description:</i></b>
<span>Between the Audits which have occurred, two users were created and both  have two sets of 
group permissions. Below are the users created by this THUG.lyfe campaign the user and group 
memberships were located through the use of the FindContent.ps1 script while the passwords 
could be located using ProcExp.exe. </span>
<table><tr>
<th>Created User:</th>
<th>Password:</th>
<th>Group Membership:</th>
</tr><tr>
<td> Administators </td>
<td> Secur1ty@2025  </td>
<td> Users, Administators  </td>
</tr><tr>
<td> SYSTEM_SERVICE  </td>
<td> SVC@Admin99  </td>
<td> Users, Administators </td>
</tr></table>
<img width="697" height="448" alt="image" src="https://github.com/user-attachments/assets/a49ff173-50c7-4968-81fa-fe2eddad4e09" />
<table><tr><td>
An Image depicting the Administrative User accounts through Velociraptor. This was collected 
using the “Windows.Sys.AllUsers” filter in Velociraptor. This shows the malicious 
Administrators account and the malicious SYSTEM_SERVICE account. 
</td></tr></table>
<t4>Registry Keys:</t4>
<span>Item Found: 2</span>
<span>Priority: High</span>
<span>Location: Registry [HKCU]</span>
<p><b><i>Description:</i></b></p>
<span>Two registry keys were edited for the purpose of establishing persistence. Both Registry keys 
that were edited now point to a malicious Svchost created by the THUG.lyfe malware. This was 
created for persistence. </span>
<table><tr><th>Registry Key</th><th>Registry Location</th><th>Data</th></tr>
<tr><td>WindowsDefender</td>
<td> Computer\HKEY_CURRENT_USER\Software
 \Microsoft\Windows\CurrentVersion\Run </td>
<td>C:\ProgramData\SecurityUpdat
 e\svchost.exe </td>
</tr>
<tr><td>SYSTEM_SERVICE</td>
<td>Computer\HKEY_CURRENT_USER\Software
 \Microsoft\Windows\CurrentVersion\RunOnce</td>
<td>C:\ProgramData\SecurityUpdat
 e\svchost.exe </td>
<img width="588" height="420" alt="image" src="https://github.com/user-attachments/assets/1f12c6ce-0e06-4a3e-b9a7-b74af552bbec" />
<table><tr><td>A “svchost.exe” file was created under “C:\ProgramData\SecurityUpdate” with a creation time of 
2025-10-26T04:02:52.2257329Z. This was following the running of the THUG.lyfe malware. The 
MD5 Hash of this file “5207fe630502c3ff2515dd49683c9b2e” matches the MD5 hash for the 
Image_Downloader.exe present in the “Searching For Thug Behavior Change”.</td></tr></table><br>
<h4><b><i>Malware Files:</i></b></h4>
<span>Items Found: 3</span>
<span>Priority: HIGH</span>
<span>Location: Registry [HKCU]</span>
<p><b><i>Description:</i></b></p>
<span>Three malicious files were located. These files being svchost.exe, SecurityAdvisory.docm, and 
frontpage.jpg. All of these files have matching md5 hashes to the files located in the original 
security report. As such this confirms the threat actor is “THUG.lyfe”. </span>
<table><tr><th>File:</th><th>File Location</th><th>MD5</th></tr>
<tr><td>svchost.exe</td>
<td>C:\Users\All Users\SecurityUpdate</td>
<td>5207fe630502c3ff2515dd49683c
 9b2e</td></tr>
<tr><td>SecurityAdvisory.docm</td>
<td>C:\Users\IEUser\Documents </td>
<td>92910b8ec24ace49e3a6eecf3670f
 f57 </td></tr>
<tr><td>frontpage.jpg</td>
<td>C:\Users\public\pictures\ </td>
<td>6a2366799b5474a70e782666fb07
 4e9f </td></tr>
</table><br>
<h4><b><i>.dat File Creation</i></b></h4>
<span>Items Found: 10</span>
<span>Priority: Low</span>
<span>Location: C:\Users\All Users</span>
<span> The ThugLyfe Malware does host and network information enumeration. By understanding how 
the system works at a fundamental level, the malware can often adapt to new paths. All of the 
files are non-dangerous following the actual malware having been run. Immediate removal of 
these files is recommended for system functionality and security reasons. </span>
<table><tr><th>File:</th><th>Creation Time</th><th>Purpose</th></tr>
<tr><td>accounts.dat</td>
<td>10/25/2025 9:06:04 </td>
<td></td></tr>
<tr><td></td>
<td>10/25/2025 9:06:04 </td>
<td></td></tr>
<tr><td></td>
<td></td>
<td></td></tr>
<tr><td></td>
<td></td>
<td></td></tr>
<tr><td></td>
<td></td>
<td></td></tr>
<tr><td></td>
<td></td>
<td></td></tr>
<tr><td></td>
<td></td>
<td></td></tr>
<tr><td></td>
<td></td>
<td></td></tr>
<tr><td></td>
<td></td>
<td></td></tr>







<table><tr><th>File:</th><th>File Location</th><th>MD5</th></tr>
<tr><td></td>
<td></td>
<td></td></tr>
<tr><td></td>
<td></td>
<td></td></tr>
<tr><td></td>
<td></td>
<td></td></tr>
<tr><td></td>
<td></td>
<td></td></tr>
<tr><td></td>
<td></td>
<td></td></tr>
<tr><td></td>
<td></td>
<td></td></tr>
<tr><td></td>
<td></td>
<td></td></tr>
<tr><td></td>
<td></td>
<td></td></tr>
<tr><td></td>
<td></td>
<td></td></tr>


















</body>