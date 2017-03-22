# The Ubuntu Server VM

- Download [virtualbox](https://www.virtualbox.org/wiki/Downloads)

- Download the [Ubuntu 16.04 iso](http://mirrors.lug.mtu.edu/ubuntu-releases/16.04.2/ubuntu-16.04.2-server-amd64.iso)

- In settings for new butterfly vm
    - load "Virtual Optical Disk file" for Ubuntu iso
 
- Turn on the new vm and follow Ubuntu installation instructions

# Set up ssh
- When the butterfly vm is powered off
    - Add a second "Host-only adapter" for ssh

- Add a few lines to `/etc/network/interface`
```
# The host-only network interface
auto enp0s8
iface enp0s8 inet dhcp
```