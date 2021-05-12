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
