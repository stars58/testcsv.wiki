🔧 Oracle Database Patching
Q: What is the difference between a Release Update (RU) and a Critical Patch Update (CPU)?
A: RU includes both bug fixes and security patches, released quarterly. CPU is security-only and has been deprecated in favor of RU.

Q: How do you apply patches in RAC with minimal downtime?
A: Use rolling patching with OPatch, applying patches node by node while keeping the cluster online.

Q: What is OPatch and datapatch?
A: OPatch applies binaries to Oracle Home; datapatch updates the database dictionary after patching.

🖧 Oracle RAC Concepts
Q: What is cache fusion?
A: It’s the mechanism by which RAC instances share data blocks across the interconnect to maintain consistency.

Q: What is a split brain scenario?
A: When RAC nodes lose communication and independently update blocks, risking data inconsistency.

Q: Why are VIPs used in RAC?
A: To allow fast failover; if a node fails, its VIP is moved to another node, avoiding long client timeouts.

📂 OLR and OCR
Q: What is the difference between OLR and OCR?
A: OCR (Oracle Cluster Registry) stores cluster-wide configuration and resource info. OLR (Oracle Local Registry) is node-specific, storing local clusterware info.

Q: How do you back up OCR?
A: Automatic backups are taken every 4 hours; manual backups can be done using ocrconfig -manualbackup.

⚠️ OCR Corruption Handling
Q: What happens if OCR is corrupted?
A: Clusterware cannot start, and resources cannot be managed. Recovery is done using the latest logical or physical OCR backup.


Q: What if both OCR and backups are lost?
A: The cluster must be rebuilt, reconfiguring resources manually.

⏪ Flashback Restore Points
Q: What is a guaranteed restore point?
A: A restore point that ensures flashback logs are retained until the restore point is dropped, allowing guaranteed rollback.

Q: How is Flashback Database different from point-in-time recovery?
A: Flashback is faster since it uses flashback logs instead of restoring datafiles from backup.

Q: What background process manages flashback logs?
A: RVWR (Recovery Writer).