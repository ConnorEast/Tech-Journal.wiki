<!DOCTYPE html>
<html><head></head><body>
<h3>IPMI Access</h3>
<img width="100%" alt="{91748C2D-3DFD-472A-968A-7F1886D2DCA8}" src="https://github.com/user-attachments/assets/a58b4b6e-b8c1-4eba-92c8-b5104987be31" />
<table><tr><td><p>The IPMI [Intelligence Platform Management Interface] is most closely corelated with the IDRAC [Intergrated Dell Remote access controller.]</p></td></tr></table><br><hr>
<h3>Uninstalling ESXI</h3>
<img width="100%" src="https://github.com/user-attachments/assets/95301406-3e74-4bb7-baed-4cd7580b9cfe" />
<table><tr><td>First I needed to uninstall the previous ESXI using Gpart.</td></tr></table>
<img width="100%" src="https://github.com/user-attachments/assets/59bef386-49a5-41fa-9c47-6cae8763f8f5" />
<img width="100%" src="https://github.com/user-attachments/assets/8e18a8b2-ed2f-4ee8-9a92-7fa6778ce67e" />
<table><tr><td>I deleted all stored data on the server as the previous ESXI installation had not been wiped by the previous owner at the end of the prior semester. This took me approximately 30 minutes of waiting.</td></tr></table>
<br><h3>Installing ESXI</h3>
<img width="100%" src="https://github.com/user-attachments/assets/12e9cc85-0a67-466b-b936-630d7d7fc506" />
<img width="100%" src="https://github.com/user-attachments/assets/3f473b8f-47ab-4775-8365-55992d4b29a0" />
<img width="100%" src="https://github.com/user-attachments/assets/18519a3a-cbff-421d-90b8-32579c1d911d" />
<img width="100%" src="https://github.com/user-attachments/assets/510c4c47-92fa-4a8e-bc50-a80cbdf999bd" />
<img width="100%" src="https://github.com/user-attachments/assets/caad676d-ce9c-4fd6-bc81-55474aa04968" />
<img width="100%" src="https://github.com/user-attachments/assets/23e6c877-13dd-4cbb-a83b-22d491371cc6" />
<table><tr><td>I loaded up the boot menu after installing the ESXI installer onto a flash drive and attaching it to server 6. From there I selected the Micron drive to be my main server hardware storage and confirmed the installation process. The username being that of my root and my password being the same for both IPMI and ESXI.</td></tr></table><br><hr>
<h3><a href="https://docs.google.com/spreadsheets/d/1l3XGh3CzE91iUslh7hnwOx2Mx2MJijMsYAfMc1RCVd4/edit?gid=0#gid=0">MGMT Network Configuration</a></h3>
<img width="100%"  src="https://github.com/user-attachments/assets/abc46eab-630e-427f-9555-dbd498f95a3a" />
<img width="100%"  src="https://github.com/user-attachments/assets/e6cf7e84-a40c-4069-a195-25ec8618a753" />
<img width="100%"  src="https://github.com/user-attachments/assets/a954d575-021c-4d66-9b62-dc1feb67b06c" />
<img width="100%"  src="https://github.com/user-attachments/assets/3745a985-e582-434e-b963-6206ed6dbbbb" />
<img width="100%"  src="https://github.com/user-attachments/assets/55c40364-0aba-4bb9-ba64-caa53658ffeb" />
<img width="100%" src="https://github.com/user-attachments/assets/707cac19-8fa3-45fc-bcf7-93750c1de155" />
<table><tr><th>Username</th><th>Password:</th></tr>
<tr><td>root</td><td>Same as typical except entirely lowercase.</td></tr>



<table><tr><td>I used the networking table we were given and set a static IP for my ESXI host. Its DNS pointing towards internal DNS servers. I then logged into my ESXI host and began to continue down the required steps.</td></tr></table><br><hr>
<h3>Create New Datastore</a></h3>
<img width="1279" height="309" alt="{387C4A51-06BD-4EAC-967F-8F3626FAA584}" src="https://github.com/user-attachments/assets/baf338b3-8460-495b-ab38-ea554212be7d" />
<img width="927" height="300" alt="{D301851D-AE64-42DF-8BE5-48DCFD8795FC}" src="https://github.com/user-attachments/assets/93bd58de-e311-4393-b0a7-78e0dc81e1c3" />
<img width="934" height="320" alt="{5309F806-02D1-4C37-BC0A-AC3859966AB3}" src="https://github.com/user-attachments/assets/d1188845-5380-4d9a-bf13-f7815fe3c0fe" />
<img width="936" height="593" alt="{C7D2D34C-AC4D-4BB2-9AA5-A299D8FB2BEB}" src="https://github.com/user-attachments/assets/e21bbf80-e60d-4c37-a153-d8c4951ef2fa" />
<img width="938" height="593" alt="{CB9E064A-FB61-4ACE-8E0F-A559718FA57B}" src="https://github.com/user-attachments/assets/dbb2d71a-b32c-4c3c-a4df-28dada9e4815" />
<img width="564" height="194" alt="{C5BB286B-DDF4-4028-BF3E-92ADCC07944C}" src="https://github.com/user-attachments/assets/6de5d990-0733-4ad9-9f0a-a2a547d13d8c" />
<img width="1267" height="283" alt="{D6975472-0B8D-4CC6-8F67-998B5A5DBDF7}" src="https://github.com/user-attachments/assets/4d6679f1-71fa-4df7-8b8a-592963d82558" />
<table><tr><td>I went to "storage > New Datastore" and used the base VMFS datastore creation and the 900GB drive as storage. There were no issues of vm usage as I had to completely wipe the server previously.</td></tr></table><br><hr>
<h3>Install ISOs</h3>
<img width="1218" height="679" alt="{276B59EB-87D2-4A85-8540-3F1A9E632590}" src="https://github.com/user-attachments/assets/92fea00a-443a-4135-b5de-e73e10f89bb2" />
<table><tr><td>First Create your isos section as seen above</td></tr></table>
<img width="714" height="492" alt="{FFFE0F2F-A2C3-452B-9920-2E2D69C3D541}" src="https://github.com/user-attachments/assets/173a73a3-efc8-4a23-b9d9-ba34588fa5ac" />
<img width="793" height="314" alt="{290A7280-1798-4CB8-A203-8F3A40D6AD06}" src="https://github.com/user-attachments/assets/a6d23a6d-dbce-420b-b626-0cacb176fd46" />
<img width="1109" height="139" alt="{919C4B46-2EA2-4C22-B02A-E0F23B8A2EE9}" src="https://github.com/user-attachments/assets/53190562-bc5f-4696-9534-0ae71f368423" />
<img width="1024" height="495" alt="{C98F0240-0B30-43DA-B48F-2ABCBC21B54A}" src="https://github.com/user-attachments/assets/090a7cd7-6dee-4bd0-adad-71ecbed654cc" />
<table><tr><td>I used the SCP command to transfer all of my files too the server. This decreased the wait time required for installation as no secondary medium [gui] was required.</td></tr></table><br><hr>
<h3>Firewall Creation</h3>
<img width="1276" height="372" alt="{AB612918-7C77-4CE1-8B22-348F57C6DEFD}" src="https://github.com/user-attachments/assets/6eac133c-f33b-4cf0-8a28-4eb300befe16" />
<img width="937" height="401" alt="{4804BF08-FF74-48EF-B226-518ABC0BE7FB}" src="https://github.com/user-attachments/assets/47543697-dd4d-4e9c-ac44-6fc26c999465" />
<img width="930" height="591" alt="{3086F1D6-C30F-47BC-9349-0AE9C481B9F3}" src="https://github.com/user-attachments/assets/d0cc1e89-e2c0-4c99-8b5f-c0bce3f81136" />
<h3>Virtual Network Creation</h3>
<img width="1265" height="353" alt="{EA2CE445-9C80-4A2A-94AE-70FBF9645AF8}" src="https://github.com/user-attachments/assets/75312aaf-a5e6-4cf0-bae9-068a06da2632" />
<img width="806" height="315" alt="{E195D810-2DDE-4469-92E9-42D4CF75D089}" src="https://github.com/user-attachments/assets/4b21ca2a-9ba7-416b-9587-cca21f5ce371" />
<img width="632" height="558" alt="{AB3DEC35-14A2-4C64-A573-414F7C20D8D8}" src="https://github.com/user-attachments/assets/5b9a57f1-f91b-489c-8731-6240e1f6814a" />
<table><tr><td>The pictures are self explanatory. I created a vyos firewall on the 480-internal network and connected it to the external class net as well.</td></tr></table><br><hr>
<h3>Vyos setup</h3>
<img width="1026" height="776" alt="{F933C007-D09F-43A9-A47A-0D32A9169397}" src="https://github.com/user-attachments/assets/7e76ab43-7331-4aaf-8f0f-11f1fddb67a7" />
<table><tr><td>Below are the commands used for Vyos setup</td></tr></table><br>
<pre>
configure
</pre><br>
<pre>
show interfaces
</pre><br>
<pre>
delete interfaces ethernet eth0 hw-id
</pre><br>
<pre>
delete interfaces ethernet eth1 hw-id
</pre><br>
<pre>
commit
</pre><br>
<pre>
save
</pre><br>
<pre>
set service ssh listen-address 0.0.0.0
</pre><br>
<pre>
commit
</pre><br>
<pre>
save
</pre><br>
<pre>
exit
</pre><br>
<pre>
poweroff
</pre><br>
<pre>
set interfaces ethernet eth0 address 192.168.3.17/24
</pre><br>
<pre>
set protocols static route 0.0.0.0/0 next-hop 192.168.3.250
</pre><br>
<pre>
set interfaces ethernet eth0 description ClassGW
</pre><br>
<pre>
set interfaces ethernet eth1 description CyberLab
</pre><br>
<pre>
set interfaces ethernet eth1 address 10.0.17.2/24 
</pre><br>
<pre>
set system name-server 192.168.4.4
</pre><br>
<pre>
set system name-server 192.168.4.5
</pre><br>
<pre>
set service dns forwarding listen-address 10.0.17.2
</pre><br>
<pre>
set service dns forwarding allow-from 10.0.17.0/24
</pre><br>
<pre>
set service dns forwarding system
</pre><br>
<pre>
set nat source rule 10 source address 10.0.17.0/24
</pre><br>
<pre>
set nat source rule 10 outbound-interface eth0
</pre><br>
<pre>
set nat source rule 10 translation address masquerade
</pre><br>
<pre>
set system host-name 480-fw
</pre><br>
<pre>commit save</pre><br>
<img width="723" height="423" alt="{36174682-F6F1-4CB5-9FE0-AB156143E7AD}" src="https://github.com/user-attachments/assets/fa90f2c3-d98a-42e9-8ffa-37131e984c97" />
<img width="625" height="131" alt="{9DDB491A-ADF5-4CB0-9C2D-BB182EBF2705}" src="https://github.com/user-attachments/assets/844a5f59-eeb1-4097-8ada-ffdf0a127e0f" />
<table><tr><td>The images show proper connectivity.</td></tr></table><br><hr>
<h3>Creating Xubuntu-Wan</h3>
<img width="1268" height="822" alt="{ACA270BA-4382-4274-8EE1-76CCA4E21DDE}" src="https://github.com/user-attachments/assets/eb1626ab-4749-4f05-b55c-6e06fd15fa75" />
<img width="1008" height="660" alt="{A4E65667-D19F-4C33-822D-20281B744CBF}" src="https://github.com/user-attachments/assets/9bc0f6db-0bcf-4019-bb76-a293c0a83e93" />
<img width="1006" height="662" alt="{07080973-A897-4F95-88B6-83A482DD852F}" src="https://github.com/user-attachments/assets/281fb84b-9ddd-4b8f-b9a9-084676ecd4f7" />
<img width="1007" height="651" alt="{2FA17AB6-9512-4660-907A-EF4FAFA9C5A4}" src="https://github.com/user-attachments/assets/203bb2f6-86dc-47ac-8784-52d967724abc" />
<img width="524" height="405" alt="{F7D48E87-4A8F-4DB0-A8BB-808EC3C8F34A}" src="https://github.com/user-attachments/assets/b4a80518-f2b1-4d22-9981-785d9bbdc907" />
<img width="1215" height="768" alt="{66D32CE4-6DC7-49E5-9133-C6A4A136D8C0}" src="https://github.com/user-attachments/assets/b63c371a-6b1e-4609-b79f-827382b08304" />
<table><tr><td>VM has full accessibility</td></tr></table><br><hr>

<h2>Deliverables</h2>
<p>traceroute</p>
<img width="523" height="147" alt="{A563D517-A39D-4370-AB2E-EFDAFA486590}" src="https://github.com/user-attachments/assets/f7bd7f17-8828-4cad-8302-1355bba23e48" />
<p>named user</p>
<img width="344" height="113" alt="{17BBAEE9-31DC-4C64-BB7D-9470460BBD81}" src="https://github.com/user-attachments/assets/d4e5f6cb-120a-4f2f-a62c-39457689bf6e" />


</body></html>