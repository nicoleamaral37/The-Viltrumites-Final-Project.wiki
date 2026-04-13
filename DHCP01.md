Basic setup steps, changed default password, added new admin user, configured netplan.

https://oneuptime.com/blog/post/2026-01-15-setup-dhcp-server-ubuntu/view 

<img width="776" height="318" alt="{DEC8A985-ED6D-481B-B876-F545DF06A6AA}" src="https://github.com/user-attachments/assets/b7e4a1c4-3ca8-4a3e-8528-6f480b4647f0" />

Installed dhcp

sudo apt install isc-dhcp-server

<img width="467" height="21" alt="{B43C48F0-AF53-498E-933F-110D820D1E06}" src="https://github.com/user-attachments/assets/5ac51b1e-41d9-43db-a32b-eb129c8da1f5" />

Go to DHCP configuration file

<img width="424" height="19" alt="{E471F682-6903-471C-8C37-6E78166BE4E3}" src="https://github.com/user-attachments/assets/5a745d83-c501-41b0-b727-46cdb1e31019" />

Modify conf file to setup DHCP

<img width="650" height="271" alt="{E0FD1EF5-6F3F-401D-A16E-77A1ADD12A7C}" src="https://github.com/user-attachments/assets/bb5dd04d-595c-4218-b182-60f68adc5c3f" />

Run to check if conf file is setup correctly

<img width="529" height="155" alt="{93C8BC5B-B0BB-48CA-B000-69324020267F}" src="https://github.com/user-attachments/assets/f2b84a51-e814-497a-a7f0-cfa616262c21" />

restart/apply dhcp

<img width="573" height="22" alt="{B0572B9D-178A-40C8-B15C-5EC9723FA768}" src="https://github.com/user-attachments/assets/574d168e-7df3-4d02-910b-1c7ffb06516e" />

Update dhcpd.conf to include failover:

<img width="790" height="521" alt="{FF13A394-9916-4930-A1B8-00A9143C9A73}" src="https://github.com/user-attachments/assets/52b7cd7e-6677-4159-a2b0-5b3ea78556e9" />

Made dhcp01 as primary.