# Maven Installation

## Overview

Maven is a build automation tool, developed by the Apache Software Foundation, used primarily for Java projects.

## References

https://en.wikipedia.org/wiki/Apache_Maven
https://maven.apache.org/

## Pre-Requisites

### Java

Java must be installed with JAVA_HOME and the java executable included in your PATH variable. Please see the Java Installation document for more information.

### Keystore (Optional)
Note: In some cases, when interacting with a Nexus repository that presents self signed certificates, the Certificate Authority certificate must be imported into a Java Keystore that can be read by maven. The following link explains how to create the Keystore using the Java Keytool and how to reference the created Keystore using the MAVEN_OPTS environment variable.

https://maven.apache.org/guides/mini/guide-repository-ssl.html

## Installation

The information below demonstrates both Windows and Linux installation of Maven.

### Windows

See Chocolatey Installation Document on how to Install the Chocolatey Windows Package Manager. Run PowerShell as Administrator and execute the following commands.

    ##################################
    # install
    ##################################
    choco install -y maven --version=3.8.2

    ##################################
    # output
    ##################################
    Chocolatey v0.11.3
    Installing the following packages:
    maven
    By installing, you accept licenses for the packages.
    Progress: Downloading maven 3.8.2... 100%

    maven v3.8.2 [Approved]
    maven package files install completed. Performing other installation steps.
    C:\Users\vhaisbwhetsjo0\.m2
    PATH environment variable does not have %M2_HOME%\bin in it. Adding...
    Environment Vars (like PATH) have changed. Close/reopen your shell to
     see the changes (or in powershell/cmd.exe just type `refreshenv`).
     The install of maven was successful.
      Software installed to 'C:\ProgramData\chocolatey\lib\maven\apache-maven-3.8.2'

    Chocolatey installed 1/1 packages.
     See the log for details (C:\ProgramData\chocolatey\logs\chocolatey.log).

    ###############################################
    # verify
    ###############################################
    # start a new powershell terminal
    mvn -version
    Apache Maven 3.8.2 (ea98e05a04480131370aa0c110b8c54cf726c06f)
    Maven home: C:\ProgramData\chocolatey\lib\maven\apache-maven-3.8.2
    Java version: 1.8.0_312, vendor: Oracle Corporation, runtime: C:\Program Files\OpenJDK\openjdk-8u312-b07\jre
    Default locale: en_US, platform encoding: Cp1252
    OS name: "windows 10", version: "10.0", arch: "amd64", family: "windows"

### Linux

#### Option 1 - Tarball

    ##################################
    # download, extract and install
    ##################################
    sudo rm -rf /tmp/apache-maven-3.8.2
    sudo wget https://nexus.aws.myhealth.va.gov/repository/tools/maven/apache-maven-3.8.2-bin.tar.gz -P /tmp
    sudo mkdir -p /opt/maven
    sudo tar -xvzf /tmp/apache-maven-3.8.2-bin.tar.gz --strip-components=1 -C /opt/maven

    ##################################
    # settings - local
    ##################################
    sudo cat <<EOT >>> ~/.bash_profile
    # maven
    export M2_HOME=/opt/maven
    export MAVEN_HOME=/opt/maven
    export PATH=\${M2_HOME}/bin:\${PATH}
    EOT
    source ~/.bash_profile.sh

    ##################################
    # settings - global
    ##################################
    sudo tee /etc/profile.d/mvn.sh > /dev/null <<EOF
    # maven
    export M2_HOME=/opt/maven
    export MAVEN_HOME=/opt/maven
    export PATH=\${M2_HOME}/bin:\${PATH}
    EOF
    source /etc/profile.d/mvn.sh

    ##################################
    # verify 
    ##################################
    mvn --version 

    Apache Maven 3.8.4 (9b656c72d54e5bacbed989b64718c159fe39b537)
    Maven home: /opt/maven
    Java version: 1.8.0_322, vendor: Red Hat, Inc., runtime: /usr/lib/jvm/java-1.8.0-openjdk-1.8.0.322.b06-2.el8_5.x86_64/jre
    Default locale: en_US, platform encoding: UTF-8
    OS name: "linux", version: "4.18.0-358.el8.x86_64", arch: "amd64", family: "unix"

#### Option 2 - Package Manager

    ##################################
    # install
    ##################################
    sudo yum install -y maven-3.8.2

    ##################################
    # settings - local
    ##################################
    sudo cat <<EOT >>> ~/.bash_profile
    # maven
    export M2_HOME=/usr/bin/mvn
    export MAVEN_HOME=/usr/bin/mvn
    export PATH=\${M2_HOME}/bin:\${PATH}
    EOT
    source ~/.bash_profile.sh

    ##################################
    # settings - global
    ##################################
    sudo tee /etc/profile.d/mvn.sh > /dev/null <<EOF
    # maven
    export M2_HOME=/usr/bin/mvn
    export MAVEN_HOME=/usr/bin/mvn
    export PATH=\${M2_HOME}/bin:\${PATH}
    EOF
    source /etc/profile.d/mvn.sh

    ##################################
    # verify 
    ##################################
    mvn --version 

    Apache Maven 3.8.4 (9b656c72d54e5bacbed989b64718c159fe39b537)
    Maven home: /opt/maven
    Java version: 1.8.0_322, vendor: Red Hat, Inc., runtime: /usr/lib/jvm/java-1.8.0-openjdk-1.8.0.322.b06-2.el8_5.x86_64/jre
    Default locale: en_US, platform encoding: UTF-8
    OS name: "linux", version: "4.18.0-358.el8.x86_64", arch: "amd64", family: "unix"


## Password Encryption

In order to interact with an Artifact Server (Nexus) that enforces authentication, you must:

* create a ~/.m2/settings-security.xml file containing a maven master password
* include your username and encrypted password in the server entries of the settings.xml file.

### How to Create a Master Password

Execute the following command to generate an encrypted version of the master password

    # encrypt master password
    mvn --encrypt-master-password <password>

    # example output
    {jSMOWnoPFgsHVpMvz5VrIt5kRbzGpI8u+9EF1iFQyJQ=}

Store this password in a ~/.m2/settings-security.xml file which should look like the following

    <settingsSecurity>
      <master>{jSMOWnoPFgsHVpMvz5VrIt5kRbzGpI8u+9EF1iFQyJQ=}</master>
    </settingsSecurity>

### How to Encrypt Server Passwords

Execute the following command to generate an encrypted version of the password

    # encrypt password
    mvn --encrypt-password <password>

    # example output
    {COQLCE6DU6GtcS5P=}

Copy and paste it into the servers section of your ~/.m2/settings.xml file.

    <settings>
    ...
      <servers>
        <server>
          <id>mhv-nexus-maven-releases</id>
          <username>jwhetsell</username>
          <password>{COQLCE6DU6GtcS5P=}</password>
        </server>
      </servers>
    </settings>
















# Maven

## Requirements

### Java 7

See Java Installation Document

#### Install

**Script**

    echo ===========================================================
    echo "######### maven-install.sh #########"
    echo ===========================================================
    sudo wget --quiet https://apache.osuosl.org/maven/maven-3/3.6.3/binaries/apache-maven-3.6.3-bin.tar.gz -P /tmp
    sudo tar xf /tmp/apache-maven-3.6.3-bin.tar.gz -C /opt/maven
    sudo ln -sf /opt/maven/apache-maven-3.6.3 /opt/maven/maven-current

    #Solution 1 - Create separate mvn profile for vagrant user
    #sudo cat <<EOF >~/.mvn_profile 
    #export M2_HOME=/opt/maven/maven-current
    #export MAVEN_HOME=/opt/maven/maven-current
    #export PATH=\${M2_HOME}/bin:\${PATH}
    #EOF
    #grep -qxF 'source .mvn_profile' ~/.bash_profile || echo 'source .mvn_profile' >> ~/.bash_profile
    #source ~/.bash_profile

    #Solution 2 - Modify Bash_profile for vagrant user
    #grep -qxF '# Maven' ~/.bash_profile || echo -e '\n# Maven' >> ~/.bash_profile
    #grep -qxF 'export M2_HOME=/opt/maven/maven-current' ~/.bash_profile || echo 'export M2_HOME=/opt/maven/maven-current' >> ~/.bash_profile
    #grep -qxF 'export MAVEN_HOME=/opt/maven/maven-current' ~/.bash_profile || echo 'export MAVEN_HOME=/opt/maven/maven-current' >> ~/.bash_profile
    #grep -qxF 'export PATH=${M2_HOME}/bin:${PATH}' ~/.bash_profile || echo -e 'export PATH=${M2_HOME}/bin:${PATH}\n' >> ~/.bash_profile 

    # Solution 3 -  Global profile
    # sudo cat <<EOF >/etc/profile.d/mvn.sh 
    sudo tee /etc/profile.d/mvn.sh > /dev/null <<EOF
    export M2_HOME=/opt/maven/maven-current
    MAVEN_HOME=/opt/maven/maven-current
    export PATH=\${M2_HOME}/bin:\${PATH}
    EOF

    source /etc/profile.d/mvn.sh

** Manual **

    wget --quiet https://apache.osuosl.org/maven/maven-3/3.6.3/binaries/apache-maven-3.6.3-bin.tar.gz
    mkdir /opt/maven
    mv apache-maven-3.6.3-bin.tar.gz /opt/maven
    cd /opt/maven
    tar -xvzf apache-maven-3.6.3-bin.tar.gz
    mv apache-maven-3.6.3 maven-3.6.3
    unlink maven-current
    ln -s maven-3.6.3 maven-current
    chown -R root:root /opt/maven
    vim /etc/profile.d/maven.sh (optionally, these can be in ~/.bashrc if configured for user only)

#
# Maven
#

    export M2_HOME=/opt/maven/maven-current
    export M2=$M2_HOME/bin
    export PATH=$PATH:$M2_HOME/bin
    export MAVEN_OPTS="-Xmx2048m -XX:MaxPermSize=512m"

#### Settings

Setup maven to interact with Nexus archive repository.

    create ~/.m2 directory if not already created
    add settings.xml to ~/.m2 directory. 
    The settings.xml file is included in google docs dev/maven folder
    add settings-security.xml to ~/.m2 directory.
    The settings-security.xml file is included in the google docs dev/maven folder
    run mvn -emp <ldappassword> and update settings-security.xml with the hashed output.
    Line 2: <master><!-- hash output of mvn -emp <password> --- > </master>
    run mvn -ep <ldappassword> and update settings.xml with the hashed output.
    Line 23 <username><!-- ldap username -- ></username>
    Line 24 <password><!-- hash output of mvn -ep <password> -- ></password>
