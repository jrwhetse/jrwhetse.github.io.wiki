# Git

## Overview

**Git** is a free and open source distributed version control system designed to handle everything from small to very large projects with speed and efficiency

## References

Website: [https://git-scm.com/](https://git-scm.com/)

About: [https://git-scm.com/about](https://git-scm.com/about)

Documentation: [https://git-scm.com/doc](https://git-scm.com/doc)

Downloads: [https://git-scm.com/downloads](https://git-scm.com/downloads)

## Linux

### Installation

    yum install git -y

#### Setup Global Configuration Properties

As user running git, set User Name, Email Address and push.default method using the following commands.

    git config --global user.name "<firstname> <lastname>"
    git config --global user.email "<email_address>"
    git config --global push.default matching
    git config --global --list
    
#### Optional: Configure git To Trust Self Signed Certificates issued by Custom CAs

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

#### Optional: Configure git To Trust Self Signed Certificates issued by Custom CAs

Place Custom CA Bundle file in the $GIT_INSTALL_DIR/usr/ssl/certs directory. Append the contents of Custom CA Bundle.crt to the $GIT_INSTALL_DIR/usr/ssl/certs/ca-bundle.crt file. NOTE: This file gets updated when you update your Git client and this step will have to be redone. This is due to a bug in the Windows Git client where http.sslCAPath {dir}, which would normally read all CA's in a directory, does not work. Optionally, place the cert file in a directory outside the install dir and reference it.

    git config --global http.sslCAInfo $GIT_INSTALL_DIR/usr/ssl/certs/ca-bundle.crt
    git config --global --list

#### TortoiseGit ####

After installing and configuring the GUI client, install TortoiseGit which integrates with Windows Explorer. The right click menu options allow for quick and easy interaction with Git. See https://github.com/TortoiseGit/TortoiseGit for more information

## Personal Access Token

### Git Repository Access

Traditionally, interacting with a GitHub repository can be done over SSH, HTTPS, or using a Personal Access Token (PAT). The recommended approach is to use PAT and provides a unified way of access repositories regardless of where access originates. Below are instructions for creating a PAT.

### Person Access Token

Create a Personal Access Token (PAT)

1. Log in to GitHub: <https://github.com/>
2. Top-right, under your user icon, choose Settings

    ![image](https://github.com/jrwhetse/bl-devops-ansible/blob/master/images/gitwiki1.png)

4. On the left frame choose, Developer Settings
5. On the new left frame choose,  Personal access tokens
6. Click the button, Generate new token
7. Give a meaningful name to your token
8. Select the permissions you want to grant the token
9. Most likely you will want all the “repo” permissions

    ![image](https://github.com/jrwhetse/bl-devops-ansible/blob/master/images/gitwiki2.png)

10. Scroll down and click, Generate token
11. !!! Very important!!!
Make sure to copy your new personal access token now. You won’t be able to see it again!
This is the only chance you can use to save/copy this token
12. Email or save the token to a file you can get to later (just you, keep it secure)
13. Done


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