This document walks through the setup of Zookeeper, Mesos and Marathon
## Step-by-step guide
Following is the sequence of steps followed
* Install and configure zookeeper
* Install and configure Mesos (Master and slave)
* Install and configure Marathon

Note - we assume we are setting up the 3-node cluster of all services for High availability. However the steps are same if we want to form big cluster.

## ZooKeeper Setup
#### Step 1 : Install Zookeeper
    sudo rpm -Uvh http://repos.mesosphere.io/el/7/noarch/RPMS/mesosphere-el-repo-7-1.noarch.rpm
    sudo yum -y install mesosphere-zookeeper
#### Step 2: Configure the Zookeeper 
On each server, give a unique zookeeper server id as below

    echo 1 > /var/lib/zookeeper/myid (run this command on server 1)
    echo 2 > /var/lib/zookeeper/myid (run this command on server 2)
    echo 3 > /var/lib/zookeeper/myid (run this command on server 3)

On each server, update the zookeeper config file (/etc/zookeeper/conf/zoo.cfg) with below information. The same config snippet should be copied on all the servers. 

    server.1=server1_ip_address:2888:3888 (Ex: 10.193.137.18:2888:3888)
    server.2=server2_ip_address:2888:3888
    server.3=server3_ip_address:2888:3888

#### Step 3: Start the Zookeeper Service
    systemctl start zookeeper
#### Step 4: Verify the successful configuration of Zookeeper
On each server, run the below command and observe the tail/recent logs, we should not expect any error messages and all the logs should display the same leader name/ip address syncing message.

    journalctl -u zookeeper --reverse

This concludes the setup of Zookeeper.

## Mesos Setup
#### Step 1: Install Mesos on both master and slave servers
    sudo rpm -Uvh http://repos.mesosphere.io/el/7/noarch/RPMS/mesosphere-el-repo-7-1.noarch.rpm
    sudo yum -y install mesos
#### Step 2: Configure the Mesos Masters
    rm -rf /etc/default/mesos-master (the same command needs to be run across all mesos master servers)
    echo 'ramp_mesos' > /etc/mesos-master/cluster (the same command needs to be run across all mesos master servers)
    echo '2' > /etc/mesos-master/quorum (the same command needs to be run across all mesos master servers)
    echo 'zk://10.193.137.18:2181,10.193.137.19:2181,10.193.137.20:2181/mesos' > /etc/mesos/zk (the same command needs to be run across all mesos master servers. Server IPs are for reference)

#### Step 3: Start the Mesos Master service
    systemctl start mesos-master
#### Step 4: Verify the successful configuration of Mesos-Master service
On each server, run the below command and observe the tail/recent logs, we should not expect any error messages and all the logs should display the same leader name/ip address syncing message.

    journalctl -u mesos-master --reverse

Also verify if the Mesos GUI is properly loading

    http://<serverIP:5050> (Ex - http://10.193.137.18:5050)

#### Step 5: Configure the Mesos slaves
    rm -rf /etc/default/mesos-slave (the same command needs to be run across all mesos slave servers)
    echo 'zk://10.193.137.18:2181,10.193.137.19:2181,10.193.137.20:2181/mesos' > /etc/mesos/zk (the same command needs to be run across all mesos slave servers. Server IPs are for reference)
    echo 'docker,mesos' > /etc/mesos-slave/containerizers (the same command needs to be run across all mesos slave servers)
    echo '5mins' > /etc/mesos-slave/executor_registration_timeout
#### Step 6: Start the Mesos slave service
    systemctl start mesos-slave
#### Step 7: Verify the successful configuration of Mesos-slave service
On each server, run the below command and observe the tail/recent logs, we should not expect any error messages and all the logs should display the same leader name/ip address syncing message.

    journalctl -u mesos-slave --reverse

Also verify if the Mesos GUI is properly loading and all the slaves are reflected under slaves tab.

    http://<serverIP:5050> (Ex - http://10.193.137.18:5050)

This concludes the setup of Mesos.

## Marathon Setup
#### Step 1: Install Marathon on all mesos-master servers
    sudo rpm -Uvh http://repos.mesosphere.io/el/7/noarch/RPMS/mesosphere-el-repo-7-1.noarch.rpm
    sudo yum -y install marathon
#### Step 2: Configure Marathon
    echo 'username:password' > /etc/marathon/conf/http_credentials  (the same command needs to be run across all marathon servers)
    echo 'zk://10.193.137.18:2181,10.193.137.19:2181,10.193.137.20:2181/mesos' > /etc/marathon/conf/master (the same command needs to be run across all marathon servers)
    echo 'zk://10.193.137.18:2181,10.193.137.19:2181,10.193.137.20:2181/marathon' > /etc/marathon/conf/zk (the same command needs to be run across all marathon servers)
#### Step 3: Start the Marathon service
    systemctl start marathon
#### Step 4: Verify the successful configuration of Marathon service
On each server, run the below command and observe the tail/recent logs, we should not expect any error messages and all the logs should display the same leader name/ip address syncing message.

    journalctl -u marathon --reverse

Also verify if the Marathon GUI is properly loading and verify the MesosLeaderUri value in the About section. 

    http://<serverIP:8080> (Ex - http://10.193.137.18:8080)

This concludes the setup of Marathon.