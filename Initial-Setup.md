
### Firewall Initial Setup:
1. WAN -> vtnet0 -> default gateway 10.0.17.2
2. LAN -> ntnet1

3. We're able to ping champlain and google via the shell:<img width="2880" height="1626" alt="image" src="https://github.com/user-attachments/assets/f4024dfb-34be-4254-bae7-4736353f99dc" />

wk01 pass groupBsec265

Setup networking for wks01

<img width="378" height="476" alt="{D3701EA3-6066-403F-9FD0-49134962F0A0}" src="https://github.com/user-attachments/assets/7e874386-5dc5-4444-a4d3-48235941c1b0" />

Pfsense Setup:

<img width="1005" height="632" alt="{29048404-7DCE-4862-B719-6DDD964081FD}" src="https://github.com/user-attachments/assets/a6b77aac-3b38-461a-b614-f23999ccf0eb" />

hostname:fw01-GroupB
Domain: GroupB.local
Primary DNS Server 8.8.8.8

-> step 4

Gateway: 10.0.17.2

Set admin pass.

<img width="979" height="423" alt="{674F3BD8-CF09-4FB1-9B21-73591FF38F0F}" src="https://github.com/user-attachments/assets/5668240b-2719-4433-a743-e010d5f29e8b" />

<img width="648" height="208" alt="{4ACE100C-98FD-4ECC-95AA-201729D544A9}" src="https://github.com/user-attachments/assets/9eaf3bca-ef40-4364-8b29-6a929adb38d1" />

Can ping from wsk01 now.

Setup mgmt01

<img width="322" height="217" alt="{1394330C-5695-421E-9D91-07E7D8E97178}" src="https://github.com/user-attachments/assets/2ca34273-1757-45e5-81a7-366d6f36b626" />

Domain Join mgmt01 to groupb.local:
<img width="338" height="178" alt="image" src="https://github.com/user-attachments/assets/38c590e0-ebed-4340-894d-fead654af64a" />

Had to set forwarders manually on dc01:

<img width="552" height="454" alt="image" src="https://github.com/user-attachments/assets/fcdb2fd9-a69e-49ae-b95f-2162d5ea3756" />

Domain joined wsk01:

<img width="308" height="135" alt="image" src="https://github.com/user-attachments/assets/cb0cacf9-0566-484d-8ec3-f7c03fef00e6" />

Domain joined DC02:

<img width="741" height="267" alt="image" src="https://github.com/user-attachments/assets/e314fe1e-d404-4f0e-9d5e-569cca08d7c9" />

Adding DC02 as domain controller:

<img width="753" height="578" alt="image" src="https://github.com/user-attachments/assets/c49f4dee-4fdc-40c5-aab9-611f302b090c" />

Set DNS for DC01 and DC02 to point to themselves and eachother:

<img width="542" height="280" alt="image" src="https://github.com/user-attachments/assets/37bf6f14-7e3c-49e1-b0dd-fb2b06ff49f1" />

<img width="386" height="161" alt="image" src="https://github.com/user-attachments/assets/0e4bd34d-cf09-4298-af57-821632be545d" />


