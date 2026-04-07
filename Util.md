### Sign in as champuser
1. <img width="2880" height="1626" alt="image" src="https://github.com/user-attachments/assets/c96248d4-b530-4d2f-a5f3-df6f42f34a45" />

### We're on Debian service- Ubuntu
1. Do these commands:
* sudo useradd -m groupb && sudo passwd groupb
* sudo usermod -aG sudo groupb
* sudo passwd root
* sudo hostname set-hostname util (not necessary, but just for visuals)
### Adding Util to Domain
1. Check ens
* ls /sys/class/net
2. Configure IP address via netplan
* sudo nano /etc/netplan/00-installer-config.yaml
* Looks like: <img width="1680" height="621" alt="image" src="https://github.com/user-attachments/assets/b53f8c4e-16ca-45f0-9520-caf2cf8007cf" />
3. Clean **netplan apply**
* Looks like:
<img width="1144" height="111" alt="image" src="https://github.com/user-attachments/assets/915e5d35-6e6b-466c-b9d2-9df523de3752" />
4. Add IP address to DNS Server / Create DNS records for util-groupb
* Looks like: <img width="813" height="922" alt="image" src="https://github.com/user-attachments/assets/bf5003d7-c420-435f-9ce1-68dd91e195bd" />

5. Successful Network connection via Champlain.edu ping
* Looks like: 
<img width="1115" height="492" alt="image" src="https://github.com/user-attachments/assets/920507e8-8761-4c7c-b3fe-f75f0eca3864" />
