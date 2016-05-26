 
This document will provide the steps to setup the MongoDB which replicates data across on-premise and Azure servers. 
Pre-Requisites:

* Docker is installed on all the servers
* firewall port 27017 is opened for input/output communication

### Architecture:
Active-standby architecture describes following features:
 1. Active database (read/write) - maintained at On-Premise servers
 2. Standby database (readonly) - maintained at another data center, in this case it is Azure.
 
This architecture can bear one data center loss (either on-premise or Azure), which makes this architecture more reliable. We also have a 3-Node MongoDB Replica set with one primary and two secondary nodes. Here arbiter is not required as there are enough instances which gets voting. As soon as the replica set is formed in this case we need to make sure all slaves(or secondary) are configured as read-only, which makes all slaves process the read requests. 

#### Distribution of MongoDB Nodes in the data centers.
| On-Premise Server            | Azure Server                    |
| ---------------------------- |:-------------------------------:|
| Mongo-Primary (Priority- 1)  |                                 |	 
| Mongo-Secondary(Priority- 1) | Mongo-Secondary (Priority - 0.5)|
 
Priority number is used to select the most favorable servers to become Mongo-Master. However in the above case to become a master, we can give equal priority to the on-premise servers or select one among them to have higher priority (based on hardware configuration). Azure server should be given least priority relatively, as Azure gets elected as master only when both on-Premise servers are down.

#### Disaster Recovery planning. 

Below table describes the behavior of MongoDB replicaset during the failure situations.

| Failed Environment        | Mongo-Replication status | Operational environment | Operating status |
| ------------------------- |:------------------------:|:-----------------------:|:-----------------|
|On-Premise servers are down|Active                    |Azure                    |Read only         |
|Azure servers are down     |Active                    |On-Premise               |Read/Write        |
##### Steps
Please follow the below steps across all servers.

* Build the docker image for MongoDB. 
* Run the docker container without passing replication set configuration
* Create the default users (root, admin, superuser & ramp_user)
* Start the docker container with passing replication set configuration 

Choose one of the server for Mongo-Master and please follow the below steps (By default all the 3 nodes behave in the same way until we start the replication set. The first server we initiate the replication will become the mongo-master server.) Usually the on-Premise server should be selected for initiating the replication, so the response times are good.

* Use the mongo client to access the mongo shell 
* Authenticate to admin db using below commands

`    use admin;`
    `db.auth("root","password");`

* Initiate the replication set 

`    rs.initiate();`

* Add the other two Mongo Instances to the replication set

`    rs.add("server1.corp.com:27017");`
    `rs.add("server2.corp.com:27017");`

* Check the status of replication set, verify if three members are available

`    rs.status();`

* Change the priority for the members
`    cfg = rs.conf();`
    `cfg.members[1].priority = 1`
    `cfg.members[2].priority = 0.5`
    `rs.reconfig(cfg,{force: true});`

### Disaster Recovery drill
In case of both On-Premise servers are down and two Mongo nodes are inactive. The third Mongo node installed on the Azure server will continue to run, but it will be stuck in the secondary (or slave) role. During the mongo-slave role, we can perform only read operations. To make the read/write actions during this phase, we need to make this as a primary. Please follow the below steps to make the secondary MongoDB to primary. 
* Connect to Mongo shell and authenticate to admin DB and run the below commands

`     cfg = rs.conf();`
     `cfg.members = [cfg.members[2]]`
     `rs.reconfig(cfg, {force : true})`

With this commands, we are removing both the on-premise MongoDB nodes from the replication set configuration from third node (Azure installed MongoDB). so it will continue to make read & write.  
 
 