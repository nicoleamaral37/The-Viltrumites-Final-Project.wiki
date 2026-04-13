### Sign in as champuser
1. <img width="2880" height="1626" alt="image" src="https://github.com/user-attachments/assets/c96248d4-b530-4d2f-a5f3-df6f42f34a45" />

### We're on Debian service- Ubuntu
1. Do these commands:
* sudo useradd -m groupb && sudo passwd groupb
* sudo usermod -aG sudo groupb
* sudo passwd root
* sudo hostname set-hostname util (not necessary, but just for visuals)
### Configuring Network Info
1. Check ens
* ls /sys/class/net
2. Configure IP address via netplan
* sudo nano /etc/netplan/00-installer-config.yaml
* Looks like: <img width="1692" height="560" alt="image" src="https://github.com/user-attachments/assets/a6a7bb9f-7638-4505-8ef3-07b05de1c60b" />

3. Clean **netplan apply**
* Looks like:
<img width="1144" height="111" alt="image" src="https://github.com/user-attachments/assets/915e5d35-6e6b-466c-b9d2-9df523de3752" />
4. Add IP address to DNS Server / Create DNS records for util-groupb
* Looks like: <img width="813" height="922" alt="image" src="https://github.com/user-attachments/assets/bf5003d7-c420-435f-9ce1-68dd91e195bd" />

5. Successful Network connection via Champlain.edu ping
* Looks like: 
<img width="1115" height="492" alt="image" src="https://github.com/user-attachments/assets/920507e8-8761-4c7c-b3fe-f75f0eca3864" />

### Updates/Installs
1. sudo apt-get update
2. sudo apt install realmd

### Check if it's Domain Joined
1. Check if it's pointing to 172.16.1.12 or .13 for DNS
* **cat /etc/resolv.conf**
* Displayed the nameserver as 127.0.0.53
2. **resolvectl status**
* Displays:
<img width="758" height="183" alt="image" src="https://github.com/user-attachments/assets/9ea57ed7-c1b0-40e5-a782-551041ddb916" />

3. **realm list**
* If nothing shows up then let's work on getting groupb.local to display
* **sudo apt install realmd sssd sssd-tools adcli samba-common-bin -y**
* **realm discover groupb.local**
* **sudo realm join groupb.local -U Administrator**
4. Verify Domain Join:
* **realm list**
* Displays: 
<img width="583" height="334" alt="image" src="https://github.com/user-attachments/assets/ae3670ed-74dc-4e73-b255-16d9c6f10dfa" />

## Util is successfully domain joined!

### We noticed there were 2 IP Addresses
1. This is how we fixed that:
* Displays:
<img width="1652" height="1046" alt="image" src="https://github.com/user-attachments/assets/5b65dd07-6037-4f1e-a812-7151012fd97f" />

