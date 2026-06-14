## Part 1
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

## Part 2
Database Patching
Role Relevance: The JD emphasizes patch management and system upgrades.

Interview Angle:

Explain rolling patching in RAC to minimize downtime.

Demonstrate knowledge of OPatch/datapatch workflows.

Highlight experience with security compliance (RU vs CPU).

Sample Answer: “In RAC, I apply patches in a rolling fashion using OPatch, ensuring one node remains online. After binaries are patched, I run datapatch to update the dictionary. This minimizes downtime and aligns with enterprise compliance requirements.”

🖧 RAC Concepts
Role Relevance: The JD stresses high availability and clustering.

Interview Angle:

Discuss cache fusion and how it ensures consistency.

Explain split brain detection and how voting disks prevent it.

Mention SCAN listeners and VIPs for client failover.

Sample Answer: “Cache fusion allows RAC nodes to share blocks via the interconnect, ensuring consistency. Split brain is prevented by voting disks and quorum rules. SCAN listeners simplify client connections, while VIPs enable fast failover.”

📂 OLR and OCR
Role Relevance: The JD highlights clusterware administration.

Interview Angle:

Differentiate OLR (local registry) vs OCR (cluster registry).

Show knowledge of backup/recovery procedures.

Sample Answer: “OCR stores cluster-wide resource info, while OLR is node-local. I ensure OCR backups are scheduled and verified using ocrconfig. In case of corruption, I can restore from logical or physical backups.”

⚠️ OCR Corruption Handling
Role Relevance: The JD requires disaster recovery planning.

Interview Angle:

Explain impact of OCR corruption (clusterware won’t start).

Detail recovery steps using backups.

Sample Answer: “If OCR is corrupted, clusterware cannot manage resources. I would restore from the latest backup using ocrconfig -restore. If backups are unavailable, the cluster must be rebuilt, which is why I enforce strict backup policies.”

⏪ Flashback Restore Points
Role Relevance: The JD mentions backup, recovery, and DR strategies.

Interview Angle:

Differentiate normal vs guaranteed restore points.

Show how flashback complements PITR.

Sample Answer: “Guaranteed restore points ensure flashback logs are retained until dropped, allowing rollback even after major changes like patching. This is faster than PITR since it uses flashback logs instead of restoring datafiles.”

## Part 3

Role & Responsibilities
“How does this role contribute to the bank’s overall IT strategy, especially in terms of high availability and disaster recovery?”

“What are the biggest challenges the database team is currently facing, and how would you expect me to help address them?”

🔧 Technology & Infrastructure
“What versions of Oracle Database and RAC are currently in use, and what’s the roadmap for upgrades or patching?”

“How does the team handle large‑scale patching across production RAC clusters while minimizing downtime?”

“Are there any plans to adopt cloud‑based Oracle solutions or hybrid architectures?”

📂 Clusterware & Recovery
“What is the current strategy for OCR/OLR backup and recovery, and how often are corruption scenarios tested in DR drills?”

“How frequently are flashback restore points used in practice, and do they form part of the standard rollback plan during patching?”

📊 Performance & Monitoring
“What monitoring tools or frameworks are used for RAC performance and cluster health?”

“How does the team approach proactive performance tuning versus reactive troubleshooting?”

🌍 Team & Culture
“How is the database engineering team structured, and how does it collaborate with application teams and infrastructure teams?”

“What opportunities exist for continuous learning and certification in Oracle technologies?”

🎯 Strategic Outlook
“What are the long‑term goals for database modernization at SMBC — for example, automation, DevOps integration, or cloud migration?”

“How does the bank balance regulatory compliance with innovation in database management?”

