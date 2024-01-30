# Virtual Machine - CentOS 8 Stream

## Setup

* Install VirtualBox - https://github.com/jrwhetse/jrwhetse.github.io/wiki/VirtualBox

* Download ISO - https://www.centos.org/download/

## Notes

Click Right+CTRL will take away focus from your VM. This will need to be used often during installation, but once guest additions is installed, you should be able to seamlessly move between the VM and Host OS.

## Create New Virtual Machine

Open VirtualBox
![image](https://raw.githubusercontent.com/jrwhetse/jrwhetse.github.io/master/images/vm/centos8-stream/vb-main.png)

Create New Virtual Machine
![image](https://raw.githubusercontent.com/jrwhetse/jrwhetse.github.io/master/images/vm/centos8-stream/vb-create.png)

Create New Hardware Profile
![image](https://raw.githubusercontent.com/jrwhetse/jrwhetse.github.io/master/images/vm/centos8-stream/vb-create-hardware.png)

Create New Virtual Disk
![image](https://raw.githubusercontent.com/jrwhetse/jrwhetse.github.io/master/images/vm/centos8-stream/vb-create-disk.png)

View Create Summary
![image](https://raw.githubusercontent.com/jrwhetse/jrwhetse.github.io/master/images/vm/centos8-stream/vb-create-summary.png)

Setup Virtual Machine Clipboard / Drag and Drop - Bidirectional
![image](https://raw.githubusercontent.com/jrwhetse/jrwhetse.github.io/master/images/vm/centos8-stream/vb-settings-clipboard.png)

Setup Virtual Machine Video
![image](https://raw.githubusercontent.com/jrwhetse/jrwhetse.github.io/master/images/vm/centos8-stream/vb-settings-video.png)

Start Virtual Machine
![image](https://raw.githubusercontent.com/jrwhetse/jrwhetse.github.io/master/images/vm/centos8-stream/vb-start.png)

CentOS 8 Language
![image](https://raw.githubusercontent.com/jrwhetse/jrwhetse.github.io/master/images/vm/centos8-stream/centos8-stream-install-language.png)

CentOS 8 Summary
![image](https://raw.githubusercontent.com/jrwhetse/jrwhetse.github.io/master/images/vm/centos8-stream/centos8-stream-install-summary.png)

CentOS 8 Root User Setup
![image](https://raw.githubusercontent.com/jrwhetse/jrwhetse.github.io/master/images/vm/centos8-stream/centos8-stream-install-root.png)

CentOS 8 Create User 
![image](https://raw.githubusercontent.com/jrwhetse/jrwhetse.github.io/master/images/vm/centos8-stream/centos8-stream-install-create-user.png)

CentOS 8 Installation Drive
![image](https://raw.githubusercontent.com/jrwhetse/jrwhetse.github.io/master/images/vm/centos8-stream/centos8-stream-install-drive.png)

CentOS 8 Network
![image](https://raw.githubusercontent.com/jrwhetse/jrwhetse.github.io/master/images/vm/centos8-stream/centos8-stream-install-network.png)

CentOS 8 Summary Complete
![image](https://raw.githubusercontent.com/jrwhetse/jrwhetse.github.io/master/images/vm/centos8-stream/centos8-stream-install-summary-complete.png)

CentOS 8 Install Complete
![image](https://raw.githubusercontent.com/jrwhetse/jrwhetse.github.io/master/images/vm/centos8-stream/centos8-stream-install-complete.png)

CentOS 8 Setup
![image](https://raw.githubusercontent.com/jrwhetse/jrwhetse.github.io/master/images/vm/centos8-stream/centos8-stream-setup.png)

CentOS 8 Setup License
![image](https://raw.githubusercontent.com/jrwhetse/jrwhetse.github.io/master/images/vm/centos8-stream/centos8-stream-setup-license.png)

CentOS 8 Setup License Accepted
![image](https://raw.githubusercontent.com/jrwhetse/jrwhetse.github.io/master/images/vm/centos8-stream/centos8-stream-setup-accepted.png)

Gnome Login
![image](https://raw.githubusercontent.com/jrwhetse/jrwhetse.github.io/master/images/vm/centos8-stream/gnome-login.png)

Gnome Initial Setup
![image](https://raw.githubusercontent.com/jrwhetse/jrwhetse.github.io/master/images/vm/centos8-stream/gnome-initial-setup.png)

Gnome Terminal
![image](https://raw.githubusercontent.com/jrwhetse/jrwhetse.github.io/master/images/vm/centos8-stream/gnome-terminal.png)

Login as Root and Update Packages
```
sudo yum install -y 
```

Install Kernel Headers and Development Packages (Required by Guest Additions)
```
sudo yum install kernel-devel* kernel-headers*
```

Reboot Operating System
```
sudo systemctl reboot
```

Insert Guest Additions CD
![image](https://raw.githubusercontent.com/jrwhetse/jrwhetse.github.io/master/images/vm/centos8-stream/gnome-guest-additions-cd.png)

Install Guest Additions
![image](https://raw.githubusercontent.com/jrwhetse/jrwhetse.github.io/master/images/vm/centos8-stream/gnome-guest-additions-confirm.png)

Give Local User Root Privileges without Password
```
sudo vim /etc/sudoers.d/jwhetsell > /dev/null <<EOF
jwhetsell        ALL=(ALL)        NOPASSWD: ALL
EOF
```

```
# GUI
In VirtualBox, select Devices/Install Guest Additions CD Image
Double click the VBOXADDITIONS_<version> icon on the VM desktop
Select Open Autorun Prompt. 
Terminal will open and show installation progress
When done, reboot and you can now view full screen

# Command Line 
mkdir /media/cdrom
mount /dev/sr0 /media/cdrom
cd /media/cdrom
./VBoxLinuxAdditions.run
shutdown -h now

```



## Download Operating System ISOs

CentOS 8 and 9 are can be found here: https://www.centos.org/download/

Alma Linux 8 and 9 can be found here: https://almalinux.org/

## CentOS 8 Stream

Open VirtualBox and select Add

## CentOS 9 Stream

## Alma Linux 8

## Alma Linux 9