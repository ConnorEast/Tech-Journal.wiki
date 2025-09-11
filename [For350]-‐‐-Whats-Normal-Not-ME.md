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

</body></html>