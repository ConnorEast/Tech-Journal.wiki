<!DOCTYPE html>
<head></head>
<body>
<h2><b>DISCLAIMER:</b></h2>
<span>None of the files related to this lab are allowed to be uploaded and as such here is a synapsis of the steps which occured during the setup proccess for this assignment. Anything may be changed at any time depending on the whims of your specific professor.</span>
<hr><br>
<h1> Assignment one: Malware Analysis Lab Setup </h1>
<table><tr><th>Zip Files</th><th>sha256</th><th>Official Website</th></tr>
<tr><td>Browmal</td><td>d96f2b96e5d35991cda38971c2c13b4d89eb6a575c50db1e223bb46f10f5ec88</td><td>https://github.com/thedunston/browmal/</td></tr>
<tr><td>floss</td><td>6c71089b8c629c69424b042769f1565f71adc6cd24b2f8d3713c96fa7fdac2fb</td><td>https://github.com/mandiant/flare-floss</td></tr>
<tr><td>pestudio</td><td>c1e2d0c1fbf5951486cf3d850cc24b11b66e25e0a5b77a623e2eb13ffad9ddd9</td><td>https://www.winitor.com/</td></tr>
<tr><td>Sigcheck</td><td>96efa256749fde2ef157baee9677e417047a0d77325ad97ca800fa10c4bf0dbf</td><td>https://learn.microsoft.com/en-us/sysinternals/downloads/sigcheck</td></tr>
<tr><td>Strings</td><td>b1a0a3dc5f639af1c98ae5832676727646eb3d543640e65e310dff747e733a25</td><td>https://learn.microsoft.com/en-us/sysinternals/downloads/strings</td></tr>
<tr><td>upx-5.0.2-win64</td><td>4f1f3df0b2af164507541544325b89395723bbdc</td><td>https://upx.github.io/</td></tr>
<tr><td>yara-master-v4.5.4-win64></td><td>60a536027e94b0b4093f2911a7a22324c4db0cff</td><td>https://virustotal.github.io/yara/</td></tr>
</table>
<table>
<h3>Locate the sha256 hash files for the following files/.exe</h3>
<tr><th>EXE Files</th><th>sha256</th><th> Official Website</th></tr>
<tr><td>pestudio.exe</td><td>137296fc58b67b28e67830576ff1dde4fdcd68228066af39a642b0cf7b1387a0</td><td>https://www.winitor.com/</td></tr>
<tr><td>capa.exe</td><td>174ab9479619016b10cf2e86ad2d8ab8d34ffb65b0b91ba65e27d037a86c24a4</td><td>https://github.com/mandiant/capa</td></tr>
<tr><td>floss.exe</td><td>3a208ab834b4791e81592d66e91a7f07b3458504484d87c44ed32bc7384df7ef</td><td>https://github.com/mandiant/flare-floss</td></tr>
<tr><td>Strings.exe</td><td>a7553d77edca85bec980e38e69bf0e9f36962f20be0ee759e9a96030d519c5a0</td><td>https://learn.microsoft.com/en-us/sysinternals/downloads/strings</td></tr>
<tr><td>Strings64.exe</td><td>05dbb43499bcff44424c7ac2d987ea9e9742cd90afe360e84ba0bccade17f71b</td><td>https://learn.microsoft.com/en-us/sysinternals/downloads/strings</td></tr>
<tr><td>Strings64a.exe</td><td>https://learn.microsoft.com/en-us/sysinternals/downloads/strings</td><td>https://learn.microsoft.com/en-us/sysinternals/downloads/strings</td></tr>
<tr><td>ExplorerSuite.exe</td><td>94f4348ec573b05990b1e19542986e46dc30a87870739f5d5430b60072d5144d</td><td>https://ntcore.com/explorer-suite/</td></tr>
<tr><td>upx.exe</td><td>3638bfe45ee552b57dc8c5af39c5e0f317ff83748dbf6326a0cdcccb2fd52da4</td><td>https://upx.github.io/</td></tr>
<tr><td>yarac64.exe</td><td>6f69a14820e750b22662dc9339bfd22b9cfe51877c4103b6863f48efe6db956e</td><td>https://virustotal.github.io/yara/</td></tr>
<tr><td>yara64.exe</td><td>70ad6fa681d6878e717e31cb58668c7b8936f74775ec328dee86b07f83a54545</td><td>https://virustotal.github.io/yara/</td></tr>
<tr><td>Sigcheck.exe</td><td>4fe9a2bd4b160a5352333d00d0b0c10f13685af7acdb48e9e9d0c3877a19eed4</td><td>https://learn.microsoft.com/en-us/sysinternals/downloads/sigcheck</td></tr>
<tr><td>Sigcheck64.exe</td><td>5d9e06ba65bb4d365e98fbb468f44fa8926f05984bf1a77ec7b1df19c43dc5ef</td><td>https://learn.microsoft.com/en-us/sysinternals/downloads/sigcheck</td></tr>
<tr><td>sigcheck64a.exe</td><td>664b41f1ee3e76b68e0887b338dd8f56e222780b12aaf97bbffddbaadce119ae</td><td>https://learn.microsoft.com/en-us/sysinternals/downloads/sigcheck</td></tr>
<tr><td>[browmal] Index.html</td><td>36616d526623c16b6129a21bb3eb05db8c171abc567da9c992da11952c2946a3</td><td>https://github.com/thedunston/browmal/</td></tr>
<tr><td>[browmal] wasm_exec.js</td><td>45ce9dfe7211247544ab6f4268eb8cb5b6f3d5ae602dc3b51447b7eada99c229</td><td>https://github.com/thedunston/browmal/</td></tr>
</table>
<hr><br>
<h1> Assignment one: Section Two AI </h1>
<span>Following this we then did some minor research on <a href="https://yara.readthedocs.io/en/stable/gettingstarted.html">YARA files</a> before downloading <a href="https://github.com/Mozilla-Ocho/llamafile">Llamafile</a> and running it natively through command prompt. to run it use ".\google_gemma-3-12b-it-Q4_K_M.exe -ngl 0" or ".\google_gemma-3-12b-it-Q4_K_M.exe". Using the AI I asked it a question to create a YARA search. Below is what I got as a response</span>
<img width="2200" height="822" alt="Untitled" src="https://github.com/user-attachments/assets/dbd96e61-94fc-4418-9188-710723d59ba5" />
<img width="470" height="436" alt="image" src="https://github.com/user-attachments/assets/80515c4f-d13a-4106-ba50-3d2ed8d6bdd7" />
<img width="499" height="291" alt="image" src="https://github.com/user-attachments/assets/49a072f0-14f0-42ff-9589-38c96d41169e" />
<h4>Llama generated script</h4>
<pre>rule PE_Executable
{
    meta:
        description = "Detects Portable Executable files (PE)"
        author = "AI Assistant"
        date = "2024-10-27"
        
    strings:
        $pe_header = "MZ" ascii wide  // Magic number for PE files
        $pe_header2 = "PE" ascii wide
        $import_directory = "kernel32" ascii wide
        $import_directory2 = "ntdll" ascii wide
        $data_directory = "DATA" ascii wide
        $resource_directory = "RSRC" ascii wide
        
    condition:
        $pe_header and
        (
            $import_directory or
            $import_directory2 or
            $data_directory or
            $resource_directory
        )
}</pre>
<hr><br><br>
<h1> Assignment 2: File Analysis</h1>
<h3>Evidence 1: System file 1</h3>
<table>
<tr><td>File name</td><td>APHostRes.dll.mui</td></tr>
<tr><td>File size</td><td>9 KB</td></tr>
<tr><td>File type</td><td>.mui</td></tr>
<tr><td>MD5</td><td>b2d6f1d76d3fadbf48c5a94419ca19eb</td></tr>
<tr><td>SHA1</td><td>a50140aa7846887ff5ea1facba246ccf3b4b252f</td></tr>
<tr><td>SHA256</td><td>a1facf4f284f23f465d070af834f57ace4bbd250c52568ac7e74267ce2529540</td></tr>
<tr><td>SSDeep</td><td>NA</td></tr>
<tr><td>ImpHash</td><td>NA</td></tr>
<tr><td>Packer / compiler info</td><td>NA</td></tr>
<tr><td>Compile time</td><td>NA</td>NA</tr>
<tr><td>Number of Sections</td><td>OX2</td>OX2</tr>
<tr><td>File Entropy</td><td>5.1941</td></tr>
<tr><td>Packer/Encryption Detected?</td><td>NA</td></tr>
<tr><td>File extension match Magic Header?</td><td>ox5A4D</td></tr>
<tr><td>New Exe Header Value</td><td>oxBo</td></tr>
</table>
<h3>Evidence 1: System file 2</h3>
<table>
<tr><td>File name</td><td>cdosys.dll.mui</td></tr>
<tr><td>File size</td><td> 34.5 KB</td></tr>
<tr><td>File type</td><td>.mui</td></tr>
<tr><td>MD5</td><td>4c42940eba51e81dad399f185181247b</td></tr>
<tr><td>SHA1</td><td>dd09d32a2c5d8915adee929fed9b3ebbaa186ea8</td></tr>
<tr><td>SHA256</td><td>a8502d75a3e5af75199a5ce0fb10f85a379af3ce3ce4b04dcc44731497a1959b</td></tr>
<tr><td>SSDeep</td><td>NA</td></tr>
<tr><td>ImpHash</td><td>NA</td></tr>
<tr><td>Packer / compiler info</td><td>NA</td></tr>
<tr><td>Compile time</td><td>NA</td>NA</tr>
<tr><td>Number of Sections</td><td>OX2</td>OX2</tr>
<tr><td>File Entropy</td><td>4.6218</td></tr>
<tr><td>Packer/Encryption Detected?</td><td>NA</td></tr>
<tr><td>File extension match Magic Header?</td><td>0x5A4D</td></tr>
<tr><td>New Exe Header Value</td><td>0xB0</td></tr>
</table>
<h3>Evidence 1: System file 3</h3>
<table>
<tr><td>File name</td><td>comctl32.dll.mui</td></tr>
<tr><td>File size</td><td>5 KB</td></tr>
<tr><td>File type</td><td>.mui</td></tr>
<tr><td>MD5</td><td>9a4f0bc86552d548db7174388c2d0398</td></tr>
<tr><td>SHA1</td><td>c608684f26e791f4930c72743f8f72368945d03f</td></tr>
<tr><td>SHA256</td><td>e5090ad836cdb7cdab5c7e4748117c371218d39ce5e395f25386da5169a55ffc</td></tr>
<tr><td>SSDeep</td><td>NA</td></tr>
<tr><td>ImpHash</td><td>NA</td></tr>
<tr><td>Packer / compiler info</td><td>NA</td></tr>
<tr><td>Compile time</td><td>NA</td>NA</tr>
<tr><td>Number of Sections</td><td>OX2</td>OX2</tr>
<tr><td>File Entropy</td><td>3.8501</td></tr>
<tr><td>Packer/Encryption Detected?</td><td>NA</td></tr>
<tr><td>File extension match Magic Header?</td><td>0x5A4D</td></tr>
<tr><td>New Exe Header Value</td><td>0xB0</td></tr>
</table>
<h3>Evidence 1: System file 4</h3>
<table>
<tr><td>File name</td><td>comdlg32.dll.mui</td></tr>
<tr><td>File size</td><td>44 KB</td></tr>
<tr><td>File type</td><td>.mui</td></tr>
<tr><td>MD5</td><td>51bf41c750a1527c167a54fc5046bc20</td></tr>
<tr><td>SHA1</td><td>e518ae156855cf7f08002d0274aa645de2033111</td></tr>
<tr><td>SHA256</td><td>ecc08ccfc4bfcf913323c5650468422197940dd34ecb7ab7e28e53dbf99ad6e6</td></tr>
<tr><td>SSDeep</td><td>NA</td></tr>
<tr><td>ImpHash</td><td>NA</td></tr>
<tr><td>Packer / compiler info</td><td>NA</td></tr>
<tr><td>Compile time</td><td>NA</td>NA</tr>
<tr><td>Number of Sections</td><td>OX2</td>OX2</tr>
<tr><td>File Entropy</td><td>4.3144</td></tr>
<tr><td>Packer/Encryption Detected?</td><td>NA</td></tr>
<tr><td>File extension match Magic Header?</td><td>0x5A4D</td></tr>
<tr><td>New Exe Header Value</td><td>0xB0</td></tr>
</table>
<h3>Evidence 1: System file 5</h3>
<table>
<tr><td>File name</td><td>Windows.Media.Speech.UXRes.dll.mui</td></tr>
<tr><td>File size</td><td>6.5 KB</td></tr>
<tr><td>File type</td><td>.mui</td></tr>
<tr><td>MD5</td><td>4f55758e2b5d9a814a7fb7e08fb5d58b</td></tr>
<tr><td>SHA1</td><td>92de62d664e3c99dab8f6ce8d33392d1850d98aa</td></tr>
<tr><td>SHA256</td><td>1feae3acb89cdab97dc2aa10479f2900c999847e2ae87cb9dfe7cb95b06db586</td></tr>
<tr><td>SSDeep</td><td>NA</td></tr>
<tr><td>ImpHash</td><td>NA</td></tr>
<tr><td>Packer / compiler info</td><td>NA</td></tr>
<tr><td>Compile time</td><td>NA</td>NA</tr>
<tr><td>Number of Sections</td><td>OX2</td>OX2</tr>
<tr><td>File Entropy</td><td>4.2541</td></tr>
<tr><td>Packer/Encryption Detected?</td><td>NA</td></tr>
<tr><td>File extension match Magic Header?</td><td>0x5A4D</td></tr>
<tr><td>New Exe Header Value</td><td>0xB0</td></tr>
</table>
<hr><br><br>
<h1> Assignment 2: Malware Motes</h1>
<img width="1097" height="259" alt="{46199F81-DB19-4914-A16E-655646649959}" src="https://github.com/user-attachments/assets/588ad81a-ff3a-424a-a6ca-3c4f301f6d8b" />
<h3>Evidence 1: System file 1</h3>
<h4>What indicators of compromise are associated with this malware?</h4>
<ol><li><b>A PDF with a .exe file in the same file location is suspicious. The fact its in a zipped file indicates an attempt to get around windows defender.</b></li></ol>
<h4>What functionality does the malware appear to have if executed?</h4>
<ol><li><b>It creates a directory and sets a file in schedule tasks. My assumption based on the information relayed by Browmal would be that this is likely a c2c server setup malware. IF I am incorrect then it is a Remote Access Trojan. Svchost is an actual windows system process which according to [pcrisk.com](http://pcrisk.com/) can be infected or malware can be made to look like a legitimate service</b></li></ol>



</body>
</html>