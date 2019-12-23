# Ansible

## Overview

Ansible is an open-source software provisioning, configuration management, and application-deployment tool. It runs on many Unix-like systems, and can configure both Unix-like systems as well as Microsoft Windows. It includes its own declarative language to describe system configuration. [Wikipedia](https://en.wikipedia.org/wiki/Ansible_(software))

## References

Website: <https://www.ansible.com/>(https://git-scm.com/)

## Linux

### Installation

#### Amazon Machine Linux

    # enable amazon epel repository by setting enabled=1 in the epel.repo file.
    vim /etc/yum.repos.d/epel.repo
    
    [epel]
    ...
    enabled=1
    


    # enable fedora project epel repository
    wget http://dl.fedoraproject.org/pub/epel/epel-release-latest-7.noarch.rpm
    rpm -ivh epel-release-latest-7.noarch.rpm




####
yum install ansible -y

#### Setup Global Configuration Properties

The User Name and Email Address values are attached to commits and are required by Git. They do not have to match anything in the remote git repository.

    git config --global user.name "<firstname> <lastname>"
    git config --global user.email "<email_address>"
    git config --global push.default matching
    git config --global --list
    
#### Configure git To Trust Self Signed Certificates issued by Custom CAs

As root, place file containing all custom CAs in the /etc/pki/tls/certs directory. 

As root, Ensure all certificates in /etc/pki/tls/certs have read access.

    chmod 644 /etc/pki/tls/certs/*


As root, Configure git to use CA's listed in the /etc/pki/tls/certs/ directory for certificate validation.

    git config --system http.sslCAPath /etc/pki/tls/certs/ 
    git config --system --list

As root, Ensure system wide git configuration file has read access.

    chmod 644 /etc/gitconfig

## Windows

### Installation

Download and Install the latest Git Client: https://git-scm.com/download/win. The installation directory will be referred to as the $GIT_INSTALL_DIR.

#### Git Bash Shell

**Git Bash** is a command shell interface for interacting with Git. To access the shell, find Git Bash from the start menu or right mouse click any directory and select Git Bash. From here on, this will be referred to as the Git Bash Shell and it is assumed that all commands will be executed from within the Git Bash Shell.

#### Set Global Configuration Properties

    git config --global user.name "<firstname> <lastname>"
    git config --global user.email "<email_address>"
    git config --global push.default matching
    git config --global --list

#### Configure git To Trust Self Signed Certificates issued by Custom CAs

Place Custom CA Bundle file in the $GIT_INSTALL_DIR/usr/ssl/certs directory. Append the contents of Custom CA Bundle.crt to the $GIT_INSTALL_DIR/usr/ssl/certs/ca-bundle.crt file. NOTE: This file gets updated when you update your Git client and this step will have to be redone. This is due to a bug in the Windows Git client where http.sslCAPath <dir>, which would normally read all CA's in a directory, does not work. Optionally, place the cert file in a directory outside the install dir and reference it.

    git config --global http.sslCAInfo $GIT_INSTALL_DIR/usr/ssl/certs/ca-bundle.crt
    git config --global --list

#### TortoiseGit ####

After installing and configuring the GUI client, install TortoiseGit which integrates with Windows Explorer. The right click menu options allow for quick and easy interaction with Git. See https://github.com/TortoiseGit/TortoiseGit for more information

## Basic Commands

### Create New Project

    mkdir <project>
    cd <project>
    git init
    git remote add origin https://<username|PAT>@<fqdn>/<project>.git
    git commit -m '<comment>' .
    git push

### Clone Existing Project

Perform a clone to retrieve a local copy of the project for modifications.

    git clone https://<username|PAT>@<fqdn>/<project>.git
    
### Update

    git pull

### Add/Edit

    # file
    git add <files|*>
    git commit -m '<comment>'
    git push
    
    # directory
    git add -r <dir|*>
    git commit -m '<comment>'
    git push
    
### Remove

    # file
    git rm <file>
    git commit -m '<comment>'
    git push
    
    # directory
    git rm -r <dir>
    git commit -m '<comment>'
    git push
    
### Add .gitkeep to add dirs to ensure empty dirs show up correctly in github

    find . -type d -empty -not -path "./.git/*" -exec touch <>/.gitkeep \;