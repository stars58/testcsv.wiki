## Step-by-Step Applying PSU Patch in Oracle 12c For Single-Instance
1. Check current version of Opatch Tool.
1. Upgrade the Opatch utility.
1. Take the backup of ORACLE_HOME.
1. Shutdown the Database and Listener.
1. Apply PSU patch on ORACLE_HOME.
1. Execute Post installation Scripts (datapatch)
1. Startup the Database and Listener.


1. TP - What did you learn in BIG Data?
1. 4v - vol, velocity, variety veracity
1. Architecture of Hadoop, map reduce, hive, sqoop , flume 
1. ETL vs ELT
1. Data protection low PCI, HIPAA, PDPA
1. Data visualization, types of charts, qiwkview, tableau
1. Programming using spark python jupyter notebook
1. Data preparation (cleaning, transform, exploration)
1. Supervised learning - classification, regression
1. Unsupervised learning - clustering , association
1. Data collection - clean up - analysis - training - evaluate -model - predict
1. Patching Questions

For GI RU/RUR use “opatchauto apply”. 
single instance DB use opatch apply

Best Practices for Complex Environments
Standby first patches
Patch serverB
Switchover to serverB (with a short downtime)
Patch serverA
Run required scripts (if needed) on serverB (now the primary)
You can switchover again if you wish to go back to serverA with another short downtime, but that’s not mandatory, your environment is already patched
Non standby first patches
Patch serverB but do not start the database after the patch
Patch serverA (downtime until the patch is installed)
Start both databases
Run any required scripts on serverA
RAC environment (assuming we have 3 nodes: serverA, serverB and serverC):
RAC rolling patches (no complete downtime)
Patch serverA and start it after the patch
Patch serverB and start it after the patch
Patch serverC and start it after the patch
Non RAC rolling patch
Patch serverA and don’t start the DB after the patch
Patch serverB and don’t start the DB after the patch
Shutdown the DB on serverC (a complete downtime)
Start serverA and serverB
Run any required scripts on serverA/B
Patch serverC and start the database

### Single Node1. 
High Level steps for applying the Patch 
1. Check current version of Opatch Tool
1. Upgrade the Opatch utility
1. Take the backup of ORACLE_HOME
1. Shutdown the Database and Listener
1. Apply PSU patch on ORACLE_HOME
1. opatch apply
1. Startup the Database and Listener
1. SQL> startup;
1. Execute Post installation Scripts (datapatch)
1. ./datapatch -verbose


Check the dba_registry_sqlpatch .
Multi Node
Prerequisites
Upgrade OPatch
Run OPatch Conflict Check
Run OPatch SystemSpace Check
Apply patch
Using opatchauto applying  -  opatchauto apply /u01/30135696
Monitoring  the log 

Node 2
Copy the patch folder from 1st node to  2nd node
Start applying on 2nd node
opatchauto apply /u01/30135696
Patch Post-Installation

SQL> SELECT description,ACTION,STATUS,TARGET_BUILD_TIMESTAMP from dba_registry_sqlpatch;
crsctl query crs releasepatch
invalid objects after the execution of datapatch should have utlrp.sql

## Exadata Features
* Smart flash cache -  flash memory = faster access
* Storage indexes - data maps predict the values fails within the min/max region
* Smart scan & cell offloading - move processing from DB to storage layer, reduce vol of traffic return to database
* Hybrid columnar compression- compress for direct load
* IORM - resource manager - policies to prioritize databases on storage layer

### Exadata Patching
Launch patchmgr from the compute node that is node 1 that has user equivalence setup to all the Compute nodes. 
Patch all the compute nodes except node 1 and later patch node 1 alone.
Exacheck for precheck
* Dcli -i root -gi command
* Patchmgr command
* Patchmgr -cells cell (patch firmware, ilom, storage)
* Patchmgr -dbnodes dbnodes (domU)

### Upgrade 12c to 19c 

* [PRE-UPGRADE TASKS](https://www.br8dba.com/upgrade-oracle-database-manually-from-12-2-0-1-to-19c/#pre)
* [2. Backup](https://www.br8dba.com/upgrade-oracle-database-manually-from-12-2-0-1-to-19c/#2)
* [3. Run preupgrade script](https://www.br8dba.com/upgrade-oracle-database-manually-from-12-2-0-1-to-19c/#3)
* [4. View Preupgrade log](https://www.br8dba.com/upgrade-oracle-database-manually-from-12-2-0-1-to-19c/#4)
* [5. Minimum tablespace sizes for upgrade](https://www.br8dba.com/upgrade-oracle-database-manually-from-12-2-0-1-to-19c/#5)
* [6. Update INITIALIZATION PARAMETERS](https://www.br8dba.com/upgrade-oracle-database-manually-from-12-2-0-1-to-19c/#6)
* [7. Gather DICTIONARY STATS](https://www.br8dba.com/upgrade-oracle-database-manually-from-12-2-0-1-to-19c/#7)
* [8. Purge Recyclebin](https://www.br8dba.com/upgrade-oracle-database-manually-from-12-2-0-1-to-19c/#8)
* [9. Refresh MVs](https://www.br8dba.com/upgrade-oracle-database-manually-from-12-2-0-1-to-19c/#9)
* [10. Run preupgrade_fixups.sql](https://www.br8dba.com/upgrade-oracle-database-manually-from-12-2-0-1-to-19c/#10)
* [11. Verify archive log dest size](https://www.br8dba.com/upgrade-oracle-database-manually-from-12-2-0-1-to-19c/#11)
* [12. Stop LISTENER](https://www.br8dba.com/upgrade-oracle-database-manually-from-12-2-0-1-to-19c/#12)
* [13. Create Flashback Guaranteed Restore Point](https://www.br8dba.com/upgrade-oracle-database-manually-from-12-2-0-1-to-19c/#13)
* [UPGRADE TASK](https://www.br8dba.com/upgrade-oracle-database-manually-from-12-2-0-1-to-19c/#upgrade)
* [14. Shutdown Database](https://www.br8dba.com/upgrade-oracle-database-manually-from-12-2-0-1-to-19c/#14)
* [15. Copy init and password files from 12c to 19c dbs home](https://www.br8dba.com/upgrade-oracle-database-manually-from-12-2-0-1-to-19c/#15)
* [16. Startup DB in Upgrade mode](https://www.br8dba.com/upgrade-oracle-database-manually-from-12-2-0-1-to-19c/#16)
* [17. Run dbupgrade](https://www.br8dba.com/upgrade-oracle-database-manually-from-12-2-0-1-to-19c/#17)
* [18. Starup DB from 19c home](https://www.br8dba.com/upgrade-oracle-database-manually-from-12-2-0-1-to-19c/#18)
* [POST-UPGRADE TASKS WHEN DBUA USING](https://www.br8dba.com/upgrade-oracle-database-manually-from-12-2-0-1-to-19c/#post)
* [19. Run catcon.pl to start utlrp.sql](https://www.br8dba.com/upgrade-oracle-database-manually-from-12-2-0-1-to-19c/#19)
* [20. Run postupgrade_fixups.sql](https://www.br8dba.com/upgrade-oracle-database-manually-from-12-2-0-1-to-19c/#20)
* [21. Upgrade Timezone](https://www.br8dba.com/upgrade-oracle-database-manually-from-12-2-0-1-to-19c/#21)
* [22. Run utlusts.sql](https://www.br8dba.com/upgrade-oracle-database-manually-from-12-2-0-1-to-19c/#22)
* [23. Run catuppst.sql](https://www.br8dba.com/upgrade-oracle-database-manually-from-12-2-0-1-to-19c/#23)
* [24. Re-Run postupgrade_fixups.sql](https://www.br8dba.com/upgrade-oracle-database-manually-from-12-2-0-1-to-19c/#24)
* [25. Reverify INVALID OBJECTS](https://www.br8dba.com/upgrade-oracle-database-manually-from-12-2-0-1-to-19c/#25)
* [26. Drop Restore point](https://www.br8dba.com/upgrade-oracle-database-manually-from-12-2-0-1-to-19c/#26)
* [27. Set COMPATIBALE parameter value to 19.0.0](https://www.br8dba.com/upgrade-oracle-database-manually-from-12-2-0-1-to-19c/#27)
* [28. Verify DBA_REGISTRY](https://www.br8dba.com/upgrade-oracle-database-manually-from-12-2-0-1-to-19c/#28)
* [29. Add TNS Entries in 19c TNS home](https://www.br8dba.com/upgrade-oracle-database-manually-from-12-2-0-1-to-19c/#29)
* [30. Password File – orapwCID](https://www.br8dba.com/upgrade-oracle-database-manually-from-12-2-0-1-to-19c/#30)
* [31. Edit oratab](https://www.br8dba.com/upgrade-oracle-database-manually-from-12-2-0-1-to-19c/#31)
* [32. Back Up the Database](https://www.br8dba.com/upgrade-oracle-database-manually-from-12-2-0-1-to-19c/#32)

## PDB questions
1. What are the common concepts of multitenant database?
- Multitenant database consists of
CDB is a container database which is similar like standalone database. Called CDB$ROOT
PDB$SEED is a template database to create a databases within the CDB databases
PDB<n> are individual or application databases
Data dictionary between this databases are shared via internal links called object link and data link
Users between CDB and PDB are different, there will be common users (starts with C##) and local users
When the CDB starts up, the PDB will be in mount state, you must open them exclusively
1. How about the datafiles system, sysaux , undo, redo etc , does they create when you create PDB?
- Datafiles are individual to each database for cdb and each pdb
Undofiles and redofiles are only one across container
Tempfiles can be created in each database or share one across all databases
SGA is shared across all databases
Background process are shared across all databases , no additional back ground process defined
1. How about creating a user?
- Well, this is something you have to be careful
Normally you will use create user username identified by password, however this is not work anymore.
When you want to create a common user across all databases for example, backupadmin, you must use C## as prefix
Create user c##username identified by password; will create common user across all databases
Create user c##username identified by password container=current; will create common user only at current container
create user username identified by password container=all; does not work since the username does not contain c## prefix
1. 11. How about AWR data, does it common across all databases or individual to database?
- Well that is why you have individual sysaux tablespace for each database, whenever the AWR statistics collected the statistics will be pushed respective databases not the common sysaux. Since this will give you the ability to have self contained database where if you plug this database to another instance, the statistics will not lost.
1. 12. So then, how to take a backup in Multitenant database? Shall i Take backup in rman does it take backup of all databases?
- Yes, if you use backup database this will take all databases backup,
To take the backup of only one particular db, use backup pluggable database
Note: Archivelog backups will not be taken using pluggable database backup

### Cloning PDB
Create a database link in the local database, pointing to the remote database.
Create a user in the remote database for use with the database link.
CREATE PLUGGABLE DATABASE pdb5new FROM pdb5@clone_link;
The PDB is opened in read-write mode to complete the process

### Troubleshooting
Adrci
Tfactl, ahf
Alert.log

migration
transaction : eg goldengate, logical standby, streams
non transaction : duplcate db, physical standby trasportable db

### Tuning
* Inefficient SQL
* Stale statistics
* Suboptimal execution plan
* Poorly construct SQL
* Using NOT
* Function in the select condition
* Not using bind variables
* Efficient SQL
* Minimal parsing
* Share cursors
* Using bind variables
* Indexes 
* Btree index
* Index Organize table
* Bitmap
* reverse index
* SQL tuning advisor
* SQL access advisor
* Bulk processing in PLSQL
* FORALL -to speed up non query DML
* BULK Collect - for others
* Result cache for freq access data
* Enable parallelism
* Partition 
* Range partition - partition by values
* Hash partition - partition with no obvious values
* List partition
* How to partition
* ALTER TABLE ... EXCHANGE PARTITION
* Alter table… move partition = 12c



## RAC Questions

Common RAC issues
*  Node eviction - network connectivity
*  Clusterware component
*  Security 

Check clusterware logs, AHF, 

difference between Scan Listener and Node listener

SCAN listeners that reroute connections --- to the local listener of the least loaded node

If you used the SCAN Listener, Clients don’t need to change any TNS configuration after any nodes are down or adding,removing new nodes in the Cluster. This provides a High Availability for applications.


What is a VIP in RAC use for?

The VIP is an alternate Virtual IP address assigned to each node in a cluster. During a node failure the VIP of the failed node moves to the surviving node and relays to the application that the node has gone down. Without VIP, the application will wait for TCP timeout and then find out that the session is no longer live due to the failure.

How do we know which database instances are part of a RAC cluster?

You can query the V$ACTIVE_INSTANCES view to determine the member instances of the RAC cluster

What is a rolling upgrade?

- A patch is considered a rolling if it is can be applied to the cluster binaries without having to shutting down the database in a RAC environment

What is cache fusion?
Ans:
- Transferring of data between RAC instances by using private network. Cache Fusion is the remote memory mapping of Oracle buffers, shared between the caches of participating nodes in the cluster

What is the purpose of Private Interconnect?
Ans:
- Clusterware uses the private interconnect for cluster synchronization (network heartbeat) and daemon communication between the clustered node

What is OCR file?
Ans:
- bRAC configuration information repository that manages information about the cluster node list and instance-to-node mapping information.

How do you identify the OCR file location?
Ans:
check /var/opt/oracle/ocr.loc or /etc/ocr.loc
- ocrcheck

What is Voting file/disk and how many files should be there?
- Voting disk is akin to the quorum disk, which helps to avoid the split-brain syndrome. Oracle RAC uses the voting disk to manage cluster membership by way of a health check and arbitrates cluster ownership among the instances in case of network failures

Number of voting files must be odd i.e. 1, 3, 5, 7, 9

How do I identify the voting disk location?
Ans:
-  crsctl query css votedisk

What is GNS?

Grid Naming service is alternative service to DNS , which will act as a sub domain in your DNS but managed by Oracle, with GNS the connection is routed to the cluster IP and manages internally
What is FAN?
Ans:
Applications can use Fast Application Notification (FAN) to enable rapid failure detection,

What is TAF and TAF policies?
Ans:
Transparent Application Failover (TAF) - A runtime failover for high availability environments, such as Real Application Clusters and Oracle Real Application Clusters Guard, TAF refers to the failover and re-establishment of application-to-service connections. It enables client applications to automatically reconnect to the database if the connection fails

How to know the public IPs, private IPs, VIPs in RAC?
Ans:
- olsnodes -n -p -i


How to kill Oracle session
- Ans : 
- alter system kill session 'SID, SERIAL#,@instance_id'

crsd – Cluster Resource Services Daemon. It manages the startup the resources like database, listener, VIP
cssd – Cluster Synchronization Services Daemon. Manages cluster configuration by controlling which nodes are members of the cluster
evmd – Event Manager Daemon

What is an OCR file?
- stores and manages information about the components that Oracle Clusterware controls, such as Oracle RAC databases, listeners, virtual IP addresses (VIPs), services and any applications.

What is Voting file/disk and how many files should be there?
- the voting disk to determine which instances are members of a cluster.
Number of voting files must be odd i.e. 1, 3, 5, 7, 9, 11, 13, 15(max) 

## Golden gate

### main components of the Goldengate replication?
* Manager
* Extract
* Pump
* Replicate

### Microservices
* Sender Server: Sends change data from source systems to the GoldenGate Microservices architecture
* Receiver Server: Receives change data from the source systems and updates the target systems
* Service Manager: Manages the lifecycle of the Microservices used to move and process data
* Admin Server: Provides a centralized point of control for the administration and management of the GoldenGate Microservices environment
* Distribution Server: Provides a centralized point for distributing and processing data
* Performance Metrics Server: Provides real-time performance metrics and statistics for the Microservices and data integration processes

### How can you see Golden Gate errors?
Answer:
ggsci> VIEW GGSEVT
ggserr.log file

### Common Issues
# data inconsistencies 
# performance issues - memory
# log file corruption
# security - password issues

What is the difference between classical extract and integrated extract?
- The Classic Capture mode is the traditional Extract process that accesses the database redo logs (optionally archive logs) to capture the DML changes -occurring on the objects specified in the parameter files.

In the Integrated Capture/Extract mode, GoldenGate works directly with the database log mining server to receive the data changes in the form of logical change records (LCRs).

What is the use of PASSTHRU and NOPASSTHRU parameters ?
- Answer:
parameter passthru indicates the source and target database tables structure are identical

Difference between Classic and Microservices
- Classic architecture in OGG involves deploying a single instance of the GoldenGate software on a server or a set of servers. This instance will handle all the data replication tasks, including capturing, transforming, and delivering data. In this architecture, GoldenGate is considered a monolithic application, where all the functionality is packaged together.

On the other hand, Microservices Architecture (MA) in OGG involves breaking down the GoldenGate application into smaller, independent services, each responsible for a specific function or task. These services communicate with each other via APIs and can be deployed, scaled, and updated independently. This architecture is designed to provide greater flexibility, scalability, and maintainability to the application.

## SQLServer
* SQL Server Mirroring vs SQL Server AlwaysOn
* Database Mirroring sessions allows for only one database at a time
* Mirroring is one-to-one meaning that you cannot have multi-site failovers
* Recovery point objective (RPO) generally refers to calculating how much data loss a company can experience within a period .RPO deals with the maximum amount of data loss
* Recovery time objective (RTO) often refers to the amount of time that an application, system and process can be down without causing significant damage to the business 


## Big Data
* Hadoop - 4v, mapreduce , yarn, HDFS
* Data access - Hive, pig , Hcatalog
* data transfer - sqoop, flume
* workflow - oozie, zookeeper
* nosql - hbase vs rdbms
* types of data : master, referenacne, operation
* security - preventive, detective, corrective
* sensitve data - PII, PHI, PCI
* data masking - redaction, tokeization, FPE, subsitution
* data in transit , sniffing, encryption
* loss of confidentiality, integrity
* types of hackers : hacktivist, cyber criminals, nation state, competitor, script kiddies, insiders
* data visualization
* exploratory, explanatory
* types of reports : standard, ad hoc, drilldown, alert, forcasting, predictive
* types of chart : 
* uni : bar, line, histogram
* bivariate : scatter plot
* dashboard
* outlier 
* spark, pyspark, jupyter
* machine learning : 
* classification, 
* regression ,
* Supervised,
* unsupervised learning
* linear regression
* logistic regression, decision tree
* k-means clustering
* neural networks