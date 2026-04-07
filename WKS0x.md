### Signed in as champuser
1. Type lusrmgr.msc in Windows Search
2. Add a new user:
<img width="1345" height="1124" alt="image" src="https://github.com/user-attachments/assets/4f6378d9-a059-4173-bc21-c731568d0011" />

3. Adding to Administrators Group
<img width="648" height="926" alt="image" src="https://github.com/user-attachments/assets/ee59390d-ed22-480e-a832-4fbcc8fa9816" />

### Changing the Hostname
1. 
<img width="1300" height="534" alt="image" src="https://github.com/user-attachments/assets/5a1b948f-04ca-4654-8dbb-678f5e24bac2" />

### Configure IPv4 properties:
1. Should looks like:
<img width="808" height="919" alt="image" src="https://github.com/user-attachments/assets/674718f7-dcb8-45e8-8fef-4e3d2435ee6a" />


### Naviagte to pfsense and configure the fw gui

## After configuring pfsense our Workstations weren't able to ping champlain.edu
1. SO we **Enabled DNS Forwarding** via pfsense
2. Services --> DNS Resolver --> Check the box for **Enable Forwarding Mode**
3. Successful Pings:
<img width="1708" height="1277" alt="image" src="https://github.com/user-attachments/assets/61f4d8dd-7b46-47ea-8bc2-217872b395bf" />

### Joing wks02 to the domain
1. Open Windows powershell as an Admin via groupB-loc account
2. Do the following commands:
* Set-DnsClientServerAddress -InterfaceAlias "Ethernet" -ServerAddresses "172.16.1.12"
* Add-Computer -DomainName "groupb.local" -Credential (Get-Credential) -Restart
3. When prompted for credentials:
* Username: groupb\Administrator
* Password: groupBsec265
4. ipconfig /all:
<img width="884" height="572" alt="image" src="https://github.com/user-attachments/assets/288314a1-0e52-4f15-964b-b031fff2db97" />



