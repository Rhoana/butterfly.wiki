# The Ubuntu Server VM

- Download [virtualbox](https://www.virtualbox.org/wiki/Downloads)

- Download the [Ubuntu 16.04 iso](http://mirrors.lug.mtu.edu/ubuntu-releases/16.04.2/ubuntu-16.04.2-server-amd64.iso)

- In settings for new butterfly vm
    - load "Virtual Optical Disk file" for Ubuntu iso
 
- Turn on the new vm and follow Ubuntu installation instructions

# Set up ssh

- VirtualBox/Preferences/Host-only Networks
    - Adapter
        - Ipv4 address `192.168.59.3`
        - Ipv4 network mask `255.255.255.0`
    - DHCP Server
        - server address `192.168.59.99`
        - server mask `255.255.255.0`
        - lower address bound `192.168.59.103`
        - upper address bound `192.168.59.254`

- When the butterfly vm is powered off
    - Add a second "Host-only adapter" for ssh

- When the butterfly vm is powered on
    - Add and start the second network interface
    ```
    sudo printf '\n\n%s\n%s' 'auto enp0s8' 'iface enp0s8 inet dhcp' >> /etc/network/interface
    sudo ifup enp0s8
    ```

- `ssh butterfly@192.168.59.103`



# guest additions

download .iso + mount on host as cd

$ sudo apt-get install -y dkms build-essential linux-headers-generic linux-headers-$(uname -r)
$ mount /dev/cdrom /media/cdrom
$ sudo sh ./VBoxLinuxAdditions.run
$ # verify installation
$ lsmod | grep vboxguest

# mount shared folder

$ cd
$ mkdir bfly_data
$ sudo mount -t vboxsf bfly_data /home/butterfly/bfly_data


# setup butterfly

$ sudo apt-get install virtualenv
$ sudo apt-get install python-pip

$ cd
$ mkdir repo
$ cd repo
$ git clone https://github.com/Rhoana/butterfly.git

$ cd
$ mkdir env
$ cd env
$ virtualenv butterfly
$ source ~/env/butterfly/bin/activate

$ cd
$ cd repo/butterfly
$ git checkout update_v2
$ pip install -U pip
$ pip install -r requirements.txt
$ pip install -e .






# Make the VM from the command line

- Install a packaged [virtualbox](https://www.virtualbox.org/wiki/Downloads) on your Linux, MacOS, or Windows server.
- This will give you the VBoxManage command, which you will use to set up the bfly VM.

## Make the virtual machine

```
vdifile=./bfly/bfly.vdi
isofile=./ubuntu-16.04.2-server-amd64.iso
VBoxManage createvm --name 'bfly' --register
VBoxManage modifyvm 'bfly' --ostype Ubuntu_64
VBoxManage modifyvm 'bfly' --memory 1024 --acpi on --boot1 dvd
```

## With SSH: you need a host-only network
Without ssh, continue to [set up the virtual machine](#set-up-the-virtual-machine).
```
vboxnet=$(VBoxManage hostonlyif create | egrep -o 'vboxnet.')
vboxip=$(VBoxManage list hostonlyifs | egrep -o '192\.168\.[^.]*' | tail -1)
```

Continue by enabling DHCP for your host-only network:
```
VBoxManage dhcpserver add --enable --ifname $vboxnet --ip $vboxip.99 --netmask 255.255.255.0 --lowerip $vboxip.101 --upperip $vboxip.254
```

- Set up host-only adapter
```
VBoxManage modifyvm 'bfly' --nic1 hostonly --nic2 nat
VBoxManage modifyvm 'bfly' --hostonlyadapter1 $vboxnet
```

## Set up the virtual machine

- Set up the hard drive and disk drive
```
VBoxManage createhd --filename $vdifile --size 10000
VBoxManage storagectl 'bfly' --name "IDE Controller" --add ide
VBoxManage storageattach 'bfly' --storagectl "IDE Controller" --port 0 --device 0 --type hdd --medium $vdifile
VBoxManage storageattach 'bfly' --storagectl "IDE Controller" --port 1 --device 0 --type dvddrive --medium $isofile
```

## Run the installation on a remote desktop server
Without a remote server, instead [run the installation locally](#run-the-installation-locally)

Install the RDP extension pack:
```
extpack=Oracle_VM_VirtualBox_Extension_Pack-5.1.18-114002.vbox-extpack
wget http://download.virtualbox.org/virtualbox/5.1.18/$extpack
VBoxManage extpack install $extpack
```

Start the Remote Desktop Protocol Server
```
VBoxHeadless --startvm 'bfly' --vrde on
```
You must see `VRDE server is listening on port 3389`  
After you see the above on the server, switch to a client with a Graphical User Interface.  
Download and install a [packaged xfreerdp](https://github.com/FreeRDP/FreeRDP/wiki/PreBuilds#linux) on your Linux, MacOS, or Windows Client. This will give you the `xfreerdp` command.
```
xfreerdp /v:127.0.0.1:3389 /u:John
```

## Run the installation locally

```
VBoxManage startvm 'bfly'
```

## Install the Ubuntu 16.04 iso

## Final installation steps

- Eject the iso disk image
```
VBoxManage modifyvm 'bfly' --dvd none
```
- Shutdown the bfly VM
```
VBoxManage controlvm 'bfly' poweroff
```