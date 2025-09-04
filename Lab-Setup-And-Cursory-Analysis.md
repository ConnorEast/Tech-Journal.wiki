<!DOCTYPE html>
<body>
<h2><b>DISCLAIMER:</b></h2>
<span>None of the files related to this lab are allowed to be uploaded and as such here is a synapsis of the steps which occured during the setup proccess for this assignment. Anything may be changed at any time depending on the whims of your specific professor.</span>
<hr><br>
<h1> Assignment one: Malware Analysis Lab Setup </h1>
<table>
<h3>Locate the sha256 hash files for the following files/.exe</h3>
<tr><th>EXE or zip file.</th><th>sha256</th><th> Official Website</th></tr>
<tr><td>pestudio.exe</td><td>137296fc58b67b28e67830576ff1dde4fdcd68228066af39a642b0cf7b1387a0</td><td>https://www.winitor.com/</td></tr>
<tr><td>capa.exe</td><td>174ab9479619016b10cf2e86ad2d8ab8d34ffb65b0b91ba65e27d037a86c24a4</td><td>https://github.com/mandiant/capa</td></tr>
<tr><td>floss.exe</td><td>3a208ab834b4791e81592d66e91a7f07b3458504484d87c44ed32bc7384df7ef</td><td>https://github.com/mandiant/flare-floss</td></tr>
<tr><td>Strings.exe</td><td>a7553d77edca85bec980e38e69bf0e9f36962f20be0ee759e9a96030d519c5a0</td><td>https://learn.microsoft.com/en-us/sysinternals/downloads/strings</td></tr>
<tr><td>Strings64.exe</td><td>05dbb43499bcff44424c7ac2d987ea9e9742cd90afe360e84ba0bccade17f71b</td><td>https://learn.microsoft.com/en-us/sysinternals/downloads/strings</td></tr>
<tr><td>Strings64a.exe</td><td>NA</td><td>https://learn.microsoft.com/en-us/sysinternals/downloads/strings</td></tr>
<tr><td>ExplorerSuite.exe</td><td>94f4348ec573b05990b1e19542986e46dc30a87870739f5d5430b60072d5144d</td><td>https://ntcore.com/explorer-suite/</td></tr>
<tr><td>upx.exe</td><td>3638bfe45ee552b57dc8c5af39c5e0f317ff83748dbf6326a0cdcccb2fd52da4</td><td>https://upx.github.io/</td></tr>
<tr><td>yarac64.exe</td><td>6f69a14820e750b22662dc9339bfd22b9cfe51877c4103b6863f48efe6db956e</td><td>https://virustotal.github.io/yara/</td></tr>
<tr><td>yara64.exe</td><td>70ad6fa681d6878e717e31cb58668c7b8936f74775ec328dee86b07f83a54545</td><td>https://virustotal.github.io/yara/</td></tr>
<tr><td>Sigcheck.exe</td><td>4fe9a2bd4b160a5352333d00d0b0c10f13685af7acdb48e9e9d0c3877a19eed4</td><td>https://learn.microsoft.com/en-us/sysinternals/downloads/sigcheck</td></tr>
<tr><td>Sigcheck64.exe</td><td>5d9e06ba65bb4d365e98fbb468f44fa8926f05984bf1a77ec7b1df19c43dc5ef</td><td>https://learn.microsoft.com/en-us/sysinternals/downloads/sigcheck</td></tr>
<tr><td>sigcheck64a.exe</td><td>NA</td><td>https://learn.microsoft.com/en-us/sysinternals/downloads/sigcheck</td></tr>
<tr><td>browmal.zip</td><td>NA</td><td>https://github.com/thedunston/browmal/</td></tr>
</table>
<hr><br>
<h1> Assignment one: Section Two AI </h1>
<span>Following this we then did some minor research on <a href="https://yara.readthedocs.io/en/stable/gettingstarted.html">YARA files</a> before downloading <a href="https://github.com/Mozilla-Ocho/llamafile">Llamafile</a> and running it natively through command prompt. to run it use ".\google_gemma-3-12b-it-Q4_K_M.exe -ngl 0" or ".\google_gemma-3-12b-it-Q4_K_M.exe". Using the AI I asked it a question to create a YARA search. Below is what I got as a response</span>
<img width="1716" height="822" alt="Untitled" src="https://github.com/user-attachments/assets/dbd96e61-94fc-4418-9188-710723d59ba5" />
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
<tr><td>Compile time</td><td>NA</td></tr>
<tr><td>Number of Sections</td><td>OX2</td></tr>
<tr><td>File Entropy</td><td></td></tr>
<tr><td>Packer/Encryption Detected?</td><td></td></tr>
<tr><td>File extension match Magic Header?</td><td></td></tr>
<tr><td>New Exe Header Value</td><td></td></tr>
</table>
<h3>Evidence 1: System file 2</h3>
<table>
<tr><td>File name</td><td></td></tr>
<tr><td>File size</td><td></td></tr>
<tr><td>File type</td><td></td></tr>
<tr><td>MD5</td><td></td></tr>
<tr><td>SHA1</td><td></td></tr>
<tr><td>SHA256</td><td></td></tr>
<tr><td>SSDeep</td><td></td></tr>
<tr><td>ImpHash</td><td></td></tr>
<tr><td>Packer / compiler info</td><td></td></tr>
<tr><td>Compile time</td><td></td></tr>
<tr><td>Number of Sections</td><td></td></tr>
<tr><td>File Entropy</td><td></td></tr>
<tr><td>Packer/Encryption Detected?</td><td></td></tr>
<tr><td>File extension match Magic Header?</td><td></td></tr>
<tr><td>New Exe Header Value</td><td></td></tr>
</table>
<h3>Evidence 1: System file 3</h3>
<table>
<tr><td>File name</td><td></td></tr>
<tr><td>File size</td><td></td></tr>
<tr><td>File type</td><td></td></tr>
<tr><td>MD5</td><td></td></tr>
<tr><td>SHA1</td><td></td></tr>
<tr><td>SHA256</td><td></td></tr>
<tr><td>SSDeep</td><td></td></tr>
<tr><td>ImpHash</td><td></td></tr>
<tr><td>Packer / compiler info</td><td></td></tr>
<tr><td>Compile time</td><td></td></tr>
<tr><td>Number of Sections</td><td></td></tr>
<tr><td>File Entropy</td><td></td></tr>
<tr><td>Packer/Encryption Detected?</td><td></td></tr>
<tr><td>File extension match Magic Header?</td><td></td></tr>
<tr><td>New Exe Header Value</td><td></td></tr>
</table>
<h3>Evidence 1: System file 4</h3>
<table>
<tr><td>File name</td><td></td></tr>
<tr><td>File size</td><td></td></tr>
<tr><td>File type</td><td></td></tr>
<tr><td>MD5</td><td></td></tr>
<tr><td>SHA1</td><td></td></tr>
<tr><td>SHA256</td><td></td></tr>
<tr><td>SSDeep</td><td></td></tr>
<tr><td>ImpHash</td><td></td></tr>
<tr><td>Packer / compiler info</td><td></td></tr>
<tr><td>Compile time</td><td></td></tr>
<tr><td>Number of Sections</td><td></td></tr>
<tr><td>File Entropy</td><td></td></tr>
<tr><td>Packer/Encryption Detected?</td><td></td></tr>
<tr><td>File extension match Magic Header?</td><td></td></tr>
<tr><td>New Exe Header Value</td><td></td></tr>
</table>
<h3>Evidence 1: System file 5</h3>
<table>
<tr><td>File name</td><td></td></tr>
<tr><td>File size</td><td></td></tr>
<tr><td>File type</td><td></td></tr>
<tr><td>MD5</td><td></td></tr>
<tr><td>SHA1</td><td></td></tr>
<tr><td>SHA256</td><td></td></tr>
<tr><td>SSDeep</td><td></td></tr>
<tr><td>ImpHash</td><td></td></tr>
<tr><td>Packer / compiler info</td><td></td></tr>
<tr><td>Compile time</td><td></td></tr>
<tr><td>Number of Sections</td><td></td></tr>
<tr><td>File Entropy</td><td></td></tr>
<tr><td>Packer/Encryption Detected?</td><td></td></tr>
<tr><td>File extension match Magic Header?</td><td></td></tr>
<tr><td>New Exe Header Value</td><td></td></tr>
</table>




</body>
</html>