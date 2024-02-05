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

## Configure New Virtual Machine

Setup Virtual Machine Clipboard / Drag and Drop - Bidirectional

![image](https://raw.githubusercontent.com/jrwhetse/jrwhetse.github.io/master/images/vm/centos8-stream/vb-settings-clipboard.png)

Setup Virtual Machine Video

![image](https://raw.githubusercontent.com/jrwhetse/jrwhetse.github.io/master/images/vm/centos8-stream/vb-settings-video.png)

Start Virtual Machine

![image](https://raw.githubusercontent.com/jrwhetse/jrwhetse.github.io/master/images/vm/centos8-stream/vb-start.png)

## Setup Operating System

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

## Configure Gnome

Gnome Login

![image](https://raw.githubusercontent.com/jrwhetse/jrwhetse.github.io/master/images/vm/centos8-stream/gnome-login.png)

Gnome Initial Setup

![image](https://raw.githubusercontent.com/jrwhetse/jrwhetse.github.io/master/images/vm/centos8-stream/gnome-intial-setup.png))

Gnome Terminal

![image](https://raw.githubusercontent.com/jrwhetse/jrwhetse.github.io/master/images/vm/centos8-stream/gnome-terminal.png)

## Additional Steps

Login as Root and Update Packages
```
sudo yum upgrade -y 
```

Install Kernel Headers and Development Packages (Required by Guest Additions)
```
sudo yum install kernel-devel* kernel-headers*
```

Reboot Operating System
```
sudo systemctl reboot
```

Insert Guest Additions ISO

![image](https://raw.githubusercontent.com/jrwhetse/jrwhetse.github.io/master/images/vm/centos8-stream/gnome-guest-additions-cd.png)

Install Guest Additions

![image](https://raw.githubusercontent.com/jrwhetse/jrwhetse.github.io/master/images/vm/centos8-stream/gnome-guest-additions-confirm.png)

If You do not see the prompt above after inserting the Guest Additions ISO, run the following to mount and execute Guest Additions Installation
```
sudo mkdir /media/cdrom
sudo mount /dev/sr0 /media/cdrom
sudo cd /media/cdrom
sudo ./VBoxLinuxAdditions.run
sudo systemctl reboot
```

Restart Operating System After Guest Additions Install
```
sudo systemctl reboot
```

Your Screen should now be resizable and copy/paste from VM and Host OS should work

Open Terminal and Give Local User Root Privileges without Password
```
sudo tee /etc/sudoers.d/jwhetsell > /dev/null <<EOF
jwhetsell        ALL=(ALL)        NOPASSWD: ALL
EOF
```

## Install Software

Install Git
```
sudo yum install git -y
```

Install VSCode
```
sudo rpm --import https://packages.microsoft.com/keys/microsoft.asc
sudo tee -a /etc/yum.repos.d/vscode.repo > /dev/null <<EOT
[code]
name=Visual Studio Code
baseurl=https://packages.microsoft.com/yumrepos/vscode
enabled=1
gpgcheck=1
gpgkey=https://packages.microsoft.com/keys/microsoft.asc
EOT
sudo yum install -y code
```

Checkout bl-devops-vm project which has software installation scripts

```
mkdir -p /home/jwhetsell/Projects
cd /home/jwhetsell/Projects/
git clone https://<PAT>@github.com/ByLightSDC/bl-devops-ansible.git
git clone https://<PAT>@github.com/ByLightSDC/bl-devops-terraform.git
git clone https://<PAT>@github.com/ByLightSDC/bl-devops-vm.git
```