# RHDS (Red Hat Directory Server)

## Overview

**Red Hat Directory Server** is a Lightweight Directory Access Protocol (LDAP)-based directory.

## Table of Contents
* [Installation] (#installation)
    * [Java] (#java)
    * [RHDS] (#rhds)
    * [XMing] (#xming)
* [Update Directory Manager Password] (#update-directory-manager-password)

## References

Website: [https://access.redhat.com/documentation/en/red-hat-directory-server/] (https://access.redhat.com/documentation/en/red-hat-directory-server/)

## Installation

### Java

    yum install java-<version>-openjdk

Set Java 1.6 as the default java installation using alternatives.

    alternatives --config java

    There are 2 programs which provide 'java'.

    Selection    Command
    -----------------------------------------------
    *+ 1           /usr/lib/jvm/jre-1.8.0-ibm.x86_64/bin/java
       2           /usr/lib/jvm/jre-1.6.0-openjdk.x86_64/bin/java

### RHDS

#### Download (if iso)

From machine in which RHDS will be installed, perform the following commands.
     
    wget [iso]
    mkdir /mnt/iso
    mount -t iso9660 -o loop ./DSRV-9.1-x86_64-DVD1.iso /mnt/iso

    or
    
    yum --nogpgcheck install redhat-ds
    
#### Installation

    cd /mnt/iso/Packages; yum install *;
    
    or 
    
    Yum --nogpgcheck install redhat-ds

#### Configuration

Run **setup-ds-admin.pl** to perform the initial configuration. This script executes dsktune which identifies possible problem areas. The dsktune command can be executed at anytime.  

In the example below, ldapadmin is a local application account.  It is not an OS account or an Active Directory account.  The password can be anything.  Directory Manager is a separate account. 

Example Output

    ==============================================================================
    This program will set up the 389 Directory and Administration Servers.

    It is recommended that you have "root" privilege to set up the software.
    Tips for using this program:
     - Press "Enter" to choose the default and go to the next screen
     - Type "Control-B" then "Enter" to go back to the previous screen
     - Type "Control-C" to cancel the setup program

    Would you like to continue with set up? [yes]:

    ==============================================================================
    Your system has been scanned for potential problems, missing patches,
    etc.  The following output is a report of the items found that need to
    be addressed before running this software in a production
    environment.

    389 Directory Server system tuning analysis version 23-FEBRUARY-2012.

    NOTICE : System is x86_64-unknown-linux2.6.32-431.23.3.el6.x86_64 (1 processor).

    NOTICE : The net.ipv4.tcp_keepalive_time is set to 7200000 milliseconds
    (120 minutes).  This may cause temporary server congestion from lost
    client connections.

    WARNING: There are only 1024 file descriptors (soft limit) available, which
    limit the number of simultaneous connections.

    WARNING  : The warning messages above should be reviewed before proceeding.

    Would you like to continue? [no]: yes

    ==============================================================================
    Choose a setup type:

      1. Express
          Allows you to quickly set up the servers using the most
          common options and pre-defined defaults. Useful for quick
          evaluation of the products.

      2. Typical
          Allows you to specify common defaults and options.

      3. Custom
          Allows you to specify more advanced options. This is
          recommended for experienced server administrators only.

    To accept the default shown in brackets, press the Enter key.

    Choose a setup type [2]:

    ==============================================================================
    Enter the fully qualified domain name of the computer
    on which you're setting up server software. Using the form
    <hostname>.<domainname>
    Example: eros.example.com.

    To accept the default shown in brackets, press the Enter key.

    Warning: This step may take a few minutes if your DNS servers
    can not be reached or if DNS is not configured correctly.  If
    you would rather not wait, hit Ctrl-C and run this program again
    with the following command line option to specify the hostname:

       General.FullMachineName=your.hostname.domain.name

    Computer name [fqdn]:

    ==============================================================================
    The servers must run as a specific user in a specific group.
    It is strongly recommended that this user should have no privileges
    on the computer (i.e. a non-root user).  The setup procedure
    will give this user/group some permissions in specific paths/files
    to perform server-specific operations.

    If you have not yet created a user and group for the servers,
    create this user and group using your native operating
    system utilities.

    System User [nobody]:
    System Group [nobody]:

    ==============================================================================
    Server information is stored in the configuration directory server.
    This information is used by the console and administration server to
    configure and manage your servers.  If you have already set up a
    configuration directory server, you should register any servers you
    set up or create with the configuration server.  To do so, the
    following information about the configuration server is required: the
    fully qualified host name of the form
    <hostname>.<domainname>(e.g. hostname.example.com), the port number
    (default 389), the suffix, the DN and password of a user having
    permission to write the configuration information, usually the
    configuration directory administrator, and if you are using security
    (TLS/SSL).  If you are using TLS/SSL, specify the TLS/SSL (LDAPS) port
    number (default 636) instead of the regular LDAP port number, and
    provide the CA certificate (in PEM/ASCII format).

    If you do not yet have a configuration directory server, enter 'No' to
    be prompted to set up one.

    Do you want to register this software with an existing
    configuration directory server? [no]:

    ==============================================================================
    Please enter the administrator ID for the configuration directory
    server.  This is the ID typically used to log in to the console.  You
    will also be prompted for the password.

    Configuration directory server
    administrator ID [admin]: ldapadmin
    Password:
    Password (confirm):

    ==============================================================================
    The information stored in the configuration directory server can be
    separated into different Administration Domains.  If you are managing
    multiple software releases at the same time, or managing information
    about multiple domains, you may use the Administration Domain to keep
    them separate.

    If you are not using administrative domains, press Enter to select the
    default.  Otherwise, enter some descriptive, unique name for the
    administration domain, such as the name of the organization
    responsible for managing the domain.

    Administration Domain [domain]:

    ==============================================================================
    The standard directory server network port number is 389.  However, if
    you are not logged as the superuser, or port 389 is in use, the
    default value will be a random unused port number greater than 1024.
    If you want to use port 389, make sure that you are logged in as the
    superuser, that port 389 is not in use.

    Directory server network port [389]:

    ==============================================================================
    Each instance of a directory server requires a unique identifier.
    This identifier is used to name the various
    instance specific files and directories in the file system,
    as well as for other uses as a server instance identifier.

    Directory server identifier [host]:

    ==============================================================================
    The suffix is the root of your directory tree.  The suffix must be a valid DN.
    It is recommended that you use the dc=domaincomponent suffix convention.
    For example, if your domain is example.com,
    you should use dc=example,dc=com for your suffix.
    Setup will create this initial suffix for you,
    but you may have more than one suffix.
    Use the directory server utilities to create additional suffixes.

    Suffix [dc=dn]:

    ==============================================================================
    Certain directory server operations require an administrative user.
    This user is referred to as the Directory Manager and typically has a
    bind Distinguished Name (DN) of cn=Directory Manager.
    You will also be prompted for the password for this user.  The password must
    be at least 8 characters long, and contain no spaces.
    Press Control-B or type the word "back", then Enter to back up and start over.

    Directory Manager DN [cn=Directory Manager]:
    Password:
    Password (confirm):

    ==============================================================================
    The Administration Server is separate from any of your web or application
    servers since it listens to a different port and access to it is
    restricted.

    Pick a port number between 1024 and 65535 to run your Administration
    Server on. You should NOT use a port number which you plan to
    run a web or application server on, rather, select a number which you
    will remember and which will not be used for anything else.

    Administration port [9830]: 80

    ==============================================================================
    The interactive phase is complete.  The script will now set up your
    servers.  Enter No or go Back if you want to change something.

    Are you ready to set up your servers? [yes]:

    ==============================================================================
    The interactive phase is complete.  The script will now set up your
    servers.  Enter No or go Back if you want to change something.

    Are you ready to set up your servers? [yes]:
    Creating directory server . . .
    Your new DS instance 'host' was successfully created.
    Creating the configuration directory server . . .
    Beginning Admin Server creation . . .
    Creating Admin Server files and directories . . .
    Updating adm.conf . . .
    Updating admpw . . .
    Registering admin server with the configuration directory server . . .
    Updating adm.conf with information from configuration directory server . . .
    Updating the configuration for the httpd engine . . .
    Starting admin server . . .
    output: Starting dirsrv-admin:
    output:                                                    [  OK  ]
    The admin server was successfully started.
    Admin server was successfully created, configured, and started.
    Exiting . . .
    Log file is '/tmp/setup_AUssC.log'

#### Update
    
    yum update 

### XMing

Windows XMing allows XDisplay to render the RHDS administration console on your local GFE.

#### Install

Download and install the XMing Server: http://sourceforge.net/projects/xming/

Connect to the server running RHDS.
As root, run the following to install the x11 required dependencies.

    yum install xauth xorg-x11-xauth xorg-x11-fonts-75dpi xorg-x11-fonts-misc liberation-sans-fonts xterm

Disconnect and setup Putty Session with X11 Forwarding:   
 * Bring up the Putty Configuration window.  
 * Connection->SSH->X11  
 * Check "Enable X11 forwarding"  
 
Connect again and run: 

    xauth list 

Copy the result X11 Session Identifier above. Login as root and run:

    xauth list
    xauth add <x11 session identifier>
    xauth list

The x11 session identifier is the entire string returned by `xauth list`.  Example:
```
[~]$ xauth list
[fqdn]/unix:10  MIT-MAGIC-COOKIE-1  2754e42964a8d54410c7d68e70d7f6c2
[~]$ sudo su
[sudo] password:
[root]$ xauth list
xauth:  file /root/.Xauthority does not exist
[root]$ xauth add [fqdn]/unix:10  MIT-MAGIC-COOKIE-1  2754e42964a8d54410c7d68e70d7f6c2
xauth:  file /root/.Xauthority does not exist
[root]$ xauth list
[fqdn]/unix:10  MIT-MAGIC-COOKIE-1  2754e42964a8d54410c7d68e70d7f6c2
[root]$
```  

Make sure Xming server is running on your GFE, then run `redhat-idm-console -a http://localhost:80` to get the RedHat Identify Management interface to display on your local machine.



## Update Directory Manager Password

1.  Stop the Directory Server. If the Directory Server is not stopped when the configuration files are edited, the changes are not applied.

        service dirsrv stop
    
2. Generate a new, hashed password using pwdhash. On Linux, the tool is in the /usr/bin directory. For example:

         /usr/bin/pwdhash newplaintextpass
        {SSHA}nbR/adfasdffbDbL0OaeleUoT21w==

3. In the configuration directory, open the dse.ldif file. For example: 

        vim /etc/dirsrv/slapd-<instance>/dse.ldif

4. Locate the nsslapd-rootpw parameter and update.

        nsslapd-rootpw: {SSHA}adfadfadsfadsf+adfadfadf==

5. Start the Directory Server. For example:
    
        service dirsrv start

6. When the Directory Server restarts, log into the Console again as Directory Manager or run the following command to verify that the password works.
    
        ldapsearch -x -D "cn=directory manager" -w newplaintextpass -s base -b "" "objectclass=*" 

### Use Ansible
        
        ansible-playbook ldap_admin_passwd.yml -i hosts-lp -e 'password=newplaintextpass' --limit=<host>


