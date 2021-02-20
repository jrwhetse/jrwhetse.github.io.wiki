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
    sudo yum install -y http://dl.fedoraproject.org/pub/epel/epel-release-latest-7.noarch.rpm

    # install ansible
    sudo yum install -y ansible

    # install python modules to interact with aws api
    sudo yum install -y python2-pip
    sudo yum install -y python2-botocore
    sudo yum install -y python-boto3
    sudo yum install -y python3-pip

    # add trusted python repositories
    sudo bash -c 'cat << EOF > /etc/pip.conf
    [install]
    trusted-host =
        pypi.python.org pypi.org
        files.pythonhosted.org
    EOF'

    # for the specified user, upgrade the pip installation to 20.3.4 (the last pip version that supports python 2)
    sudo /usr/bin/python -m pip install --upgrade pip==20.3.4

    # set versions of ansible and python modules that are known to work together
    su - <user> -c "/usr/bin/python -m pip install --user --upgrade cryptography==2.4.2"
    su - <user> -c "/usr/bin/python -m pip install --user --upgrade ansible==2.9.16"
    su - <user> -c "/usr/bin/python -m pip install --user --upgrade botocore==1.15.45"
    su - <user> -c "/usr/bin/python -m pip install --user --upgrade boto==2.49.0"
    su - <user> -c "/usr/bin/python -m pip install --user --upgrade boto3==1.12.25"


### Upgrades

    # run the following to upgrade ansible to a newer version that what is supported by the OS
    sudo pip install --upgrade ansible==<version>

    # example
    sudo pip install --upgrade ansible==2.9.16

    # to install for a specific user only use the --user flag
    sudo pip install --upgrade --user ansible==2.9.16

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
     ansible 2.9.16
      config file = /etc/ansible/ansible.cfg
      configured module search path = [u'/root/.ansible/plugins/modules', u'/usr/share/ansible/plugins/modules']
      ansible python module location = /usr/lib/python2.6/site-packages/ansible
      executable location = /usr/bin/ansible
      python version = 2.9.16 (unknown, Nov  2 2017, 19:21:21) [GCC 4.8.5 20150623 (Red Hat 4.8.5-11)]

    ansible localhost -m ping

    localhost | SUCCESS => {
        "changed": false,
        "ping": "pong"
    }

