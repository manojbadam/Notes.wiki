This document walks you through the installation and configuration of Ansible. 
# Architecture
Ansible is an IT automation tool. It can configure systems, deploy software, and orchestrate more advanced IT tasks such as continuous deployments or zero downtime rolling updates. Ansible manages machines in an agent-less manner over SSH. Ansible distinguishes two types of servers: controlling machines and nodes. First, there is a single controlling machine which is where orchestration begins. Nodes are managed by a controlling machine over SSH. The controlling machine describes the location of nodes through its inventory. 
## Step-by-step guide to configure Controlling server
* Install Ansible 
* Configure Ansible
* Test the Endpoint server

### Install Ansible
    sudo yum -y install epel-release
    sudo yum -y install ansible

### Configure Ansible

#### Controller server Configuration

##### SSH Configuration Method 1 - Creating a new Key pair 
    ssh-keygen
    cat ~/.ssh/id_rsa.pub (copy this value in all endpoint servers for the communication
##### SSH Configuration Method 2 - Use the existing Key pair
    mkdir -p ~/.ssh/
    chmod 700 ~/.ssh
    cd ~/.ssh
    vi id_rsa.pub (copy the public key from the existing key pair)
    chmod 644 id_rsa.pub
    vi id_rsa (copy the private key from the existing key pair)
    chmod 600 id_rsa
##### Ansible configuration file (/etc/ansible/ansible.cfg). Add/uncomment these lines
    sudo_user      = root
    ask_sudo_pass = True
    timeout = 60
    [privilege_escalation]
    become=True
    become_method=sudo
    become_user=root
    become_ask_pass=True

#### Endpoint server Configuration

##### SSH Configuration:
    mkdir -p ~/.ssh
    vi ~/.ssh/authorized_keys (copy the public key from controller server ~/.ssh/id_rsa.pub)
    chmod 700 ~/.ssh
    chmod 600 ~/.ssh/authorized_keys
    restorecon -R -v ~/.ssh_

##### Test the configuration setup

* Login to the Controller server
* Try to ssh into the Endpoint server (ex - ssh user@ipaddress)
* It souldnt ask you for any password
* Run ansible -m ping ipaddress