<!DOCTYPE html>
<html><head></head></html><body>
<table>
<h3><b><i>System Administration Sprint</i></b></h3>
<tr><th>Image</th></tr>
<tr><td>
<img src="https://github.com/user-attachments/assets/1be50570-9f70-4713-9c08-ed25c7c7b99f">
</td></tr>
<tr><td>
<img src="https://github.com/user-attachments/assets/ba0a4b47-75b9-48fa-82cc-0c8f9de8be38">
</td></tr>
<tr><td>
<img src="https://github.com/user-attachments/assets/e33fe663-0e13-435a-b6f1-2176b690de51">
</td></tr>
<tr><td>
<img src="https://github.com/user-attachments/assets/d004cf82-073e-4e92-8a7b-66adf6275862">
</td></tr>
<tr><td>
<img src="https://github.com/user-attachments/assets/94e8ef40-efda-4acc-9def-dfe5ed0f4d7f">
</td></tr>
</table>
<hr><br>
<h3><b><i>System Hardening Sprint</i></b></h3>
<div><h4><--- Disclaimer ---></h4>
<p>The two scripts i originally planned on using planned on creating a local user and restricting said users logon_hours so that they could only access the Windows boxes on Monday/Tuesday between 9AM and 5PM. I changed this so that instead it would create a active directory user without authentication rights to the AD box "mgmt01-east"</p></div>
<table>
<tr><th>Image</th></tr>
<tr><td>
<img src="https://github.com/user-attachments/assets/f885a1ce-c0ae-4ec0-b537-16bd7245f556">
</td></tr>
<tr><td>
<img src="https://github.com/user-attachments/assets/4eb39e43-5de3-4e3e-a450-8be182a40bd1">
</td></tr>
<tr><td>
<img src="https://github.com/user-attachments/assets/0e3e9f96-519f-4636-bf9e-8f243bc63de1">
</td></tr>
<tr><td>
<img src="https://github.com/user-attachments/assets/55f3a8f9-f282-4593-8651-e0398a01c91c">
</td></tr>
<tr><td>
<img src="https://github.com/user-attachments/assets/95d7f350-64ea-42c6-9b06-d5b83bbaa94c">
</td></tr>
</table>
<hr>

<table>
<tr><th>Command</th><th>Image</th></tr>
<tr><td>
<img src="https://github.com/user-attachments/assets/d78065ca-17e4-40ce-9f05-83059e689fbd">
</td></tr>
<tr><td>
<img src="https://github.com/user-attachments/assets/2a09aa7e-5290-46b4-9c5e-df0e63d384df">
</td></tr>
<tr><td>
<img src="https://github.com/user-attachments/assets/6baeb81d-db0f-4e81-8e2e-52773f32c2d7">
</td></tr>
<tr><td>
<img src="https://github.com/user-attachments/assets/c0c1d3b1-fd9f-4825-8888-fd94a1ba09d7">
</td></tr>
<tr><td>
<img src="https://github.com/user-attachments/assets/cbd50100-cc0e-4fae-94df-b29b6341b3bc">
</td></tr>
</table>
<hr><br>
<h3><b><i>Deliverable 1: Playbook 1 -- Sprint Success</i></b></h3>
<img src="https://github.com/user-attachments/assets/ff0f7c4f-54ea-405c-bb61-b64c0842f339">
<table>
<tr><td>
<p>>- name: Disable SMBv1 & local admin on Windows Server</p>
<p>>  hosts: windowsAD</p>
<p>>  tasks:</p>
<p>>    - name: Disable Local Administrator account via GPO</p>
<p>>      win_user:</p>
<p>>        name: Administrator</p>
<p>>        account_disabled: yes</p>
<p>>    - name: Disable SMBv1 feature</p>
<p>>      win_feature:</p>
<p>>        name: FS-SMB1</p>
<p>>        state: absent</p>
</td></tr>
</table>
<h3><b><i>Deliverable 2: Playbook 2 -- Sprint Success</i></b></h3>
<img src="https://github.com/user-attachments/assets/cb3dcfa1-4891-4bae-9dac-1ae0d18bde60">
<table>
<tr><td>
<p>>- name: Create a New AD user account and restrict MGMT01-east access</p>
<p>>  hosts: windowsAD</p>
<p>>  vars_prompt:</p>
<p>>    - name: ad_user</p>
<p>>      prompt: "Please enter the name of the AD user you wish to create"</p>
<p>>      private: no</p>
<p>></p>
<p>>    - name: ad_pass</p>
<p>>      prompt: "Enter the password for your AD user account"</p>
<p>>      private: yes</p>
<p>></p>
<p>>  tasks:</p>
<p>>    - name: Creating Active Directory user</p>
<p>>      win_domain_user:</p>
<p>>        name: "{{ ad_user }}"</p>
<p>>        password: " {{ ad_pass }}"</p>
<p>>        state: present</p>
<p>>        update_password: on_create</p>
<p>>        path: "OU=testcorrect,DC=east,DC=local"</p>
<p>>        groups:</p>
<p>>          - "Domain Users"</p>
<p>></p>
<p>>    - name: Restrict logon on MGMT01-EAST deny logon local</p>
<p>>      win_group:</p>
<p>>        name: "Deny logon locally"</p>
<p>>        members: "{{ ad_user }}"</p>
<p>>        state: present</p>
</td></tr>
</table>
<h3><b><i>Deliverable 3: Playbook 3 -- Sprint Success</i></b></h3>
<table>
<tr><td>
<p>>- name: Windows Auditing & Hardening</p>
<p>>  hosts: windows</p>
<p>>  tasks:</p>
<p>>    - name:  enablelogging</p>
<p>>      win_regedit:</p>
<p>>        path: HKLM:\Software\Policies\Microsoft\Windows\EventLog\Security</p>
<p>>        name: AuditLogonEvents</p>
<p>>        data: 1</p>
<p>>        type: dword</p>
<p>>    - name: Restrict Control panel access for standard users</p>
<p>>      win_regedit:</p>
<p>>        path: HKCU:\Software\Microsoft\Windows\CurrentVersion\Policies\Explorer</p>
<p>>        name: NoControlPanel</p>
<p>>        data: 1</p>
<p>>        type: dword</p>
<p>>    - name: Prevent SAM anon enumerations</p>
<p>>      win_regedit:</p>
<p>>        path: HKLM:\System\CurrentControlSet\Control\Lsa</p>
<p>>        name: RestrictAnonymous</p>
<p>>        data: 1</p>
<p>>        type: dword</p>
</td></tr>
</table>
</body>