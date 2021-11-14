# **Welcome to the RPI4 7" TouchScreen HassIO wiki!**

I have an RPI official 7" touch screen laying around with an RPI4 B (2G) installed in the back.
I decided to make a touch screen based Home Assistant Supervised (dockers based) server with this hardware.
It will allow me to centralize control of all the IKEA Trådfri devices, Volumio, WebOS-TV, etc. I have installed in my home.
There are basically 2 approaches to doing this:
1. Install Raspbian Lite + Pixle (RPD)
  * Set up Chromium Kiosk mode (Systemd based)
2. Install Raspbian Lite + X11 + Chromium
  * Set up Chromium Kiosk mode (xinit based)

I have decide to take the 2nd approach.
Make sure your RPI is connected to the Internet via eth0 and that this interface has a static IP-address.

## Installation process:
1. [Install Raspbian Buster Lite](https://github.com/seurat-atreides/rpi3-7-Touch-HassIO/wiki/Install-Raspbian-Buster-Lite)
2. [Install X11 and related SW packages](https://github.com/seurat-atreides/rpi3-7-Touch-HassIO/wiki/Install-X11)
3. Install Home Assistant supervised:
 * Login as user pi and switch to user root:<br>
`$ sudo -i`<br>
 * Install required SW packages:<br>
`# apt install -y software-properties-common apparmor-utils apt-transport-https ca-certificates curl dbus jq network-manager`<br>
 * Stop and disable ModemManager:<br>
`# systemctl stop ModemManager && systemctl disable ModemManager`<br>
 * Install Docker:<br>
`# curl -fsSL get.docker.com | sh`<br>
 * Install Portainer (the easy way to manage Docker containers):<br>
`# docker run -d -p 9000:9000 --name=portainer --restart=always -v /var/run/docker.sock:/var/run/docker.sock -v portainer_data:/data portainer/portainer`
 * Install Home Assistant Supervised:<br>
`# curl -sL "https://raw.githubusercontent.com/Kanga-Who/home-assistant/master/supervised-installer.sh" | bash -s -- -m raspberrypi3`<br>

 * Set up Chromium kiosk mode:<br>
[Minimal RPI Kiosk](https://blog.r0b.io/post/minimal-rpi-kiosk/)


## References
1. [Documenting command-line syntax](https://developers.google.com/style/code-syntax)
2. [Installing Home Assistant Supervised on a Raspberry PI](https://community.home-assistant.io/t/installing-home-assistant-supervised-on-a-raspberry-pi-with-debian-10/247116)

