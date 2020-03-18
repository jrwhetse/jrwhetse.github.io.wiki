# Overview

Ansible is an open-source software provisioning, configuration management, and application-deployment tool. It runs on many Unix-like systems, and can configure both Unix-like systems as well as Microsoft Windows. It includes its own declarative language to describe system configuration. [Wikipedia](https://en.wikipedia.org/wiki/Ansible_(software))

# References

Website: <https://www.ansible.com/>

Docs: <https://docs.ansible.com/>

Best Practices: <https://docs.ansible.com/ansible/latest/user_guide/playbooks_best_practices.html>

# Linux

## Installation

### Amazon Machine Linux

    # enable amazon epel repository
    sudo yum-config-manager --enable epel
    sudo yum install -y ansible
    
    # boto related python modules are required for aws api interaction
    sudo yum list installed | grep boto
    sudo yum install -y python2-boto3
    sudo yum install -y python2-botocore

    # amazon linux is missing boto, install using pip
    sudo yum install -y python-pip
    sudo pip install boto

### Redhat

    # enable rhel epel repository
    sudo wget http://dl.fedoraproject.org/pub/epel/epel-release-latest-7.noarch.rpm
    sudo rpm -ivh epel-release-latest-7.noarch.rpm
    sudo rm epel-release-latest-7.noarch.rpm
    sudo yum install -y ansible
    sudo yum install -y python2-boto3
    sudo yum install -y python2-botocore

    # install boto
    sudo yum install -y python-pip
    sudo pip install boto


### Upgrades

    # run the following to upgrade ansible to a newer version that what is supported by the OS
    sudo pip install --upgrade ansible==<version>

    # example
    sudo pip install --upgrade ansible==2.9

## Configuration

Setup SSH and turn off Strict Host Key Checking

    mkdir ~/.ssh
    vim ~/.ssh/config

    Host *
         StrictHostKeyChecking no
    
## Validate

Run a simple ping test against localhost

    # check version
    ansible --version
     ansible 2.6.20
      config file = /etc/ansible/ansible.cfg
      configured module search path = [u'/root/.ansible/plugins/modules', u'/usr/share/ansible/plugins/modules']
      ansible python module location = /usr/lib/python2.6/site-packages/ansible
      executable location = /usr/bin/ansible
      python version = 2.6.9 (unknown, Nov  2 2017, 19:21:21) [GCC 4.8.5 20150623 (Red Hat 4.8.5-11)]

    ansible localhost -m ping

    localhost | SUCCESS => {
        "changed": false,
        "ping": "pong"
    }

