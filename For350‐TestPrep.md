<!DOCTYPE html>
<html><head></head><body>
<h3>There is no final</h3><br>
<ul>
<li>Check for packing, LOLbins [living off the land] within the file, Check Sections (including Read/Write/Execute Permissions) for if they have more than 7 or less than 5 sectors. Check compiler, check first few bytes [MimeType] to see if it matches the file extension, Check strings for DLL Imports and check for embedded content.</li>
<li>Use yara to search for odd strings/uri's and the quantity of them (http, https,ftp, scp, etc)</li>
<li>Check the hash of the file</li>
<li>Check the Certificates [TLS root certificates (Expiration dates, signing party)] -- certutil or sigcheck.</li>
<li>PEStudio or PEBear (Ghidra RE) for static analysis</li>
<li>strings</li>
<li>ltrace for elf files (Linux)</li>
<li>file (check file types)</li>
<li>cat a binary? Type "reset"</li>
<li>Dynamic analysis (use FakeNet-NG) or have it go through tor. Sysinternals can be used [procexp]</li>
<li></li>
<br><hr>
<ul>
<li>FlareVM</li>
<li>FakeNG</li>
<li>Elf File (Normal V Abnormal)</li>
<li>Noriben (Python program for dynamic malware analysis)</li>
<li>PDF analysis</li>
<li>Browmal (upload a word document) or use olevba</li>
<li>Office Macros (VBA &)</li>
<li></li>

</ul>
</body></html>