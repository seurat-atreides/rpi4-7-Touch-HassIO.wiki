# **Welcome to the RPI3 7" TouchScreen HassIO wiki!**

I have an RPI official 7" touch screen laying around with an RPI3 B+ installed in the back.
I decided to make a touch screen based Home Assistant Supervised (dockers based) server with this hardware.
It will allow me to centralize control of all the IKEA Trådfri devices, Volumio, WebOS-TV, etc. I have installed in my home.
There are basically 2 approaches to doing this:
* Install Raspbian Lite + Pixle (RPD)
  * Set up Chromium Kiosk mode (Systemd based)
* Install Raspbian Lite + X11 + Chromium
  * Set up Chromium Kiosk mode (xinit based)

## Installation process:
Here is the official installation guide: [Installing Home Assistant Supervised on a Raspberry PI](https://community.home-assistant.io/t/installing-home-assistant-supervised-on-a-raspberry-pi-with-debian-10/247116)

### Install required SW packages:
> sudo apt install -y software-properties-common apparmor-utils apt-transport-https ca-certificates curl dbus jq network-manager chromium-browser<br>
### Stop and disable ModemManager
> sudo systemctl stop ModemManager && systemctl disable ModemManager<br>
### Install Docker
> sudo curl -fsSL get.docker.com | sh<br>
### Install Home Assistant Supervised
> sudo curl -sL "https://raw.githubusercontent.com/Kanga-Who/home-assistant/master/supervised-installer.sh" | bash -s -- -m raspberrypi3<br>
### Install Portainer (the easy way to manage Docker containers):
> sudo docker run -d -p 9000:9000 --name=portainer --restart=always -v /var/run/docker.sock:/var/run/docker.sock -v portainer_data:/data portainer/portainer

## Setting up a minimal Chromium kiosk mode
[Minimal RPI Kiosk](https://blog.r0b.io/post/minimal-rpi-kiosk/)



