<!DOCTYPE html><html>
<body>

<h1>FOR-380 Anti-Forensics &mdash; Tool Reference &amp; Lab Usage Guide</h1>
<p><i>Champlain College &middot; Computer &amp; Digital Forensics Program</i></p>
<p>This page documents every tool used across the FOR-380 Anti-Forensics labs, including what each tool does, its use cases, and how it was specifically applied during lab work.</p>

<hr>

<h2>Table of Contents</h2>
<ol>
  <li><a href="#forensic-imaging">Forensic Imaging &amp; Analysis</a></li>
  <li><a href="#filesystem">File System &amp; NTFS Tools</a></li>
  <li><a href="#encryption">Encryption &amp; Volume Tools</a></li>
  <li><a href="#timestomp">Timestomping Tools</a></li>
  <li><a href="#stego">Steganography Tools</a></li>
  <li><a href="#recovery">File Recovery Tools</a></li>
  <li><a href="#crypto">Cryptography Tools</a></li>
  <li><a href="#windows-native">Windows Native Commands</a></li>
  <li><a href="#detection">Detection &amp; Anti-Anti-Forensics Summary</a></li>
</ol>

<hr>

<h2 id="forensic-imaging">1. Forensic Imaging &amp; Analysis</h2>

<h3>FTK Imager</h3>
<p><b>Developer:</b> Exterro (formerly AccessData)<br>
<b>Type:</b> Forensic imaging and evidence analysis</p>
<p>FTK Imager is a free forensic imaging tool used to acquire, preview, and analyze digital evidence without altering it. It can create forensic images of drives and volumes, compute hashes, and browse file systems including deleted files, file slack, and alternate data streams.</p>
<p><b>Use cases:</b></p>
<ul>
  <li>Creating E01 forensic images of VHD volumes</li>
  <li>Viewing file system contents including encrypted files</li>
  <li>Analyzing file slack space</li>
  <li>Inspecting MFT metadata and timestamps</li>
  <li>Browsing mounted VeraCrypt volumes</li>
  <li>Computing MD5 and SHA1 hashes for verification</li>
</ul>
<p><b>Lab usage:</b></p>
<ul>
  <li><i>Lab 5.4 (EA &amp; Hidden Volumes):</i> Used to examine encrypted VeraCrypt volumes before and after mounting. Before mounting, FTK reported volumes as unpartitioned space. After mounting via VeraCrypt, the NTFS structure became readable. FTK incorrectly reported both standard and hidden volumes as <b>Encrypted: False</b> at the file level.</li>
  <li><i>Lab 5.6 (EFS):</i> Used to take a forensic image of a VHD, verify hash values (MD5: <code>b48a89c606ce5348f739247f00c0bb50</code>), and confirm that EFS-encrypted files could not be read while unencrypted files could.</li>
  <li><i>Lab 5.1 (NTFS Techniques):</i> Used to add a logical drive as evidence and inspect file slack space after Slacker hid a message. The <code>pic1.png.FileSlack</code> file was visible in the file list with the hidden message readable in hex view.</li>
  <li><i>Lab 5.1 (NTFS Techniques):</i> Used to collect pre- and post-tunnel MFT entries for <code>readme.txt</code> and <code>cdf.jpg</code>, confirming that file tunneling preserved MFT record numbers and timestamps.</li>
  <li><b>Important note from lab:</b> FTK Imager must be closed before running Slacker restore operations or you will receive Error 32 (file lock conflict).</li>
</ul>

<hr>

<h3>AIM (AccessData Imager)</h3>
<p><b>Type:</b> Forensic imaging</p>
<p>A companion imaging tool used alongside FTK Imager for acquiring evidence. Referenced in lab tool lists across multiple labs.</p>
<p><b>Use cases:</b></p>
<ul>
  <li>Acquiring disk and volume images for forensic analysis</li>
</ul>

<hr>

<h3>MFT Browser</h3>
<p><b>Type:</b> NTFS Master File Table viewer</p>
<p>MFT Browser allows investigators to extract and inspect the $MFT (Master File Table) from NTFS volumes. It displays all file attributes including $SIA (Standard Information Attribute), $FNA (File Name Attribute), $DATA, and $Logged_Utility_Stream.</p>
<p><b>Use cases:</b></p>
<ul>
  <li>Viewing MFT record numbers for file tunneling analysis</li>
  <li>Comparing $SIA and $FNA timestamps to detect timestomping</li>
  <li>Identifying EFS encryption flags on $DATA attributes</li>
  <li>Locating $Logged_Utility_Stream ($EFS) metadata</li>
  <li>Reading resident file content directly from MFT entries</li>
</ul>
<p><b>Lab usage:</b></p>
<ul>
  <li><i>Lab 5.6 (EFS):</i> Used to compare attributes of <code>EncryptMe2.txt</code> vs <code>DontEncryptMe2.txt</code>. Key findings: <code>EncryptMe2.txt</code> had $SIA File Type Flag <code>0x00004020</code> (EFS flag set), $DATA attribute flag <code>0x0040</code> (encrypted), non-resident $DATA, and a $Logged_Utility_Stream named $EFS containing 720 bytes of encryption metadata.</li>
  <li><i>Lab 5.6 (EFS):</i> After encrypting <code>EncryptMe3.txt</code> with cipher, confirmed that the resident plaintext content was no longer visible; the file became non-resident with cluster information replacing readable data.</li>
  <li><i>Lab 5.1 (NTFS Techniques):</i> Used to retrieve MFT record numbers for files before and after tunneling operations, confirming record number persistence.</li>
  <li><i>Lab 5.4 (EA &amp; Hidden Volumes):</i> Used to investigate the $EA attribute data injected into an image file using EaInject64.</li>
</ul>

<hr>

<h3>Runtime DiskExplorer for NTFS</h3>
<p><b>Type:</b> Low-level NTFS disk explorer</p>
<p>A tool for directly browsing NTFS structures on disk, including MFT records, SIA and FNA attributes, and raw cluster data. Used to visually confirm timestamp values at the file system level.</p>
<p><b>Use cases:</b></p>
<ul>
  <li>Browsing MFT records to view $SIA and $FNA timestamps</li>
  <li>Verifying the effect of timestomping tools on both attribute sets</li>
  <li>Low-level disk inspection after forensic operations</li>
</ul>
<p><b>Lab usage:</b></p>
<ul>
  <li><i>Lab 5.2 (Timestomp Part 1):</i> Used after running timestomp.exe and SetMACE to verify whether timestamp changes appeared in $SIA only or both $SIA and $FNA. Loaded newly created NTFS volumes and navigated to MFT to inspect <code>blah.txt</code>.</li>
  <li><i>Lab 5.3 (Timestomp Part 2):</i> Used to confirm blending results after copying timestamps from <code>DCode.exe</code> to <code>forensics.jpg</code>, and to provide proof of suspicious timestamps (file modified before creation).</li>
</ul>

<hr>

<h3>X-Ways</h3>
<p><b>Type:</b> Commercial forensic analysis platform</p>
<p>A professional digital forensics tool used for advanced file system analysis, evidence examination, and file carving.</p>
<p><b>Use cases:</b></p>
<ul>
  <li>Examining formatted and corrupted volumes</li>
  <li>Recovering deleted files</li>
</ul>
<p><b>Lab usage:</b></p>
<ul>
  <li><i>Lab 5.5 (File System Recovery):</i> Referenced as a recovery tool alongside PhotoRec for recovering files from formatted NTFS volumes.</li>
</ul>

<hr>

<h3>Bulk Extractor</h3>
<p><b>Type:</b> Automated forensic feature extraction</p>
<p>Scans disk images and files to extract features such as email addresses, URLs, and other artifacts without parsing the file system.</p>
<p><b>Use cases:</b></p>
<ul>
  <li>Automated artifact extraction from disk images</li>
</ul>
<p><b>Lab usage:</b></p>
<ul>
  <li><i>Lab 5.5 (File System Recovery):</i> Listed as a tool for the recovery and wiping lab.</li>
</ul>

<hr>

<h3>UsnJrnl2CSV</h3>
<p><b>Type:</b> USN Journal parser</p>
<p>Parses the NTFS $UsnJrnl (Update Sequence Number Journal) and exports entries to CSV. The USN Journal records all file system change events and is a key artifact for detecting timestomping and file activity.</p>
<p><b>Use cases:</b></p>
<ul>
  <li>Detecting file modifications that conflict with stomped timestamps</li>
  <li>Recovering a timeline of file system events</li>
</ul>
<p><b>Lab usage:</b></p>
<ul>
  <li><i>Lab 5.3 (Timestomp Part 2):</i> Listed as a detection method. The USN Journal retains original change records that timestomping tools cannot retroactively modify.</li>
  <li><i>Lab 5.2 (Timestomp Part 1):</i> Referenced alongside LogFileParser as a method to prove timestamp manipulation.</li>
</ul>

<hr>

<h3>LogFileParser</h3>
<p><b>Type:</b> NTFS $LogFile parser</p>
<p>Parses the NTFS $LogFile, which records transactional metadata about file system operations. Like the USN Journal, it captures timestamp data that is not modified by timestomping tools.</p>
<p><b>Use cases:</b></p>
<ul>
  <li>Verifying original timestamps against stomped values</li>
  <li>Recovering forensic evidence of file system transactions</li>
</ul>
<p><b>Lab usage:</b></p>
<ul>
  <li><i>Lab 5.2 (Timestomp Part 1):</i> Listed as a supporting tool for detecting timestamp manipulation.</li>
</ul>

<hr>

<h3>LECmd</h3>
<p><b>Type:</b> LNK file parser (by Eric Zimmerman)</p>
<p>Parses Windows shortcut (.lnk) files to extract metadata including Source Created and Target Created timestamps. LNK files are created automatically by Windows when files are opened and serve as an independent timestamp record.</p>
<p><b>Use cases:</b></p>
<ul>
  <li>Detecting timestomping by comparing LNK timestamps against file timestamps</li>
  <li>Proving file access history independent of MFT manipulation</li>
</ul>
<p><b>Lab usage:</b></p>
<ul>
  <li><i>Lab 5.2 (Timestomp Part 1):</i> Used to view LNK metadata for <code>antiforensicsisfun.txt</code>. After timestomping the creation timestamp forward by 4 hours and reopening the file, the Target Created timestamp in the LNK updated while Source Created remained unchanged, proving the discrepancy.</li>
</ul>

<hr>

<h3>EFSDump</h3>
<p><b>Type:</b> EFS metadata inspection tool (SysInternals)</p>
<p>Displays EFS encryption information for files, including which users can decrypt them.</p>
<p><b>Use cases:</b></p>
<ul>
  <li>Checking EFS encryption status and key owner information on files</li>
</ul>
<p><b>Lab usage:</b></p>
<ul>
  <li><i>Lab 5.6 (EFS):</i> Listed as an additional tool for verifying EFS-encrypted files alongside the cipher command.</li>
</ul>

<hr>

<h2 id="filesystem">2. File System &amp; NTFS Tools</h2>

<h3>EaInject64.exe</h3>
<p><b>Part of:</b> EATools<br>
<b>Type:</b> NTFS Extended Attribute injector</p>
<p>Injects arbitrary data into the NTFS $EA (Extended Attributes) attribute of a file. The $EA attribute can hold up to 65,535 bytes of data and is not displayed by standard Windows tools, making it a viable data hiding location.</p>
<p><b>Use cases:</b></p>
<ul>
  <li>Hiding files or text within the $EA attribute of another file</li>
  <li>Anti-forensic data concealment on NTFS volumes</li>
</ul>
<p><b>Lab usage:</b></p>
<ul>
  <li><i>Lab 5.4 (EA &amp; Hidden Volumes):</i> Used to hide a <code>README.txt</code> file inside an image file using the $EA attribute. A horror-themed image was chosen as the carrier file.</li>
</ul>

<hr>

<h3>EaQuery64.exe</h3>
<p><b>Part of:</b> EATools<br>
<b>Type:</b> NTFS Extended Attribute query tool</p>
<p>Queries and retrieves data stored in NTFS $EA attributes, allowing investigators to search for hidden data injected by EaInject64.</p>
<p><b>Use cases:</b></p>
<ul>
  <li>Detecting and extracting data hidden within NTFS $EA attributes</li>
</ul>
<p><b>Lab usage:</b></p>
<ul>
  <li><i>Lab 5.4 (EA &amp; Hidden Volumes):</i> Used after EaInject64 to confirm and retrieve the hidden <code>README.txt</code> data from the $EA attribute of the image file.</li>
</ul>

<hr>

<h3>Slacker.exe</h3>
<p><b>Type:</b> File slack space data hider</p>
<p>Hides data within the file slack space of files in a specified directory. File slack is the unused space between the end of a file's data and the end of its last allocated cluster. Slacker uses a metadata map file and optional password to store and retrieve hidden content.</p>
<p><b>Use cases:</b></p>
<ul>
  <li>Hiding secret messages or files in file slack space</li>
  <li>Obfuscating hidden content using XOR keying (<code>-k</code> flag)</li>
  <li>Restoring hidden files from slack space</li>
</ul>
<p><b>Lab usage:</b></p>
<ul>
  <li><i>Lab 5.1 (NTFS Techniques):</i> Used to hide <code>msg.txt</code> inside slack space of files in the <code>pics</code> directory, using <code>map.jpg</code> as the metadata map and <code>anypass</code> as the password. The message <i>"I am the Secret Message you are looking for"</i> was successfully recovered. Max hideable data for <code>pic1.png</code> was <b>3,534 bytes</b> (Physical Size 1,040,384 minus File Size 1,036,850).</li>
</ul>
<p><b>Key commands:</b></p>
<pre>
Hide (no obfuscation):
  slacker.exe -s Z:\msg.txt z:\pics 1 z:\map.jpg anypass -d -n

Hide (with XOR obfuscation):
  slacker.exe -s D:\msg.txt d:\pics 1 d:\map.jpg anypass -d -k

Restore:
  slacker.exe -r z:\map.jpg anypass -o z:\restoredmsg.txt
</pre>
<p><b>Important note:</b> Windows Defender may flag Slacker as malware and must be disabled. FTK Imager must also be closed before restoring or Error 32 (file lock) will occur.</p>

<hr>

<h3>MFT2CSV</h3>
<p><b>Type:</b> MFT to CSV exporter</p>
<p>Exports MFT records to CSV format for bulk analysis of timestamps, file attributes, and record numbers.</p>
<p><b>Use cases:</b></p>
<ul>
  <li>Bulk MFT analysis for timestamp anomaly detection</li>
</ul>
<p><b>Lab usage:</b></p>
<ul>
  <li><i>Lab 5.2 (Timestomp Part 1):</i> Listed as a supporting analysis tool.</li>
</ul>

<hr>

<h3>Cipher (Windows LOLBin)</h3>
<p><b>Type:</b> Windows built-in EFS command-line tool</p>
<p>A native Windows command for encrypting and decrypting files using EFS. Because it is a built-in Windows tool, it is considered a LOLBin (Living Off the Land Binary) that may not trigger security alerts.</p>
<p><b>Use cases:</b></p>
<ul>
  <li>Encrypting individual files or directories with EFS</li>
  <li>Decrypting EFS-encrypted files</li>
</ul>
<p><b>Key commands:</b></p>
<pre>
cipher /e EncryptMe1.txt       (encrypt file only)
cipher /e /s:Secure            (encrypt directory)
cipher /d EncryptMe1.txt       (decrypt)
</pre>
<p><b>Lab usage:</b></p>
<ul>
  <li><i>Lab 5.6 (EFS):</i> Used to encrypt files from the command line as an alternative to the GUI method.</li>
</ul>

<hr>

<h3>fsutil</h3>
<p><b>Type:</b> Windows built-in file system utility</p>
<p>A native Windows command-line tool for managing file system features including the USN Journal.</p>
<p><b>Key commands:</b></p>
<pre>
fsutil usn queryjournal C:
fsutil usn deletejournal /D C:
fsutil usn createjournal C: m=10000 a=100
</pre>
<p><b>Lab usage:</b></p>
<ul>
  <li><i>Lab 5.2 (Timestomp Part 1):</i> Used to manage the USN Journal before timestomping experiments to establish a clean forensic baseline.</li>
</ul>

<hr>

<h2 id="encryption">3. Encryption &amp; Volume Tools</h2>

<h3>VeraCrypt</h3>
<p><b>Type:</b> Open-source disk encryption software</p>
<p>VeraCrypt creates encrypted virtual disk containers that appear as regular files when not mounted. It supports hidden volumes within standard volumes to provide plausible deniability: two different passwords open two different volumes stored in the same container file.</p>
<p><b>Use cases:</b></p>
<ul>
  <li>Creating password-protected encrypted volumes</li>
  <li>Creating hidden volumes inside standard encrypted volumes for plausible deniability</li>
  <li>Concealing the existence of sensitive data</li>
</ul>
<p><b>Lab usage:</b></p>
<ul>
  <li><i>Lab 5.4 Deliverable 2:</i> Created a 100MB encrypted volume with password <code>PassW0rd</code>. Before mounting, FTK reported it as unpartitioned space. After mounting, a readable NTFS volume was visible.</li>
  <li><i>Lab 5.4 Deliverable 3:</i> Created a 200MB hidden volume using two passwords. The hidden volume password was <code>LLAMA802</code>. Files were added to both volumes to generate LNK and Prefetch artifacts.</li>
</ul>
<p><b>Key forensic findings:</b></p>
<ul>
  <li>VeraCrypt volumes have <b>no identifiable file signatures</b>; randomized data prevents identification by header analysis.</li>
  <li>Primary detection method: <b>entropy analysis</b>. A VeraCrypt volume shows entropy of approximately <b>7.9999998</b> (near maximum).</li>
  <li>Registry artifacts confirming VeraCrypt use: <code>VeraCrypt.sys</code> driver loaded, <code>VeraCrypt.exe</code> executed, <code>VeraCrypt.lnk</code> shortcut created.</li>
  <li>A hidden volume can be detected by finding <b>two GUID mount points with different access timestamps</b> on the same container file.</li>
</ul>

<hr>

<h2 id="timestomp">4. Timestomping Tools</h2>

<h3>Timestomp.exe</h3>
<p><b>Type:</b> $SIA timestamp manipulation tool</p>
<p>Modifies timestamps stored in the NTFS $SIA (Standard Information Attribute) of a file. Windows Explorer and most basic forensic tools display $SIA timestamps, making this a common anti-forensic technique.</p>
<p><b>Use cases:</b></p>
<ul>
  <li>Backdating or future-dating file timestamps to mislead investigators</li>
  <li>Viewing current MAC timestamps on a file</li>
  <li>Copying timestamps between files</li>
</ul>
<p><b>Key commands:</b></p>
<pre>
timestomp.exe blah.txt -v
  (view current timestamps)

timestomp.exe blah.txt -m "Friday 1/1/2222 1:11:11 AM"
  (set modification time to future date)

timestomp.exe forensics.jpg -f DCode.exe
  (copy all timestamps from DCode.exe to forensics.jpg)

timestomp.exe antiforensicsisfun.txt -c "Tuesday 10/17/2026 3:11:11 PM"
  (set creation time forward by 4 hours)
</pre>
<p><b>Lab usage:</b></p>
<ul>
  <li><i>Lab 5.2 (Timestomp Part 1):</i> Used to set modification timestamp of <code>blah.txt</code> to year 2222 and to copy timestamps from <code>DCode.exe</code> to <code>forensics.jpg</code>.</li>
  <li><b>Detection note:</b> Timestomp only modifies $SIA. The $FNA timestamps remain unchanged, creating a detectable mismatch between the two attribute sets.</li>
  <li><b>Note:</b> Windows Defender classifies this tool as malware.</li>
</ul>

<hr>

<h3>SetMACE (setmace64.exe)</h3>
<p><b>Type:</b> $SIA and $FNA timestamp manipulation tool</p>
<p>Unlike Timestomp, SetMACE can modify timestamps in both the $SIA and $FNA attributes independently or simultaneously. It must be run from a different volume than the target file.</p>
<p><b>Use cases:</b></p>
<ul>
  <li>Modifying $SIA timestamps only (<code>-si</code>)</li>
  <li>Modifying $FNA timestamps only (<code>-fn</code>)</li>
  <li>Modifying both $SIA and $FNA simultaneously (<code>-x</code>)</li>
</ul>
<p><b>Key commands:</b></p>
<pre>
setmace64.exe E:\file.txt -c "2000:01:01:00:00:00:789:1234" -si
  (change creation time in $SIA only)

setmace64.exe E:\file.txt -c "2000:01:01:00:00:00:789:1234" -fn
  (change creation time in $FNA only)

setmace64.exe E:\file.txt -c "2000:01:01:00:00:00:789:1234" -x
  (change creation time in both $SIA and $FNA)
</pre>
<p><b>Lab usage:</b></p>
<ul>
  <li><i>Lab 5.3 (Timestomp Part 2):</i> Used to test independent changes to $SIA and $FNA. When <code>-si</code> was used, Windows also updated $FNA because it detected the file had changed (timestamps rolled back by approximately 3 minutes).</li>
</ul>

<hr>

<h3>nTimestomp (nTimestomp_v1.2_x64.exe)</h3>
<p><b>Type:</b> Multi-attribute timestamp manipulation tool</p>
<p>Allows modification of all four MACE timestamp fields (Modified, Accessed, Created, Entry Modified) simultaneously. $FNA can be updated by moving the file after stomping.</p>
<p><b>Key command:</b></p>
<pre>
nTimestomp_v1.2_x64.exe -F "C:\path\test1.txt" -M "2222-10-10 10:10:10.1234567" -A "2222-10-10 10:10:10.1234567" -C "2222-10-10 10:10:10.1234567" -B "2222-10-10 10:10:10.1234567"
</pre>
<p><b>Lab usage:</b></p>
<ul>
  <li><i>Lab 5.3 (Timestomp Part 2):</i> Used to set all timestamps on <code>test1.txt</code> to <code>2222/10/10 10:10:10</code>. After moving the file, $FNA updated and the $SIA MFT modification time changed to the current date, creating a detectable discrepancy. The provided command in the lab was broken and required lowercase characters and a day-of-month format fix.</li>
</ul>

<hr>

<h3>NewFileTime</h3>
<p><b>Type:</b> GUI-based timestamp modification tool</p>
<p>A graphical tool for changing file timestamps with three modes: <b>Older</b> (set date in past), <b>Younger</b> (set date in future), and <b>Filename to Time</b> (reads a date pattern embedded in the filename and sets that as the timestamp).</p>
<p><b>Lab usage:</b></p>
<ul>
  <li><i>Lab 5.3 (Timestomp Part 2):</i> Confirmed that NewFileTime only modifies $SIA timestamps, not $FNA. All three options (Older, Younger, Filename to Time) were tested. The tool's download page required extra searching to locate.</li>
</ul>

<hr>

<h2 id="stego">5. Steganography Tools</h2>

<h3>SilentEye</h3>
<p><b>Type:</b> GUI steganography tool (image)</p>
<p>A graphical application for hiding and extracting text messages inside image files. Supports optional password protection.</p>
<p><b>Lab usage:</b></p>
<ul>
  <li><i>Lab 3.2 (Steganography Tools):</i> Both lab partners used SilentEye to encode and decode messages in images. Messages hidden included <i>"Hello World, My name is carl"</i> and <i>"Hello There"</i>. Decoding was performed by dragging the image into SilentEye and selecting Decode.</li>
</ul>

<hr>

<h3>QuickStego</h3>
<p><b>Type:</b> GUI steganography tool (image)</p>
<p>A simple graphical tool for hiding text inside images. Automatically decodes messages upon loading a steganographic image.</p>
<p><b>Lab usage:</b></p>
<ul>
  <li><i>Lab 3.2 (Steganography Tools):</i> Messages hidden included <i>"Hello my Fellow llamas. I like bowties"</i> and <i>"Hello"</i>. Extraction was done by opening the image and clicking Get Text. The original installation link was non-functional and an alternate source was required.</li>
</ul>

<hr>

<h3>Steghide / Steghide UI</h3>
<p><b>Type:</b> Command-line and GUI steganography tool (JPEG/WAV)</p>
<p>Steghide embeds data in JPEG and WAV files. Supports password-protected embedding and extraction. Steghide UI provides a graphical wrapper.</p>
<p><b>Key commands:</b></p>
<pre>
Embed:
  .\steghide.exe embed -ef &lt;secret file&gt; -cf &lt;audio file&gt; -sf &lt;output file&gt;

Extract:
  .\steghide.exe extract -sf &lt;audio file with message&gt; -xf &lt;output file&gt;
</pre>
<p><b>Lab usage:</b></p>
<ul>
  <li><i>Lab 3.2 (Steganography Tools):</i> Steghide UI crashed repeatedly even when run as administrator. CLI Steghide was used successfully, hiding <i>"hi there"</i> in a JPEG.</li>
  <li><i>Lab 3.4 (Steganography in Audio):</i> Used via command line to embed text files into WAV audio files and extract them. Note: the tool does not support hiding multiple text files in a single operation.</li>
</ul>

<hr>

<h3>Stegano (Python library)</h3>
<p><b>Type:</b> Python steganography library</p>
<p>Implements LSB (Least Significant Bit) steganography in images and can hide images inside other images.</p>
<p><b>Key commands:</b></p>
<pre>
pip3 install stegano

stegano-lsb hide -i input.png -m "Secret Message" -e UTF-32LE -o output.png
stegano-lsb reveal -i output.png -e UTF-32LE

stegano-lsb hide -i input.png -f secret_image.jpg -o output2.png
stegano-lsb reveal -i output2.png -o secret_image_output.jpeg
</pre>
<p><b>Lab usage:</b></p>
<ul>
  <li><i>Lab 3.2 (Steganography Tools):</i> Used to hide text and an image inside PNG files. Visual comparison showed no perceptible difference between input and output when using LSB. If stegano-lsb is not found after install, the Scripts directory must be added to the system PATH via Environment Variables.</li>
</ul>

<hr>

<h3>Snow.exe</h3>
<p><b>Type:</b> Whitespace steganography tool</p>
<p>Hides messages inside text files by appending whitespace characters (tabs and spaces) at line ends. Tabs represent binary 1 and spaces represent binary 0. Hidden data is invisible in standard text editors and web browsers.</p>
<p><b>Lab usage:</b></p>
<ul>
  <li><i>Lab 3.4 (Steganography in Audio):</i> Used to create a text file with a hidden whitespace-encoded message for embedding in an audio carrier.</li>
</ul>

<hr>

<h3>Spam Mimic</h3>
<p><b>Type:</b> Web-based linguistic steganography tool</p>
<p>Encodes a short message as a lengthy spam-style email. Two variants: standard whitespace/tab encoding and Cyrillic character substitution (more resistant to automated scanning).</p>
<p><b>Lab usage:</b></p>
<ul>
  <li><i>Lab 3.2 (Steganography Tools):</i> Used to encode the message <i>"Have you ever listened to Pepper Steak?"</i> as a multi-paragraph spam email and email it to a lab partner for decoding. A second variant used Cyrillic substitution to further disguise the encoded output.</li>
</ul>

<hr>

<h3>yt-dlp (YouTube DL)</h3>
<p><b>Type:</b> Command-line video/audio downloader</p>
<p>Downloads video and audio from YouTube and other platforms. Used to obtain source audio files for steganographic embedding.</p>
<p><b>Key command:</b></p>
<pre>
.\yt-dlp.exe https://youtu.be/oJOaMkVapcg
</pre>
<p><b>Lab usage:</b></p>
<ul>
  <li><i>Lab 3.4 (Steganography in Audio):</i> Used to download <i>bbcooper - cant let it drop</i> as the carrier audio file before conversion to WAV.</li>
</ul>

<hr>

<h3>CloudConvert</h3>
<p><b>Type:</b> Online file conversion service</p>
<p>A web-based file converter used to convert MP4 video files to WAV audio format, since Steghide requires WAV for audio steganography.</p>
<p><b>Lab usage:</b></p>
<ul>
  <li><i>Lab 3.4 (Steganography in Audio):</i> Used to convert the downloaded MP4 to WAV. Resulting file SHA256: <code>85fb9956e45b46adc371283529ae81b1cf2345cbe301120f85cdf53937b0467c</code>, MD5: <code>db6cccbf921f2aadd256f9e94c18fb71</code>.</li>
</ul>

<hr>

<h2 id="recovery">6. File Recovery Tools</h2>

<h3>PhotoRec</h3>
<p><b>Type:</b> Open-source file carving and recovery tool</p>
<p>Recovers files based on file signatures (magic bytes) rather than file system metadata, allowing recovery even after formatting.</p>
<p><b>Lab usage:</b></p>
<ul>
  <li><i>Lab 5.5 (File System Recovery):</i> Used via <code>photorec_win.exe</code> to recover files from formatted NTFS volumes. Successfully recovered 3 files from the evidence volume.</li>
</ul>

<hr>

<h3>Recoverit / Wondershare Recover</h3>
<p><b>Type:</b> Commercial file recovery tool</p>
<p>A GUI-based application for scanning drives for deleted and wiped files.</p>
<p><b>Lab usage:</b></p>
<ul>
  <li><i>Lab 5.5 (File System Recovery):</i> Used to enumerate file names from wiped volumes. Successfully identified deleted folders: RecycleBin, Docs, EXE, Photos, and S-1-5-21-X (user SID folder). The free version required a paid upgrade to view recovered file content.</li>
</ul>

<hr>

<h2 id="crypto">7. Cryptography Tools</h2>

<h3>CrypTool 2</h3>
<p><b>Type:</b> Open-source cryptography education and analysis platform</p>
<p>A visual, workflow-based cryptography tool. Users build workspaces by connecting tiles representing encryption, decryption, encoding, and analysis operations.</p>
<p><b>Use cases:</b></p>
<ul>
  <li>Encrypting and decrypting Caesar cipher text</li>
  <li>Breaking Caesar ciphers via character frequency analysis (no key required)</li>
  <li>AES encryption and decryption of plaintext and files</li>
  <li>AES key brute-forcing via KeySearcher (last N bytes)</li>
  <li>Monoalphabetic substitution cipher analysis</li>
</ul>
<p><b>Lab usage:</b></p>
<ul>
  <li><i>Lab 4.3 (CrypTool) Deliverable 1:</i> Decrypted <code>Znoy oy jkrobkxghrk 1. Ckrr vrgekj</code> with Caesar key 6, yielding <i>"THIS IS DELIVERABLE 1. WELL PLAYED"</i>.</li>
  <li><i>Deliverable 2:</i> Used the Caesar Analysis using Character Frequencies template to break a cipher without knowing the key. Found key 7, plaintext: <i>"Wow, you decrypted me that quickly?"</i></li>
  <li><i>Deliverable 3:</i> Built an AES encrypt/decrypt workspace with plaintext input and hexadecimal ciphertext output.</li>
  <li><i>Deliverable 4:</i> Used AES Cipher (text input) template in ECB mode, then entered first 13 bytes of the key into KeySearcher to brute-force the remaining 3 bytes.</li>
  <li><i>Deliverable 5:</i> Encrypted and decrypted a JPG image file using AES within CrypTool.</li>
  <li><i>Deliverable 6:</i> Analyzed a real intercepted cipher from the 2004 Carlie Brucia murder case (Joseph Smith). Used a monoalphabetic substitution analyzer with a reverse string operation to decode a handwritten encrypted message sent from prison, revealing Smith's confession about disposing of evidence.</li>
</ul>

<hr>

<h2 id="windows-native">8. Windows Native Commands Used as Tools</h2>

<h3>echo / type / more</h3>
<p>Standard Windows shell commands used for creating files, file tunneling, hiding data in ADS, and reading file contents.</p>
<p><b>Key usages:</b></p>
<pre>
echo "text" &gt; file.txt
  (create a text file)

del file.txt &amp;&amp; echo new content &gt; file.txt
  (file tunneling: delete and recreate in one chained command to inherit MFT record)

echo secret &gt; file.txt:hidden.txt
  (write data to an Alternate Data Stream)

type source.exe &gt; file.txt:hidden.exe
  (copy a binary file into an ADS)

more &lt; file.txt:hidden.txt
  (read ADS content)
</pre>

<hr>

<h3>dir /r and dir /a</h3>
<p>List directory contents with varying levels of detail.</p>
<pre>
dir /a    (show all files including hidden)
dir /r    (show ADS streams alongside regular files)
</pre>
<p><b>Lab usage:</b> In the ADS lab, <code>dir /a</code> showed no evidence of the hidden stream but <code>dir /r</code> revealed <code>file1.txt:hidden.txt:$DATA</code>, confirming the presence of an Alternate Data Stream.</p>

<hr>

<h3>mklink</h3>
<p>Creates symbolic links. Used in the ADS lab to create a symlink pointing to an executable hidden inside an ADS, enabling it to be launched on modern Windows versions.</p>
<pre>
mklink runme.exe file2.txt:DCode.exe
start runme.exe
</pre>
<p><b>Lab usage:</b> Successfully launched <code>DCode.exe</code> hidden inside the ADS of <code>file2.txt</code>. The <code>wmic</code> method for the same purpose failed as wmic was not recognized on the lab system.</p>

<hr>

<h3>notepad</h3>
<p>Used to directly open and read Alternate Data Stream content.</p>
<pre>
notepad file1.txt:hidden.txt
</pre>

<hr>

<h3>PowerShell Get-FileHash</h3>
<p>Used to compute SHA256 and MD5 hashes of files.</p>
<pre>
Get-FileHash -Algorithm SHA256 .\audio.wav
Get-FileHash -Algorithm MD5 .\audio.wav
</pre>
<p><b>Lab usage:</b></p>
<ul>
  <li><i>Lab 3.4 (Steganography in Audio):</i> Used to hash WAV files before and after steganographic embedding to document file integrity.</li>
</ul>

<hr>

<h2 id="detection">9. Detection &amp; Anti-Anti-Forensics Summary</h2>

<h3>Detecting Timestomping</h3>
<ol>
  <li><b>$SIA vs $FNA mismatch:</b> If Standard Information Attribute and File Name Attribute timestamps differ, tampering is likely. Timestomp and NewFileTime only modify $SIA.</li>
  <li><b>Impossible timestamps:</b> Modification time predating creation time, or dates far in the future (e.g. year 2222), are obvious indicators.</li>
  <li><b>MFT entry number vs timestamp plausibility:</b> MFT entries are assigned sequentially. A very low entry number with a recent timestamp or vice versa is suspicious.</li>
  <li><b>$LogFile and $UsnJrnl:</b> These records contain original timestamps and file change events that timestomping tools cannot retroactively alter.</li>
  <li><b>LNK files (LECmd):</b> Windows auto-generates LNK files when files are opened. Comparing LNK Target Created timestamps against the file's current $SIA Created timestamp reveals discrepancies.</li>
  <li><b>Prefetch files:</b> If timestomp.exe was run locally, a prefetch entry for it will exist on the system.</li>
  <li><b>Registry and event logs:</b> Process execution records and metadata overwrites may be preserved here.</li>
</ol>

<h3>Detecting VeraCrypt / Encrypted Volumes</h3>
<ol>
  <li><b>Entropy analysis:</b> A VeraCrypt volume shows entropy near 8.0. The lab measured approximately <b>7.9999998</b>.</li>
  <li><b>Registry artifacts:</b> Presence of <code>VeraCrypt.sys</code>, <code>VeraCrypt.exe</code>, and <code>VeraCrypt.lnk</code> confirms VeraCrypt was installed and used.</li>
  <li><b>No file signature:</b> VeraCrypt intentionally avoids signatures. Header inspection will not identify the container.</li>
  <li><b>Hidden volume detection:</b> Look for two GUID mount points referencing the same container file with different access timestamps, indicating both the outer and hidden volumes were mounted at different times.</li>
</ol>

<h3>Detecting EFS Encryption</h3>
<ol>
  <li><b>$SIA File Type Flag:</b> EFS-encrypted files have flag <code>0x00004020</code> (the <code>0x4000</code> bit indicates EFS encryption).</li>
  <li><b>$DATA Attribute Flag:</b> The $DATA stream has flag <code>0x0040</code> when content is EFS-encrypted.</li>
  <li><b>$Logged_Utility_Stream ($EFS):</b> Presence of this stream confirms EFS encryption. It stores encryption key blobs and user SIDs required for decryption. In the lab, this stream was 720 bytes and allocated one cluster (4096 bytes) with 3,376 bytes of slack.</li>
  <li><b>FTK Imager:</b> EFS-encrypted files are visible in the directory tree but their content cannot be read from a forensic image without the correct private key.</li>
</ol>

<h3>Detecting ADS (Alternate Data Streams)</h3>
<ol>
  <li><code>dir /r</code> in Command Prompt lists ADS entries alongside regular files.</li>
  <li>FTK Imager and similar forensic tools expose ADS streams in their file listings.</li>
  <li>MFT Browser shows additional $DATA attributes (non-default stream names) within MFT records.</li>
</ol>

<h3>Detecting Data Hidden in NTFS $EA</h3>
<ol>
  <li>EaQuery64.exe can query a file for $EA attribute content.</li>
  <li>MFT Browser will show the $EA attribute on any file that has extended attribute data attached.</li>
  <li>The $EA attribute is limited to 65,535 bytes total per file.</li>
</ol>

<hr>
<p><i>FOR-380 Anti-Forensics &mdash; Champlain College &middot; Computer &amp; Digital Forensics Program</i></p>

</body>
</html>