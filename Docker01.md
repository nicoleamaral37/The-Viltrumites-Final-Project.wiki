## Set hostname
````
sudo hostname set-hostname docker01-groupb
````

## make sudo user and change passwd

````
sudo useradd -m groupb && sudo passwd groupb
sudo usermod -aG sudo groupb
````

## config network
<img width="514" height="267" alt="image" src="https://github.com/user-attachments/assets/fc7842cb-81f2-4199-9d67-0c8a73009d0c" />

````
sudo netplan apply
````

## Docker Install

````
sudo apt update && sudo apt upgrade -y
````
<img width="696" height="45" alt="image" src="https://github.com/user-attachments/assets/97f2362a-d960-4516-abec-d80dd1f66cf4" />

````
sudo apt install -y ca-certificates curl gnupg
````
<img width="833" height="226" alt="image" src="https://github.com/user-attachments/assets/5bed7a04-593e-45a6-8b90-98bc36127685" />

````
sudo install -m 0755 -d /etc/apt/keyrings
````
<img width="690" height="26" alt="image" src="https://github.com/user-attachments/assets/49e04a21-7728-4636-a7ce-ecd4144fd269" />

````
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
sudo chmod a+r /etc/apt/keyrings/docker.gpg
````
<img width="1275" height="62" alt="image" src="https://github.com/user-attachments/assets/74ed32b5-d054-41df-a0f9-1ddc2451cadc" />

<img width="1602" height="44" alt="image" src="https://github.com/user-attachments/assets/1a61b4b2-2395-4357-9d89-32db54cc9230" />

````
sudo apt update
````
<img width="873" height="244" alt="image" src="https://github.com/user-attachments/assets/1f940d48-ec5e-4dba-8c7d-95b7974d5fd4" />

````
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
sudo systemctl status docker
````
<img width="1277" height="479" alt="image" src="https://github.com/user-attachments/assets/a55fd443-bc9a-4ffe-ac89-3b1902bf8c9e" />

## Test Docker
````
sudo docker run hello-world
````
<img width="1115" height="581" alt="image" src="https://github.com/user-attachments/assets/135df17a-b199-48b9-b2e7-b028a7fdced3" />

## Install Wiki.js

````
mkdir ~/wikijs
cd ~/wikijs
nano docker-compose.yml
````
<img width="524" height="335" alt="image" src="https://github.com/user-attachments/assets/da1409b9-5016-4f47-a83c-1287820cc6b4" />

Check to make sure yml file is correct:

````
sudo docker compose config
````
<img width="1279" height="558" alt="image" src="https://github.com/user-attachments/assets/97e12ff3-3468-4da0-bd1b-e14e4b2599a6" />

Deploy docker compose:

````
sudo docker compose up -d
````
<img width="1279" height="145" alt="image" src="https://github.com/user-attachments/assets/9124c099-d58a-41f5-91a8-89d5fffbff99" />

## Wiki.js setup

<img width="773" height="766" alt="image" src="https://github.com/user-attachments/assets/eb386680-4ecd-4bf0-8c84-7f94dafe535a" />

Create home page

<img width="1266" height="685" alt="image" src="https://github.com/user-attachments/assets/ef4a0b29-5653-4caa-8a8f-74b019ec26a1" />

Home page:

<img width="1570" height="889" alt="image" src="https://github.com/user-attachments/assets/8db91394-6068-4efe-9394-b6412d575019" />
