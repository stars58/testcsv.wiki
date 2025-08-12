Oracle RAC & Database Interview Questions
### 1. RAC Setup & Networking
How many IP addresses are typically required for an Oracle RAC setup?

Can you explain the role of Public, Private, VIP, and SCAN IPs in RAC?

### 2. Patching & Maintenance
How is patching performed in an Oracle RAC environment?

What is rolling patching and how does it minimize downtime in RAC?

Explain how Oracle’s opatchauto tool helps automate patching in RAC.

What are the advantages and limitations of auto patching with opatchauto?

### 3. Recovery & Flashback
What types of recovery are available in Oracle databases?

Explain the difference between instance recovery, media recovery, and incomplete recovery.

What is Oracle Flashback technology and how does it differ from traditional recovery?

How does Flashback Database work in a RAC environment?

Can you use Flashback features for root cause analysis (RCA)? If yes, how?

### 4. Performance Tuning
What are the latest Oracle performance tuning techniques used in RAC environments?

How do AWR and ADDM reports help in performance tuning?

What is SQL Plan Management and how does it prevent execution plan regressions?

Explain adaptive query optimization and automatic indexing features in Oracle 12c and above.

How do you monitor long-running SQL statements in real-time?

What role does the Oracle In-Memory option play in performance improvement?

### 5. Resource Management & Profiles
What is an Oracle Profile and why is it important in managing database resources?

What are some common resource limits that can be set in a profile?

How do you create a profile and assign it to a user?

How do Profiles and Oracle Resource Manager complement each other in workload management?

What are best practices for designing profiles in a multi-tenant environment?
Oracle RAC & Database Interview Questions 1. RAC Setup & Networking How many IP addresses are typically required for an Oracle RAC setup? Can you explain the role of Public, Private, VIP, and SCAN IPs in RAC? 2. Patching & Maintenance How is patching performed in an Oracle RAC environment? What is rolling patching and how does it minimize downtime in RAC? Explain how Oracle’s opatchauto tool helps automate patching in RAC. What are the advantages and limitations of auto patching with opatchauto? 3. Recovery & Flashback What types of recovery are available in Oracle databases? Explain the difference between instance recovery, media recovery, and incomplete recovery. What is Oracle Flashback technology and how does it differ from traditional recovery? How does Flashback Database work in a RAC environment? Can you use Flashback features for root cause analysis (RCA)? If yes, how? 4. Performance Tuning What are the latest Oracle performance tuning techniques used in RAC environments? How do AWR and ADDM reports help in performance tuning? What is SQL Plan Management and how does it prevent execution plan regressions? Explain adaptive query optimization and automatic indexing features in Oracle 12c and above. How do you monitor long-running SQL statements in real-time? What role does the Oracle In-Memory option play in performance improvement? 5. Resource Management & Profiles What is an Oracle Profile and why is it important in managing database resources? What are some common resource limits that can be set in a profile? How do you create a profile and assign it to a user? How do Profiles and Oracle Resource Manager complement each other in workload management? What are best practices for designing profiles in a multi-tenant environment?
A typical Oracle RAC setup for two nodes requires 9 IP addresses: 2 public IPs (one per node), 2 private IPs for the interconnect, 2 VIPs (Virtual IPs for high availability/failover), and 3 SCAN IPs (Single Client Access Name for load balancing and connection management).

Public IPs: Used for external access to each RAC node, SSH, and general management. Should be static and correctly mapped in DNS or /etc/hosts for reliability.

Private IPs: Dedicated for Oracle RAC’s internal cluster interconnect traffic (cache fusion, heartbeat checks); isolated and ideally using a high-speed network.

VIPs (Virtual IPs): Enable transparent failover. If a node fails, VIP can be transferred, allowing apps to reconnect without DNS changes. Applications should use VIPs for improved failure handling.

SCAN IPs: Single Client Access Name enables clients to connect without specifying each node. RAC typically uses three SCAN IPs, balancing and redirecting connections as needed; crucial for scalability and availability.

Patching in Oracle RAC involves applying patches to both Grid Infrastructure (GI) and RAC database software, using utilities like OPatch and opatchauto. The rolling patching method allows patching one node at a time, keeping other nodes operational and minimizing downtime.

Rolling patching: In this method, patching is performed node-by-node; while one node is taken offline and patched, others remain available for service. This approach is feasible for one-off patches supporting rolling methodology and is preferred to maintain availability.

opatchauto tool: Automates patching of RAC environments, including patch verification, backup, deployment to GI and DB homes, and node restart. Opatchauto simplifies patching but requires correct configuration and compatibility.

Advantages of auto patching: Reduces manual effort, helps minimize errors, ensures patches are applied consistently across nodes, and supports rolling patching for uptime.

Limitations: It may not support all patch types (e.g. certain one-off patches), requires proper SSH equivalence and setup, and troubleshooting automation failures can be complex.

Recovery types in Oracle databases include instance recovery, media recovery, and incomplete recovery:

Instance recovery: Automatically performed by Oracle when a database instance fails but storage is intact. It synchronizes data in memory with disk (via online redo logs), performed upon restart in RAC or single-instance setups.

Media recovery: Restores lost/corrupted data files from backup and applies redo logs; needed when storage/media fails.

Incomplete recovery: Used to restore the database to a specific point-in-time, SCN, or after a particular event, potentially undoing recent transactions.

Oracle Flashback technology provides fast data recovery and investigation features unlike traditional restore/recovery:

Flashback Database: Quickly rewinds the entire database to a previous state, using flashback logs. In RAC, flashback logs must be present and accessible to all nodes, and Flashback Database can be used for cluster-wide recovery with proper configuration.

Root Cause Analysis: Features such as Flashback Query, Flashback Table, and Flashback Database allow for investigation and analysis of historical data states, helping identify and address the cause of data changes or loss.

Performance tuning techniques in RAC include:

Using AWR (Automatic Workload Repository) and ADDM (Automatic Database Diagnostic Monitor) reports for analysis; AWR provides snapshots of performance metrics, while ADDM automates bottleneck identification and recommendations.

SQL Plan Management maintains stable execution plans and prevents regressions after upgrades or environment changes.

Adaptive query optimization and automatic indexing (from Oracle 12c onwards) optimize execution plans and create/drop indexes to improve performance dynamically.

Real-time SQL monitoring allows tracking and troubleshooting long-running queries.

Oracle In-Memory option boosts analytics and OLTP performance through columnar storage and in-memory processing.

Resource management & profiles:

An Oracle profile sets limits on user resource consumption (e.g. sessions, CPU, I/O) to prevent resource abuse and promote fairness.

Common resource limits: password lifetime, failed login attempts, session idle time, CPU per session, and connect time.

Profiles are created with CREATE PROFILE and assigned using ALTER USER ... PROFILE ....

Profiles complement Oracle Resource Manager, which controls workload distribution among users, resource groups, and consumer groups, enabling tiered prioritization in multi-tenant and RAC environments.

Best practices: Design profiles according to user roles, application demands, and in conjunction with Resource Manager plans. In multi-tenant environments, customize profiles per PDB (pluggable database) for tenant isolation and control