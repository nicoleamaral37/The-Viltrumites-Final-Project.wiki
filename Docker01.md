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
