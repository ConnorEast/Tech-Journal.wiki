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
<h3>Preparing for Analysis</h3>
<p>In this assignment, I analyzed normal binaries and began the process of creating your own checklist of what is and isn't normal and some indicators to look for to determine if you need to perform a deeper analysis of any suspicious files.</p>
<h4>Assignment 1: PEStudio Analysis</h4>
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


<p><strong>Note</strong>: Files with similar imphashes may indicate common characteristics and could be from the same threat actor, even if they perform different tasks.</p>
<h4>Notable Exports</h4>
<p><strong>twain_32.dll</strong>:</p>
<ul>
<li>AboutDigPROC</li>
<li>DSM_Entry</li>
<li>InfoHook</li>
<li>WGDigProc</li>
</ul>
<p><strong>ctl3d32.dll</strong>:</p>
<ul>
<li>BtnWndProc3d</li>
<li>ComboWndProc3d</li>
<li>Ctl3dAutoSubclass</li>
<li>Ctl3dRegister</li>
<li>Ctl3dUnregister</li>
<li>EditWndProc3d</li>
</ul>
<p><strong>CPFilters.dll</strong>:</p>
<ul>
<li>DLLCanUnloadNow</li>
<li>DLLGetClassObject</li>
<li>DLLRegisterServer</li>
<li>DLLUnregisterServer</li>
</ul>
<p><strong>cryptsp.dll</strong>:</p>
<ul>
<li>Various cryptographic functions</li>
<li>SystemFunction007-035</li>
</ul>
<h3>Assignment 2: Digital Signature Verification</h3>
<pre><code class="language-bash">sigcheck C:\Windows\[filename]
</code></pre>
<p><strong>Resource</strong>: <a href="https://docs.microsoft.com/en-us/sysinternals/downloads/sigcheck">Sigcheck - Sysinternals | Microsoft Learn</a></p>
<h3>7. Hash Analysis with CYMRU</h3>
<p>Check file hashes against the CYMRU Hash Registry to identify known malicious files:</p>
<pre><code class="language-bash">certutil -hashfile [filepath] sha256
nslookup [hash].hash.cymru.com
</code></pre>
<p><strong>Note</strong>: A positive result returns 127.0.0.2</p>
<p><strong>Test command</strong>:</p>
<pre><code class="language-bash">nslookup 8a62d103168974fba9c61edab336038c.hash.cymru.com
</code></pre>
<h2>Finding Similar Files with ssdeep</h2>
<h4>Purpose</h3>
<p>ssdeep is used to determine similarity between files even when traditional hashes differ. When files are split into chunks, they can maintain similarities if there aren't too many significant changes from the original file.</p>
<h4>Resource</h4>
<ul>
<li><strong>WinbinDex</strong>: https://winbindex.m417z.com</li>
<li>Provides searchable interface to Microsoft's Symbol server</li>
</ul>
<h4>Process</h4>
<ol>
<li>Download two 64-bit versions of calc.exe from Windows 11</li>
<li>Generate ssdeep signature: <code>ssdeep -s hashOfFile.blob &gt; calc1.txt</code></li>
<li>Compare files: <code>ssdeep -s -m calc1.txt -a hashOfOtherFile.blob</code></li>
</ol>
<h4>Interpretation</h4>
<ul>
<li><strong>0</strong>: Files are not identical</li>
<li><strong>100</strong>: Files are identical</li>
<li><strong>74</strong>: 74% similarity (example result)</li>
</ul>
<h3>Malware Analysis Context</h3>
<p>Most attackers reuse successful templates. ssdeep helps identify commonalities between malware samples, enabling better isolation and pattern recognition.</p>
<h2>Checklist Creation</h2>
<h3>Individual Task</h3>
<p>Create a detailed checklist based on findings above for performing cursory analysis to determine if files are malicious.</p>
<h3>Group Task</h3>
<p>Collaborate with your Expert Group to create a comprehensive checklist including:</p>
<ul>
<li>Entropy analysis thresholds</li>
<li>Section analysis indicators</li>
<li>Import/export anomalies</li>
<li>Digital signature verification</li>
<li>Hash checking procedures</li>
<li>Previous PDF analysis knowledge</li>
</ul>
<h3>Key Indicators to Include</h3>
<ul>
<li>Unusual entropy values (&gt;7 suggests packing/encryption)</li>
<li>Suspicious import functions</li>
<li>Missing or invalid digital signatures</li>
<li>Matches in malware hash databases</li>
<li>Abnormal section structures</li>
<li>Unexpected file locations</li>
</ul>
<h2>Submission Requirements</h2>
<p>Create a video explaining:</p>
<ol>
<li>Overall summary of findings and what constitutes "normal" behavior</li>
<li>ssdeep output explanation</li>
<li>nslookup tool discoveries for Windows files</li>
<li>Results from the test hash lookup</li>
</ol>
<h2>References</h2>
<ol>
<li><a href="https://docs.google.com/document/d/1MRl3-JsX9utC79F-WXS36j1CItpUx95XBZkjnIJjGLc/edit?usp=sharing">Cursory Analysis Notes</a></li>
<li><a href="https://research.cyfidant.com/pe-interact.html">Interactive PE Header</a></li>
</ol></body></html><!--EndFragment-->
</body>
</html>