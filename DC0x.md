Domain joined DC02:

<img width="741" height="267" alt="image" src="https://github.com/user-attachments/assets/e314fe1e-d404-4f0e-9d5e-569cca08d7c9" />

adding DC02 as domain controller:

<img width="753" height="578" alt="image" src="https://github.com/user-attachments/assets/c49f4dee-4fdc-40c5-aab9-611f302b090c" />

Set DNS for DC01 and DC02 to point to themselves and eachother:

<img width="542" height="280" alt="image" src="https://github.com/user-attachments/assets/37bf6f14-7e3c-49e1-b0dd-fb2b06ff49f1" />

<img width="386" height="161" alt="image" src="https://github.com/user-attachments/assets/0e4bd34d-cf09-4298-af57-821632be545d" />

I then had to go into all the windows machines and update the DNS settings to have both DNS servers as the primary and alternate.

<img width="366" height="181" alt="image" src="https://github.com/user-attachments/assets/f10d5ebe-894d-4bb6-82a0-189478872b23" />

DNS lookup zones:

<img width="758" height="515" alt="{0CB24E34-4A4F-4E7B-83D4-7EE077792BF1}" src="https://github.com/user-attachments/assets/6c645222-8d1f-4d12-b79e-246bc493bc3b" />

<img width="759" height="526" alt="{9B33FCF9-F5B4-46DB-B0C1-DCCE89E202DE}" src="https://github.com/user-attachments/assets/ea1130c7-7f8e-4f24-b7e3-ffb468d1bf82" />

<img width="757" height="521" alt="{14DCC3C2-0B52-4C13-B571-E340433DED99}" src="https://github.com/user-attachments/assets/87def808-fb9a-4592-a596-9f4245d8f212" />

## OpenSSH setup for Ansible

````
#check if installed
Get-WindowsCapability -Online | Where-Object Name -like 'OpenSSH*'

# Install
Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0

# Start and set startup
Start-Service sshd
Set-Service -Name sshd -StartupType 'Automatic'

Set-ItemProperty "HKLM:\Software\Microsoft\Powershell\1\ShellIds" -Name ConsolePrompting -Value $true

New-ItemProperty -Path HKLM:\SOFTWARE\OpenSSH -Name DefaultShell -Value "C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe" -PropertyType String -Force

## Set firewall rules
New-NetFirewallRule -Name sshd -DisplayName 'OpenSSH Server (sshd)' -Enabled True -Direction Inbound -Protocol TCP -Action Allow -LocalPort 22
````

## working
<img width="741" height="291" alt="{66F183E9-CE9B-4C2B-81C5-F5C7FDDF9AE6}" src="https://github.com/user-attachments/assets/74aede52-0419-485f-9ac4-6c5f5db113d6" />


***
### Installing SSH via PowerShell on DC02
1. **Enter the terminal by inputting 15**
2. **Check to see if OpenSSH is installed; if not install it:**
* Looks like:
<img width="1331" height="698" alt="image" src="https://github.com/user-attachments/assets/471ed470-e042-4fde-bcd2-fe0785090b95" />

3. **Start the Service**
* Set-Service -Name sshd -StartupType 'Automatic'
* Start-Service sshd
4. **Ensure OpenSSH installation and Set Powershell to be the Default Shell for SSH:**
* Looks like: <img width="1335" height="700" alt="image" src="https://github.com/user-attachments/assets/080f0f0c-4d8c-40de-9608-9a3094b30b17" />


