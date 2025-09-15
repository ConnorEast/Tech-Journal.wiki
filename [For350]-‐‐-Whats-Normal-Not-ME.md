<!DOCTYPE html>
<html><body>
<h3>Non-Executable Directory Setup</h3>
<span><i>Objective: set up a safe folder to store suspected and non-malicious files to prevent accidental execution.</i></span>
<br><hr>
<table>
<tr><th>Running location</th><th>Command/Steps</th><th>Purpose</th></tr>
<tr><td>[ADM] CMD</td><td>mkdir C:\Users\connor\Malware</td><td>Creates a folder called malware which will be secured</td></tr>
<tr><td>Local Security Policies</td><td>
<ul>
<li>Go to LSC</li>
<li>Navigate to "Application Control Policies" => "AppLocker"</li>
<li>Right click "Executable Rules" and select "Create Default Rules"</li>
</ol>
</td><td></td></tr></table>
<img width="700" height="512" alt="image" src="https://github.com/user-attachments/assets/d1cbfd20-0788-49bf-b271-d50977306ac8" />

<table><tr><td><ol>
<tr><td>[ADM] cmd</td><td>copy c:\windows\system32\calc.exe</td><td></td></tr>
<tr><td>[ADM] cmd</td><td>.\test_calc.exe</td><td></td></tr>
<tr><td>You must do the following on our VM for test_calc to run</td></tr>
<li>Reinstall from Microsoft store</li>
</ul>
</td><td>NA</td></tr>
</table>
<img width="700" height="512" alt="image" src="https://github.com/user-attachments/assets/c6f47972-cc76-4132-8aa8-8cf143ba1eb5" />

<table>
<tr><td></td><td></td><td></td></tr>
<tr><td></td><td></td><td></td></tr>
<tr><td></td><td></td><td></td></tr>
<tr><td></td><td></td><td></td></tr>
<tr><td></td><td></td><td></td></tr>
</table>
<hr><br>
<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Malware Analysis Lab: Understanding Normal Binary Behavior</h1>
<h2>Overview</h2>
<p>Before beginning the process of deep diving into analyzing malware, knowing what is "normal" is required so anything that is abnormal will start to stand out.</p>
<p>In this assignment, you will analyze normal binaries and begin the process of creating your own checklist of what is and isn't normal and some indicators to look for to determine if you need to perform a deeper analysis of any suspicious files.</p>
<h2>Assignment Tasks</h2>
<h3>1. PEStudio Analysis</h3>
<p>Use PEStudio to analyze a total of 20 windows files under C:\windows. Example: analyze 8 .exe files, 8 .dll files, 2 .sys and 2 .mui files.</p>
<h4>File List for Analysis</h4>

File Type | Location
-- | --
splwow64.exe | C:\Windows\splwow64.exe
notepad.exe | C:\Windows\notepad.exe
HelpPane.exe | C:\Windows\HelpPane.exe
hh.exe | C:\Windows\explorer.exe
bfsvc.exe | C:\Windows\bfsvc.exe
regedit.exe | C:\Windows\regedit.exe
explorer.exe | C:\Windows\explorer.exe
winhlp32.exe | C:\Windows\winhlp.exe
twain_32.dll | C:\Windows\twain_32.dll
dpwsockx.dll | C:\Windows\WinSxS\x86_microsoft-windows-d..directplay4-payload_31bf3856ad364e35_1.0.26100.4202_none_186a372066698d60\dpwsockx.dll
ctl3d32.dll | C:\Windows\WinSxS\x86_microsoft-windows-ctl3d32_31bf3856ad364e35_10.0.26100.1_none_6afdf345044fc920\ctl3d32.dll
CPFilters.dll | C:\Windows\WinSxS\x86_microsoft-windows-cpfilters_31bf3856ad364e35_10.0.26100.5074_none_77402373d5b138b4\CPFilters.dll
mtxoci.dll | C:\Windows\WinSxS\x86_microsoft-windows-com-dtc-oraclesupport_31bf3856ad364e35_10.0.26100.1_none_8e45374c189abc4e\mtxoci.dll
XInput9_1_0.dll | C:\Windows\WinSxS\x86_microsoft-windows-directx-xinput_31bf3856ad364e35_10.0.26100.1_none_d3ccd306ee21b0f5\XInput9_1_0.dll
cryptsp.dll | C:\Windows\WinSxS\amd64_microsoft-windows-cryptsp-dll_31bf3856ad364e35_10.0.26100.4202_none_c534c547b6c332e0\cryptsp.dll
AcRes.dll | C:\Windows\apppatch\AcRes.dll

<h2>Overview</h2>
<p>Before beginning the process of deep diving into analyzing malware, knowing what is "normal" is required so anything that is abnormal will start to stand out.</p>
<p>In this assignment, you will analyze normal binaries and begin the process of creating your own checklist of what is and isn't normal and some indicators to look for to determine if you need to perform a deeper analysis of any suspicious files.</p>
<h2>Assignment Tasks</h2>
<h3>1. PEStudio Analysis</h3>
<p>Use PEStudio to analyze a total of 20 windows files under C:\windows. Example: analyze 8 .exe files, 8 .dll files, 2 .sys and 2 .mui files.</p>
<h4>File List for Analysis</h4>

File Type | Location
-- | --
splwow64.exe | C:\Windows\splwow64.exe
notepad.exe | C:\Windows\notepad.exe
HelpPane.exe | C:\Windows\HelpPane.exe
hh.exe | C:\Windows\explorer.exe
bfsvc.exe | C:\Windows\bfsvc.exe
regedit.exe | C:\Windows\regedit.exe
explorer.exe | C:\Windows\explorer.exe
winhlp32.exe | C:\Windows\winhlp.exe
twain_32.dll | C:\Windows\twain_32.dll
dpwsockx.dll | C:\Windows\WinSxS\x86_microsoft-windows-d..directplay4-payload_31bf3856ad364e35_1.0.26100.4202_none_186a372066698d60\dpwsockx.dll
ctl3d32.dll | C:\Windows\WinSxS\x86_microsoft-windows-ctl3d32_31bf3856ad364e35_10.0.26100.1_none_6afdf345044fc920\ctl3d32.dll
CPFilters.dll | C:\Windows\WinSxS\x86_microsoft-windows-cpfilters_31bf3856ad364e35_10.0.26100.5074_none_77402373d5b138b4\CPFilters.dll
mtxoci.dll | C:\Windows\WinSxS\x86_microsoft-windows-com-dtc-oraclesupport_31bf3856ad364e35_10.0.26100.1_none_8e45374c189abc4e\mtxoci.dll
XInput9_1_0.dll | C:\Windows\WinSxS\x86_microsoft-windows-directx-xinput_31bf3856ad364e35_10.0.26100.1_none_d3ccd306ee21b0f5\XInput9_1_0.dll
cryptsp.dll | C:\Windows\WinSxS\amd64_microsoft-windows-cryptsp-dll_31bf3856ad364e35_10.0.26100.4202_none_c534c547b6c332e0\cryptsp.dll
AcRes.dll | C:\Windows\apppatch\AcRes.dll


<p><strong>What is the value returned and what is your interpretation of the value returned regarding how similar the files are?</strong></p>
<ul>
<li>The value of the file returned is (74) this means that the files contain a ssdeep hash which has 74% similarity.</li>
</ul>
<p><strong>Compare the calc1.txt output to one of the files you analyzed above.</strong>
<strong>What is the value returned and what is your interpretation of the value returned regarding how similar the files are?</strong></p>
<ul>
<li>The similarity is 0. These files have nothing in common.</li>
</ul>
<p><strong>How is ssdeep used in context to analyzing suspicious files and it matches a known malware sample?</strong></p>
<ul>
<li>Most hackers will use the same template attacks. If something works, why would they change it? A lot of the time if you take the hashes for malware you will later be able to compare the files so you can better isolate and find commonalities.</li>
</ul>
</body>
</html>