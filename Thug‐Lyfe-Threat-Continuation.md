<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>THUG.Lyfe Malware Analysis | System Audit Comparison</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>
    <header>
        <div class="container">
            <div class="header-content">
                <div class="logo">
                    <h1>🛡️ THUG.Lyfe Threat Group Investigation</h1>
                    <p class="subtitle">System Audit Comparison & Fact Finding</p>
                </div>
                <div class="metadata">
                    <p><strong>Course:</strong> FOR 350 - Malware Analysis</p>
                    <p><strong>Author:</strong> Connor East</p>
                    <p><strong>Date:</strong> October 25, 2025</p>
                </div>
            </div>
        </div>
    </header>

    <nav class="sticky-nav">
        <div class="container">
            <ul>
                <li><a href="#executive-summary">Executive Summary</a></li>
                <li><a href="#evidence">Original Evidence</a></li>
                <li><a href="#findings">Key Findings</a></li>
                <li><a href="#anti-forensics">Anti-Forensics</a></li>
                <li><a href="#remediation">Remediation</a></li>
            </ul>
        </div>
    </nav>

    <main class="container">
        <section id="executive-summary" class="section">
            <h2>Executive Summary</h2>
            <div class="summary-box">
                <p>This forensic analysis compares two system audits: a baseline audit (SystemAudit-prior.csv) taken before malware execution and a post-infection audit (SystemAudit.csv) taken after running "thug_simulator.exe". The investigation reveals sophisticated malware behavior combining persistence mechanisms with aggressive anti-forensics techniques designed to conceal the attack.</p>
            </div>

            <div class="alert alert-critical">
                <h3>⚠️ Assessment</h3>
                <p>The attack demonstrates <strong>advanced threat actor capabilities</strong> with a clear focus on persistence, privilege escalation, and evidence destruction. The comprehensive anti-forensics measures indicate awareness of digital forensic techniques and deliberate attempts to evade detection and analysis.</p>
            </div>

            <div class="grid">
                <div class="card">
                    <h3>Known Malware</h3>
                    <ul class="malware-list">
                        <li><code>svchost.exe</code>
                            <span class="hash">MD5: 5207fe630502c3ff2515dd49683c9b2e</span>
                        </li>
                        <li><code>SecurityAdvisory.docm</code></li>
                        <li><code>FrontPage.jpg</code></li>
                    </ul>
                </div>

                <div class="card">
                    <h3>System Activity</h3>
                    <ul>
                        <li><strong>35</strong> recent file shortcuts cleared</li>
                        <li><strong>2</strong> registry keys modified</li>
                        <li><strong>1</strong> scheduled task created</li>
                        <li><strong>2</strong> admin accounts created</li>
                        <li><strong>6</strong> Windows services activated</li>
                    </ul>
                </div>
            </div>

            <div class="card">
                <h3>Created Files (C:\Users\All Users\*)</h3>
                <div class="file-grid">
                    <code>account.dat</code>
                    <code>apps.dat</code>
                    <code>autorun.dat</code>
                    <code>config.dat</code>
                    <code>connections.dat</code>
                    <code>dns.dat</code>
                    <code>jobs.dat</code>
                    <code>network.dat</code>
                    <code>services.dat</code>
                    <code>userlist.dat</code>
                </div>
            </div>
        </section>

        <section id="evidence" class="section">
            <h2>Original Evidence</h2>
            <table class="evidence-table">
                <thead>
                    <tr>
                        <th>File</th>
                        <th>MD5 Hash</th>
                    </tr>
                </thead>
                <tbody>
                    <tr>
                        <td><code>data1.bin</code></td>
                        <td><code>92910b8ec24ace49e3a6eecf3670ff57</code></td>
                    </tr>
                    <tr>
                        <td><code>data2.bin</code></td>
                        <td><code>5207fe630502c3ff2515dd49683c9b2e</code></td>
                    </tr>
                    <tr>
                        <td><code>data3.bin</code></td>
                        <td><code>7fd126c4884e6d837e2ba80208163cfe</code></td>
                    </tr>
                    <tr>
                        <td><code>data4.bin</code></td>
                        <td><code>6a2366799b5474a70e782666fb074e9f</code></td>
                    </tr>
                    <tr>
                        <td><code>thug_simulator.exe</code></td>
                        <td><code>5682fbfe820380bb5ffcba682eacbc0a</code></td>
                    </tr>
                    <tr>
                        <td><code>thuglyfe.zip</code></td>
                        <td><code>b2662574a0ea125347cdab991829a913</code></td>
                    </tr>
                </tbody>
            </table>
        </section>

        <section id="findings" class="section">
            <h2>Analysis By Category</h2>

            <div class="finding">
                <div class="finding-header">
                    <h3>🔧 Windows Services</h3>
                    <span class="badge badge-high">HIGH PRIORITY</span>
                </div>
                <p><strong>Items Found:</strong> 7 | <strong>Location:</strong> System Services && Tasks</p>
                
                <p>Six Windows services changed from 'Stopped' to 'Running' between audits. While these are legitimate system services, they can be used by malware to hide malicious processes.</p>

                <div class="grid">
                    <div>
                        <h4>Services Changed:</h4>
                        <ul>
                            <li>Capability Access Manager Service</li>
                            <li>Client License Service</li>
                            <li>Microsoft Password Container</li>
                            <li>Program Compatibility Assistant Server</li>
                            <li>Windows Backup</li>
                            <li>Windows Modules Installer</li>
                        </ul>
                    </div>
                    <div>
                        <h4>Task Created:</h4>
                        <ul>
                            <li><code>WindowsUpdateCheck</code> scheduled task</li>
                        </ul>
                        <div class="alert alert-warning">
                            <p>This task runs a malicious <code>svchost.exe</code> from:</p>
                            <code>C:\ProgramData\SecurityUpdate\</code>
                        </div>
                    </div>
                </div>
            </div>

            <div class="finding">
                <div class="finding-header">
                    <h3>👥 Users & Groups</h3>
                    <span class="badge badge-high">HIGH PRIORITY</span>
                </div>
                <p><strong>Items Found:</strong> 2 | <strong>Location:</strong> User Groups and Local Users</p>
                
                <p>Two administrative users were created with hardcoded passwords, both added to the Administrators group.</p>

                <table class="finding-table">
                    <thead>
                        <tr>
                            <th>Created User</th>
                            <th>Password</th>
                            <th>Group Membership</th>
                        </tr>
                    </thead>
                    <tbody>
                        <tr>
                            <td><code>Administators</code></td>
                            <td><code>Secur1ty@2025</code></td>
                            <td>Users, Administrators</td>
                        </tr>
                        <tr>
                            <td><code>SYSTEM_SERVICE</code></td>
                            <td><code>SVC@Admin99</code></td>
                            <td>Users, Administrators</td>
                        </tr>
                    </tbody>
                </table>
            </div>

            <div class="finding">
                <div class="finding-header">
                    <h3>📝 Registry Keys</h3>
                    <span class="badge badge-high">HIGH PRIORITY</span>
                </div>
                <p><strong>Items Found:</strong> 2 | <strong>Location:</strong> Registry [HKCU]</p>
                
                <p>Two registry keys were edited to establish persistence. Both now point to the malicious svchost.exe.</p>

                <table class="finding-table">
                    <thead>
                        <tr>
                            <th>Registry Key</th>
                            <th>Registry Location</th>
                            <th>Data</th>
                        </tr>
                    </thead>
                    <tbody>
                        <tr>
                            <td><code>WindowsDefender</code></td>
                            <td><code>HKCU\Software\Microsoft\Windows\CurrentVersion\Run</code></td>
                            <td><code>C:\ProgramData\SecurityUpdate\svchost.exe</code></td>
                        </tr>
                        <tr>
                            <td><code>SYSTEM_SERVICE</code></td>
                            <td><code>HKCU\Software\Microsoft\Windows\CurrentVersion\RunOnce</code></td>
                            <td><code>C:\ProgramData\SecurityUpdate\svchost.exe</code></td>
                        </tr>
                    </tbody>
                </table>
            </div>

            <div class="finding">
                <div class="finding-header">
                    <h3>🦠 Malware Files</h3>
                    <span class="badge badge-high">HIGH PRIORITY</span>
                </div>
                
                <table class="finding-table">
                    <thead>
                        <tr>
                            <th>File</th>
                            <th>Location</th>
                            <th>MD5 Hash</th>
                        </tr>
                    </thead>
                    <tbody>
                        <tr>
                            <td><code>svchost.exe</code></td>
                            <td><code>C:\Users\All Users\SecurityUpdate</code></td>
                            <td><code>5207fe630502c3ff2515dd49683c9b2e</code></td>
                        </tr>
                        <tr>
                            <td><code>SecurityAdvisory.docm</code></td>
                            <td><code>C:\Users\IEUser\Documents</code></td>
                            <td><code>92910b8ec24ace49e3a6eecf3670ff57</code></td>
                        </tr>
                        <tr>
                            <td><code>frontpage.jpg</code></td>
                            <td><code>C:\Users\public\pictures\</code></td>
                            <td><code>6a2366799b5474a70e782666fb074e9f</code></td>
                        </tr>
                    </tbody>
                </table>
            </div>

            <div class="finding">
                <div class="finding-header">
                    <h3>📄 .dat File Creation</h3>
                    <span class="badge badge-low">LOW PRIORITY</span>
                </div>
                <p><strong>Items Found:</strong> 10 | <strong>Location:</strong> C:\Users\All Users</p>
                
                <p>The malware performs host and network information enumeration. These files contain system reconnaissance data.</p>

                <table class="finding-table">
                    <thead>
                        <tr>
                            <th>File</th>
                            <th>Creation Time</th>
                            <th>Purpose</th>
                        </tr>
                    </thead>
                    <tbody>
                        <tr><td><code>accounts.dat</code></td><td>10/25/2025 9:06:04</td><td>Lists all accounts and SID Numbers</td></tr>
                        <tr><td><code>apps.dat</code></td><td>10/25/2025 9:06:04</td><td>Lists HKEY registry keys for installed programs</td></tr>
                        <tr><td><code>autorun.dat</code></td><td>10/25/2025 9:06:04</td><td>Lists items scheduled to autorun</td></tr>
                        <tr><td><code>config.dat</code></td><td>10/25/2025 9:06:04</td><td>Lists base hardware information</td></tr>
                        <tr><td><code>connections.dat</code></td><td>10/25/2025 9:06:04</td><td>Lists all active connections [Open Ports]</td></tr>
                        <tr><td><code>dns.dat</code></td><td>10/25/2025 9:06:04</td><td>Tests DNS monitoring and network connectivity</td></tr>
                        <tr><td><code>jobs.dat</code></td><td>10/25/2025 9:06:04</td><td>Lists all active applications and jobs in the queue</td></tr>
                        <tr><td><code>network.dat</code></td><td>10/25/2025 9:06:04</td><td>Lists ethernet status to confirm network connectivity</td></tr>
                        <tr><td><code>services.dat</code></td><td>10/25/2025 9:06:04</td><td>Lists all active services</td></tr>
                        <tr><td><code>userlist.dat</code></td><td>10/25/2025 9:06:04</td><td>Lists all accounts</td></tr>
                    </tbody>
                </table>
            </div>
        </section>

        <section id="anti-forensics" class="section">
            <h2>Anti-Forensics Techniques</h2>
            
            <div class="alert alert-critical">
                <h3>🚨 Overview</h3>
                <p>The THUG.lyfe threat group employed a <strong>multi-layered anti-forensics strategy</strong> designed to systematically eliminate evidence of their activities. This section documents three distinct categories of evidence destruction detected between baseline and post-infection audits.</p>
            </div>

            <div class="finding">
                <div class="finding-header">
                    <h3>🗑️ Event Log Removal</h3>
                    <span class="badge badge-critical">CRITICAL</span>
                </div>
                
                <p>Three critical Windows event logs were completely cleared on <code>2025-10-26T04:06:15Z</code> by the IEuser account.</p>

                <table class="finding-table">
                    <thead>
                        <tr>
                            <th>Log Type</th>
                            <th>Event ID</th>
                            <th>Cleared By</th>
                            <th>Timestamp</th>
                        </tr>
                    </thead>
                    <tbody>
                        <tr>
                            <td>Security</td>
                            <td>1102</td>
                            <td>IEuser</td>
                            <td>2025-10-26T04:06:15Z</td>
                        </tr>
                        <tr>
                            <td>System</td>
                            <td>104</td>
                            <td>IEuser</td>
                            <td>2025-10-26T04:06:15Z</td>
                        </tr>
                        <tr>
                            <td>Application</td>
                            <td>104</td>
                            <td>IEuser</td>
                            <td>2025-10-26T04:06:15Z</td>
                        </tr>
                    </tbody>
                </table>

                <div class="code-block">
                    <h4>Commands Used:</h4>
                    <pre><code>wevtutil cl Security >nul 2>&1
wevtutil cl System >nul 2>&1
wevtutil cl Application >nul 2>&1</code></pre>
                </div>

                <div class="grid">
                    <div class="card">
                        <h4>❌ Artifacts Lost:</h4>
                        <ul>
                            <li>Process creation events (Event ID 4688)</li>
                            <li>Account logon events (Event ID 4624/4625)</li>
                            <li>Service installation events (Event ID 4697, 7045)</li>
                            <li>Scheduled task creation events (Event ID 4698)</li>
                            <li>Registry modification events</li>
                            <li>Failed authentication attempts</li>
                        </ul>
                    </div>
                    <div class="card">
                        <h4>✅ Artifacts Remaining:</h4>
                        <ul>
                            <li>Event ID 1102: "The audit log was cleared"</li>
                            <li>Event ID 104: "The System log file was cleared"</li>
                            <li>Event ID 104: "The Application log file was cleared"</li>
                        </ul>
                    </div>
                </div>
            </div>

            <div class="finding">
                <div class="finding-header">
                    <h3>📝 Asefa.bat Detection</h3>
                    <span class="badge badge-high">HIGH PRIORITY</span>
                </div>
                
                <p>A batch file was created and deleted during execution. The file performed system enumeration and established persistence mechanisms.</p>

                <div class="code-block">
                    <h4>Key Commands Executed:</h4>
                    <pre><code>systeminfo
ipconfig /all
netstat -ano
net user
net localgroup administrators
tasklist /v
schtasks /query /fo LIST /v
wmic product get name,version
wmic startup get caption,command

# Persistence
reg add "HKCU\Software\Microsoft\Windows\CurrentVersion\Run" /v "SecurityUpdater" ...
schtasks /create /tn "SecurityUpdateTask" ...

# File Hiding
attrib +h +s C:\ProgramData\*.txt
attrib +h +s C:\ProgramData\SecurityUpdate

# User Creation
net user Adminstator Security@2025 /add
net user /add SYSTEM_SERVICE SVC@Admin99
net localgroup Administrators Adminstrator /add</code></pre>
                </div>
            </div>

            <div class="finding">
                <div class="finding-header">
                    <h3>🗂️ Windows File Deletion</h3>
                    <span class="badge badge-medium">MEDIUM PRIORITY</span>
                </div>
                
                <p><strong>35 Windows Recent Files</strong> (.lnk shortcuts) were systematically deleted from:</p>
                <code>C:\Users\IEUser\AppData\Roaming\Microsoft\Windows\Recent\</code>

                <div class="code-block">
                    <h4>Command Used:</h4>
                    <pre><code>del /F /Q "%APPDATA%\Microsoft\Windows\Recent\*.*" >nul 2>&1</code></pre>
                </div>

                <div class="alert alert-warning">
                    <h4>Forensic Impact:</h4>
                    <p>Recent Files are invaluable for timeline reconstruction. By deleting these, the attacker eliminated a critical timeline artifact that would have shown:</p>
                    <ul>
                        <li>When the malware sample was downloaded</li>
                        <li>What analysis tools were used</li>
                        <li>What documents were accessed</li>
                        <li>What folders were explored</li>
                    </ul>
                </div>
            </div>
        </section>

        <section id="remediation" class="section">
            <h2>Removal & Remediation</h2>
            
            <div class="alert alert-info">
                <p>A PowerShell script has been created to remove all artifacts and services left by the malware execution. The script is available as <code>malwareshutdown2.ps1</code>.</p>
            </div>

            <div class="code-block">
                <h4>Removal Script Commands:</h4>
                <pre><code># Remove Malicious Users
Remove-LocalUser -Name "Administators" -Confirm:$false
Remove-LocalUser -Name "SYSTEM_SERVICE" -Confirm:$false

# Remove Registry Keys
Remove-ItemProperty -Path "HKCU:\Software\Microsoft\Windows\CurrentVersion\Run" `
    -Name "WindowsDefender" -Force -Confirm:$false
Remove-Item -Path "HKCU:\Software\Microsoft\Windows\CurrentVersion\RunOnce" `
    -Name "SYSTEM_SERVICE" -Force -Confirm:$false

# Remove Scheduled Task
Unregister-ScheduledTask -TaskName "WindowsUpdateCheck" -Confirm:$false

# Remove Malicious Directories
Remove-Item -Path "C:\Users\All Users\SecurityUpdate" -Recurse -Force

# Remove Malicious Files
Remove-Item -Path "C:\Users\IEUser\Documents\SecurityAdvisory.docm", `
    "C:\Users\public\pictures\frontpage.jpg", `
    "C:\Users\All Users\accounts.dat", `
    "C:\Users\All Users\apps.dat", `
    "C:\Users\All Users\autorun.dat", `
    "C:\Users\All Users\config.dat", `
    "C:\Users\All Users\dns.dat", `
    "C:\Users\All Users\jobs.dat", `
    "C:\Users\All Users\network.dat", `
    "C:\Users\All Users\services.dat", `
    "C:\Users\All Users\userlist.dat" -Force</code></pre>
            </div>

            <div class="grid">
                <div class="card">
                    <h3>Immediate Actions</h3>
                    <ol>
                        <li>Disconnect affected systems from network</li>
                        <li>Run removal script with administrative privileges</li>
                        <li>Verify all malicious users are removed</li>
                        <li>Check for additional persistence mechanisms</li>
                        <li>Review all administrative accounts</li>
                    </ol>
                </div>
                <div class="card">
                    <h3>Post-Remediation</h3>
                    <ol>
                        <li>Reset all administrative passwords</li>
                        <li>Review and restore event logs from backup</li>
                        <li>Scan for additional IOCs</li>
                        <li>Monitor for re-infection attempts</li>
                        <li>Update security monitoring rules</li>
                    </ol>
                </div>
            </div>
        </section>
    </main>

    <footer>
        <div class="container">
            <p>&copy; 2025 FOR 350 - Malware Analysis | Division of Information Technology & Sciences</p>
            <p>Department of Computer & Digital Forensics | Professor: Duane Dunston</p>
        </div>
    </footer>

    <script src="script.js"></script>
</body>
</html>