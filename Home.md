# **Welcome to the RPI3 7" TouchScreen HassIO wiki!**

I have an RPI official 7" touch screen laying around with an RPI3 B+ installed in the back.
I decided to make a touch screen based Home Assistant Supervised (dockers based) server with this hardware.
It will allow me to centralize control of all the IKEA Trådfri devices, Volumio, WebOS-TV, etc. I have installed in my home.
There are basically 2 approaches to doing this:
* Install Raspbian Lite + Pixle (RPD)
  * Set up Chromium Kiosk mode (Systemd based)
* Install Raspbian Lite + X11 + Chromium
  * Set up Chromium Kiosk mode (xinit based)

## Install Raspbian Buster Lite (2020-12-02-raspios-buster-armhf-lite)
  * Rotate the screen (7" touch screen case requirement):
  * Configure SSH, keyboard layout, etc:
  * Configure networking (wired/wireless):
  * Update & Upgrade the OS:
> sudo apt update && sudo apt -y upgrade<br>
## Install PIXEL:
> sudo apt install -y raspberrypi-ui-mods<br>
## Enable Desktop Autologin:
> sudo raspi-config

Select: 1->S5->B4

![raspi-config_1 0](https://user-images.githubusercontent.com/30745827/103305261-f118e100-4a0a-11eb-960b-f600d068fa02.png))
![raspi-config_1 1](https://user-images.githubusercontent.com/30745827/103305264-f413d180-4a0a-11eb-8df9-7c4e25059226.png)
![raspi-config_1 2](https://user-images.githubusercontent.com/30745827/103305269-f7a75880-4a0a-11eb-8f98-198de9f6090f.png)

## Install the minimal X11 required packages:
> apt install -y --no-install-recommends xserver-xorg-video-all \
> xserver-xorg-input-all xserver-xorg-core xinit x11-xserver-utils \
> chromium-browser unclutter<br>
## Enable CLI Autologin:
> sudo raspi-config

Select: 1->S5->B2

![raspi-config_1 0](https://user-images.githubusercontent.com/30745827/103305261-f118e100-4a0a-11eb-960b-f600d068fa02.png)
![raspi-config_1 1](https://user-images.githubusercontent.com/30745827/103305264-f413d180-4a0a-11eb-8df9-7c4e25059226.png)
![raspi-config_1 3](https://user-images.githubusercontent.com/30745827/103305867-89639580-4a0c-11eb-9447-7a7dea28af85.png)

  * Install required Packages:
> apt install -y software-properties-common apparmor-utils apt-transport-https ca-certificates curl dbus jq network-manager chromium-browser<br>
  * Disable ModemManager
> sudo systemctl stop ModemManager && systemctl disable ModemManager<br>
  * Install Docker
> sudo curl -fsSL get.docker.com | sh<br>
  * Install Homeassistant
> sudo curl -sL "https://raw.githubusercontent.com/Kanga-Who/home-assistant/master/supervised-installer.sh" | bash -s -- -m raspberrypi3<br>
  * Install Portainer: the easy way to manage Docker containers
> sudo docker run -d -p 9000:9000 --name=portainer --restart=always -v /var/run/docker.sock:/var/run/docker.sock -v portainer_data:/data portainer/portainer










  see: https://desertbot.io/blog/raspberry-pi-touchscreen-kiosk-setup



