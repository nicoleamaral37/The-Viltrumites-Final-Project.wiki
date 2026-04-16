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