### **Welcome to the RPI3 7" TouchScreen HassIO wiki!**

I have an RPI official 7" touch screen laying around with an RPI3 B+ installed in the back.
I decided to make a touch screen based Home Assistant Supervised (dockers based) out of this hardware.
It will allow me to centralize control of all the IKEA Trådfri devices, Volumio, WebOS-TV, etc. I have installed in my home.

* Install Raspbian Buster Lite (2020-12-02-raspios-buster-armhf-lite)
  * Rotate the screen (7" touch screen case requirement)
  * Configure SSH, keyboard layout, etc
  * Configure networking (wired/wireless)
  * Update & Upgrade the OS
> sudo apt update && sudo apt -y upgrade<br>
  * Install the minimal X11 required packages:
> apt install -y --no-install-recommends xserver-xorg-video-all \
> xserver-xorg-input-all xserver-xorg-core xinit x11-xserver-utils \
> chromium-browser unclutter<br>
* Enable CLI Autologin:
> systemctl set-default multi-user.target \
> ln -fs /lib/systemd/system/getty@.service /etc/systemd/system/getty.target.wants/getty@tty1.service \
> cat > /etc/systemd/system/getty@tty1.service.d/autologin.conf << EOF \
> [Service] \
> ExecStart= \
> ExecStart=-/sbin/agetty --autologin $USER --noclear %I \$TERM \
> EOF<br>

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



