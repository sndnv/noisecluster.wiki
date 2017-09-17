## Prerequisites
- Internet connection is available (temporarily, for installing required packages)
- SD card with [Raspbian](https://www.raspberrypi.org/downloads/raspbian/)
- Network is configured (DHCP assigns addresses, static addresses have been set, etc)

> **Note:** All commands need to be run as root / via ``sudo``

## Setup
0. Enable ssh (optional)
   > Update ``/etc/ssh/sshd_config``
   >
   > ``systemctl enable ssh``
   >
   > ``service ssh restart``

1. Install updates (optional)
    > ``apt update``
    >
    > ``apt upgrade``
    >
    > ``apt dist-upgrade``

2. Add own user (optional)
    > ``useradd -m -s /bin/bash -d /home/<user> <user>``
    >
    > ``visudo`` #add desired permissions
    >
    > ``passwd`` <user>

3. Add service user
    > ``useradd -m -s /bin/bash -d /home/ve ve``
    >
    > ``adduser ve audio``

4. Remove ``pi`` user
    > ``userdel pi``
    > 
    > ``rm /etc/sudoers.d/010_pi-nopasswd``
    >
    > ``rm -R /home/pi``

5. Install required packages
    > ``apt install oracle-java8-jdk pulseaudio``

6. Service setup
    > ``mkdir -p /opt/ve/conf``
    >
    > ``mkdir -p /opt/ve/logs``
    >
    > Upload jar and move to ``/opt/ve/ve.jar``
    >
    > Add start script as ``/opt/ve/ve_start.sh``
    >
    > Add stop script as ``/opt/ve/ve_stop.sh``
    >
    > Add config file ``/opt/ve/conf/application.conf``
    >
    > Add config file ``/opt/ve/conf/logback.xml``
    >
    > ``touch /opt/ve/logs/ve.log``
    >
    > ``chown -R ve:ve /opt/ve``
    >
    > ``chmod 750 /opt/ve/*.sh``
    >
    > ``chmod 640 /opt/ve/conf/*``
    >
    > ``chmod 640 /opt/ve/logs/*``
    >
    > ``chmod 640 /opt/ve/*.jar``
    >
    > ``mkdir -p /usr/lib/systemd/system``
    >
    > Add service ``/usr/lib/systemd/system/ve.service`` # see service [wiki](https://github.com/sndnv/noisecluster/wiki/Application-Service---ve)
    >
    > ``systemctl enable ve``

## Troubleshooting
- **``ve`` is running without errors but no audio is heard**
  > ``raspi-config`` => ``Advanced Options`` => ``Audio`` => ``Force 3.5mm`` (or desired device) => ``Finish``

- **TODO**
  > TODO