# WebSphere JDBC Master Course — Zero to Lead

---

# 2. Level 0 — Database Foundations (Oracle + PostgreSQL)

**Objective:** Build the database knowledge a WebSphere admin needs to read a DBA's mind and prove whether a problem is in the app, the pool or the database.

**Track type:** Parallel / prerequisite-as-needed. Does **not** block Lesson 15. Do the DB lessons whenever a later lesson needs them (for example DB-17 before Level 3 monitoring, DB-18 before Level 4 transactions).

**Sandbox:** Oracle XE + PostgreSQL 13 on the lab VMs. Clients: `sqlplus`, `psql`.

### Part A — Core Concepts and SQL

| Lesson | Topic | Practice |
|---|---|---|
| DB-01 | Database, table, row, column; why banks need databases | Draw the CUSTOMER table |
| DB-02 | Oracle vs PostgreSQL in banking | Write a comparison table from memory |
| DB-03 | RDBMS and ACID | ₹5,000 transfer story — break each letter |
| DB-04 | Primary key, foreign key | Design CUSTOMER ↔ ACCOUNT |
| DB-05 | Indexes — when they help and when they hurt | Employee directory analogy, then real `EXPLAIN` |
| DB-06 | Schema, tablespace, instance/cluster, client tools | Install and connect with `sqlplus` and `psql` |
| DB-07 | COMMIT / ROLLBACK, auto-commit behavior | BEGIN → UPDATE → ROLLBACK on both DBs |
| DB-08 | SELECT, WHERE, ORDER BY, DISTINCT | 20 queries |
| DB-09 | INSERT, UPDATE, DELETE and safe-change discipline | Safe-delete practice with WHERE check + rollback |
| DB-10 | INNER / LEFT / RIGHT JOIN | Orphan record hunt |
| DB-11 | 3-table join: Customer ↔ Account ↔ Transaction | Full transaction history |
| DB-12 | GROUP BY, HAVING vs WHERE | Branches with more than 1,000 transactions |
| DB-13 | Subqueries and CASE WHEN | NEFT / IMPS / UPI mapping |
| DB-14 | **SQL Test** — 20 mixed queries, 60 minutes | Timed, explain aloud |

### Part B — Real-Time Database Operations

| Lesson | Topic | Practice |
|---|---|---|
| DB-15 | **Oracle architecture:** instance, SGA/PGA, listener, SID vs Service Name, `tnsnames.ora` | Connect by SID and by service name; break and fix the listener |
| DB-16 | **PostgreSQL architecture:** postmaster, shared buffers, WAL, `pg_hba.conf`, `max_connections` | Edit `pg_hba.conf`, reload, test access |
| DB-17 | Session monitoring: `V$SESSION`, `V$SESSION_LONGOPS` / `pg_stat_activity` | Find who is connected, who is idle, who is running long |
| DB-18 | Locks: wait, timeout, deadlock; blocking-session queries (`V$LOCK`, `DBA_BLOCKERS` / `pg_locks`) | Create a deadlock on purpose and read it |
| DB-19 | Maintenance: statistics, `VACUUM` / `ANALYZE`, backup basics (RMAN / `pg_dump`, `pg_basebackup`), standby concept (Data Guard / streaming replication) | Run stats refresh and a logical backup |
| DB-20 | Error codes: `ORA-12505`, `ORA-12541`, `ORA-00020`, `ORA-01555`, `ORA-01000` / PostgreSQL SQLSTATE (`08xxx`, `53300`, `40001`, `40P01`) | Error-to-cause cheat sheet |
| DB-21 | Performance views: AWR/ASH reading, `V$SQL` / `pg_stat_statements`, EOD batch monitoring, why queries go slow | Find the top SQL on both DBs |
| DB-22 | **Module Test:** month-end deadlock + failover stale-connection scenario | Timed, aloud |

---

# 3. Level 1 — Beginner: JDBC Fundamentals ✅

**Objective:** Understand JDBC from absolute basics.

**Theory Progress: 7/7 Completed**

| Lesson | Theory Topic | Practical Lab |
|---|---|---|
| 1 | What is JDBC? Why WebSphere needs JDBC | Lab 1.1 — Understand application-to-database communication |
| 2 | JDBC Driver — Oracle and PostgreSQL (Type 2 vs Type 4) | Lab 1.2 — Identify JDBC drivers, JAR files and driver classes |
| 3 | JDBC Provider — Oracle and PostgreSQL | Lab 1.3 — Understand JDBC Provider architecture |
| 4 | DataSource — Complete Fundamentals | Lab 1.4 — Identify DataSource properties |
| 5 | JNDI — Resource Lookup | Lab 1.5 — Understand JNDI lookup and resource mapping |
| 6 | Connection Pool — Fundamentals | Lab 1.6 — Understand connection reuse |
| 7 | Complete JDBC Architecture and Request Flow | Lab 1.7 — Trace DigiStack Bank Check Balance request |

**Practical Outcomes**

- Explain JDBC architecture.
- Understand JDBC Driver, Provider, DataSource and JNDI.
- Explain how a banking application connects to a database.
- Understand the complete application-to-database request flow.

**Final Deliverable:** JDBC architecture diagram and explanation.

---

# 4. Level 2 — Beginner to Intermediate: WebSphere JDBC Configuration ✅

**Objective:** Independently configure JDBC resources using the WebSphere Admin Console.

**Theory Progress: 7/7 Completed**

| Lesson | Theory Topic | Practical Lab |
|---|---|---|
| 8 | JDBC Driver installation and directory structure (`ojdbc8.jar`, `postgresql.jar`, WAS variables, classpath mistakes) | Lab 2.1 — Install PostgreSQL JDBC driver |
| 9 | Oracle JDBC Provider creation | Lab 2.2 — Create Oracle JDBC Provider |
| 10 | PostgreSQL JDBC Provider creation | Lab 2.3 — Create PostgreSQL JDBC Provider |
| 11 | Oracle and PostgreSQL DataSource creation (every field, URL forms, `driverType=4`) | Lab 2.4 — Create both DataSources |
| 12 | JNDI configuration and application mapping (`jdbc/app/env/DB` naming, resource references) | Lab 2.5 — Configure JNDI and resource references |
| 13 | JAAS / J2C authentication alias (container vs component-managed auth, mapping configuration) | Lab 2.6 — Create and configure authentication aliases |
| 14 | Scope (Cell / Node / Cluster / Server) and Test Connection internals | Lab 2.7 — Configure scope and test connections |

**Practical Outcomes**

- Install Oracle and PostgreSQL JDBC drivers.
- Configure JDBC Providers.
- Create Oracle and PostgreSQL DataSources.
- Configure JNDI names and J2C authentication aliases.
- Understand Cell, Node, Cluster and Server scopes.
- Test database connectivity.

**Final Deliverable:** Working Oracle and PostgreSQL JDBC configurations with validation evidence.

---

# 5. Level 3 — Intermediate: Connection Pool Management

**Objective:** Manage JDBC connection pools like a production WebSphere administrator.

**Theory Progress: 0/10**

| Lesson | Theory Topic | Practical Lab |
|---|---|---|
| 15 | Connection Pool Architecture — physical vs logical connections, lifecycle | Lab 3.1 — Trace physical and logical connection lifecycle |
| 16 | Minimum and Maximum Connections | Lab 3.2 — Configure minimum and maximum pool size |
| 17 | Connection Timeout | Lab 3.3 — Simulate connection waiting and timeout |
| 18 | Unused Timeout and Aged Timeout | Lab 3.4 — Configure idle and aged connection timeouts |
| 19 | Reap Time | Lab 3.5 — Configure and observe reap time |
| 20 | Unused Connection Cleanup | Lab 3.6 — Understand unused connection cleanup |
| 21 | Connection Validation, PreTest (`connectionTestQuery`) and Purge Policy | Lab 3.7 — Configure validation and purge behavior |
| 22 | Statement Cache and cursor limits — Oracle `open_cursors` outage RCA (cache × pool × datasource math) | Lab 3.8 — Reproduce and fix an `ORA-01000` cursor outage |
| 23 | Pool sizing math: TPS, thread pool → connection pool → DB limits (Oracle `processes/sessions`, PostgreSQL `max_connections`); salary-day and EOD headroom | Lab 3.9 — Size pools for 500 TPS and validate against DB limits |
| 24 | Connection Pool Monitoring and Performance — PMI, Tivoli Performance Viewer (PoolSize, FreePoolSize, WaitTime, PercentUsed), javacore waits | Lab 3.10 — Monitor JDBC pool statistics using PMI |

**Practical Outcomes**

- Configure minimum and maximum pool sizes and all timeouts.
- Configure validation and purge policy.
- Size a pool with real numbers and check it against Oracle and PostgreSQL limits.
- Explain statement cache and cursor exhaustion.
- Monitor pool statistics and identify exhaustion.

**Module Test:** *9 AM rush — pool maxed out; Loan app connection leak* (answer aloud, interview style).

**Final Deliverable:** Configured and monitored JDBC connection pools with documented settings and a sizing worksheet.

---

# 6. Level 4 — Advanced: Transactions, High Availability and Production JDBC

**Objective:** Handle real-world transaction, failover and connectivity problems.

**Theory Progress: 0/10**

| Lesson | Theory Topic | Practical Lab |
|---|---|---|
| 25 | XA vs Non-XA DataSources; 1PC vs 2PC; last participant support; ₹50,000 Savings → Credit Card transfer story | Lab 4.1 — Configure and compare XA and Non-XA resources |
| 26 | Database Transactions — commit, rollback, isolation, auto-commit in WebSphere | Lab 4.2 — Demonstrate commit and rollback |
| 27 | Transaction Recovery — transaction logs, in-doubt/orphaned XA transactions, `WTRN` errors, `XAER_RMERR` playbook, Oracle `DBA_PENDING_TRANSACTIONS` / PostgreSQL `pg_prepared_xacts` | Lab 4.3 — Create and recover an in-doubt transaction |
| 28 | JDBC Driver Upgrade and Fixpack Strategy — cell-wide upgrade, rollback, driver-vs-WAS-vs-DB compatibility matrix | Lab 4.4 — Perform controlled JDBC driver upgrade with backout |
| 29 | Oracle RAC, SCAN and Database Failover | Lab 4.5 — Validate RAC connectivity and failover |
| 30 | Oracle FAN / FCF / ONS and UCP — `fanEnabled`, runtime load balancing, stale-connection storm fix | Lab 4.6 — Configure and test FCF during a node failure |
| 31 | PostgreSQL High Availability from the WAS side — multi-host JDBC URL (`targetServerType`), streaming replication, Patroni / HAProxy / pgBouncer overview, Oracle Data Guard from WAS side, auto-retry properties, DR runbook | Lab 4.7 — Fail over PostgreSQL primary and observe WebSphere behavior |
| 32 | JDBC Connection Leaks — leak patterns, connection tracking, `orphanResourceAssociation`, full leak RCA | Lab 4.8 — Simulate and troubleshoot a connection leak |
| 33 | Stale Connections and Database Restart — firewall idle-kill → `agedTimeout`, pool purge, **DataStoreHelper** (default vs custom, SQL error → `StaleConnectionException` mapping) | Lab 4.9 — Restart database and investigate stale connections |
| 34 | JDBC Performance Tuning and Tracing — `com.ibm.ws.rsadapter.*=all`, slow query vs slow application proof, `DSRA0010E` pool exhaustion diagnosis | Lab 4.10 — Tune pool and prove where time is spent |

**Practical Outcomes**

- Understand XA vs Non-XA and 2PC with a banking story.
- Recover in-doubt transactions on Oracle and PostgreSQL.
- Perform controlled driver upgrades with rollback.
- Handle Oracle RAC and PostgreSQL failover from the WebSphere side.
- Troubleshoot leaks, stale connections and slow responses.
- Use JDBC trace to separate database slowness from application slowness.

**Module Tests:**
- Rebuild an Oracle XA DataSource from memory in under 30 minutes.
- *40-second page → 2 seconds* + DR drill scenario.

**Final Deliverable:** Production JDBC troubleshooting and maintenance runbook.

---

# 7. Level 5 — Expert: JDBC Security and Hardening

**Objective:** Secure the path from WebSphere to the database and rotate credentials with zero downtime.

**Theory Progress: 0/4**

| Lesson | Theory Topic | Practical Lab |
|---|---|---|
| 35 | J2C credential security — how passwords are stored in `security.xml`, `PropFilePasswordEncoder`, custom password encryption, least privilege DB accounts, audit tables | Lab 5.1 — Encode passwords and audit for plaintext credentials |
| 36 | **Zero-downtime password rotation** — runbook for Oracle and PostgreSQL service accounts, pool purge after rotation | Lab 5.2 — Rotate a datasource password with no outage |
| 37 | **SSL/TLS to the database** — KeyStores and TrustStores, Oracle TCPS, PostgreSQL `sslmode`, WebSphere SSL config, certificate-expiry outage playbook | Lab 5.3 — Enable and test encrypted DB connections |
| 38 | **Advanced authentication** — Oracle Wallet, Oracle proxy authentication and client identifier (end-user identity → DB audit), PostgreSQL `SET ROLE` and session context, Kerberos / LDAP service accounts; plaintext-password audit scenario | Lab 5.4 — Propagate end-user identity to the DB for auditing |

**Practical Outcomes**

- Remove plaintext credentials from configuration.
- Rotate passwords without downtime.
- Encrypt database traffic and manage certificate expiry.
- Explain trade-offs between Wallet, Kerberos and alias-based authentication.
- Pass end-user identity to the database for audit.

**Final Deliverable:** JDBC security standard and password-rotation runbook.

---

# 8. Level 6 — Production Operations and Automation

**Objective:** Run JDBC across clusters, applications and teams — with automation and clean incident handling.

**Theory Progress: 0/8**

| Lesson | Theory Topic | Practical Lab |
|---|---|---|
| 39 | Cluster-wide JDBC Configuration | Lab 6.1 — Configure and validate JDBC across cluster members |
| 40 | Multiple Applications and Multiple DataSources (scope strategy, naming standards, multi-DataSource load-balancing overview) | Lab 6.2 — Configure resources for multiple applications |
| 41 | JDBC Production Troubleshooting — error drill: `DSRA0010E`, `DSRA0040E`, `DSRA0174E`, `DSRA0302E`, `ORA-12505`, `ORA-28000`, `ORA-04031`, PostgreSQL `53300`, `FATAL: password authentication failed` | Lab 6.3 — Troubleshoot real production JDBC incidents |
| 42 | JDBC Automation Using wsadmin (Jython) — CRUD for providers, datasources, aliases; `AdminControl.testConnection()` | Lab 6.4 — Automate JDBC configuration with wsadmin |
| 43 | Advanced wsadmin — bulk password rotation across 100 DataSources, `extractConfigProperties`, pool health-check script | Lab 6.5 — Build bulk-rotation and pool-health scripts |
| 44 | JDBC Automation Using Ansible | Lab 6.6 — Automate JDBC configuration with Ansible |
| 45 | Production Incident Management — war-room flow, RCA template, **IBM Support PMR process** (MustGather, log collection, L2/L3 escalation) | Lab 6.7 — Run a simulated outage and write the RCA + PMR |
| 46 | Change and Configuration Management — CR process and backout plan, config preservation, golden config / config-drift detection, maintenance windows and quiesce, capacity-planning method (cell-wide) | Lab 6.8 — Build a change plan with backout and a drift report |

**Practical Outcomes**

- Configure and validate cluster-wide resources.
- Automate with wsadmin and Ansible.
- Write incident reports, RCA and PMR packages.
- Control change safely with backout plans and drift detection.

**Final Deliverable:** JDBC automation framework, troubleshooting guide and production operations runbook.

---

# 9. Level 7 — Lead-Level Specialization and Interview

**Objective:** Cover the architecture-level topics expected from a 10-year lead and prepare for interviews.

**Theory Progress: 0/6**

| Lesson | Theory Topic | Practical Lab |
|---|---|---|
| 47 | Liberty vs Traditional WAS datasources — `server.xml` `<dataSource>`, `<jdbcDriver>`, `<library>`, migration differences | Lab 7.1 — Build the same Oracle datasource on Liberty and Traditional |
| 48 | JPA / Hibernate on WebSphere — provider, JPA DataSource vs JDBC DataSource, 2nd-level cache pitfalls | Lab 7.2 — Run a JPA app against the JNDI datasource |
| 49 | JCA Resource Adapters — RAR deployment, connection factories (generic, database-adjacent) | Lab 7.3 — Deploy a sample RAR and configure a connection factory |
| 50 | Database-backed persistence — HTTP session persistence in DB, messaging engine store on DB (outage and recovery) | Lab 7.4 — Enable DB session persistence and survive a DB outage |
| 51 | Real-time Banking JDBC Scenarios — 5 outage war stories with metrics, each with RCA and PMR version | Lab 7.5 — Execute complete banking JDBC scenarios |
| 52 | Senior-Level Interview — 20 expert Q&A, 20 scenario rapid-fire, 20 troubleshooting rapid-fire, 10-year-bar questions (capacity, PMRs, config drift, driver upgrades), full mock interview, behavioral / leadership and architecture questions | Lab 7.6 — Complete senior-level practical assessment and mock interview |

**Final Deliverable:** Internet Banking JDBC architecture document, runbooks and mock-interview scorecard.

---

# 10. Final Mega Project — DigiStack Bank JDBC Administration

**Objective:** Combine all lessons and labs into one real-world banking simulation. This is the final practical examination.

## 10.1 Project Environment

| Component | Configuration |
|---|---|
| Application Server | IBM WebSphere ND 9.0.5.28 |
| Java | Java 8 |
| Operating System | RHEL / Rocky Linux 8.x |
| Application | DigiStack Bank |
| Primary Database | PostgreSQL 13 |
| Secondary Database | Oracle |
| Web Server | IBM HTTP Server |
| Middleware Automation | Ansible |
| Configuration Automation | wsadmin |
| Infrastructure | VMware Workstation Lab |

## 10.2 Target Architecture

```text
                    BANK CUSTOMERS
                          |
                          v
                    IHS WEB SERVER
                          |
                          v
                    WAS DMGR CELL
                          |
                 +--------+--------+
                 |                 |
                 v                 v
             APP NODE 1        APP NODE 2
                 |                 |
             +---+---+         +---+---+
             |       |         |       |
            JVM1    JVM2      JVM3    JVM4
             |       |         |       |
             +-------+---------+-------+
                          |
              App -> WAS -> Pool -> Driver
                          |
                 +--------+--------+
                 |                 |
                 v                 v
             POSTGRESQL          ORACLE
             DIGISTACK DB        CBS DB
```

**Note:** This is a logical target architecture. The actual number of nodes and JVMs will be adjusted to the available lab infrastructure. Redraw the diagram at the end of every level.

## 10.3 DigiStack Bank Application Modules

| Application Module | JDBC Requirement |
|---|---|
| Login | User authentication data |
| Customer Dashboard | Customer and account information |
| Account Inquiry | Account balance and account details |
| Fund Transfer | Transaction and transfer records |
| Beneficiary Management | Beneficiary records |
| Transaction History | Transaction history |
| CBS Integration | External core banking database connectivity |

Not every module requires a separate DataSource. The final DataSource design follows the application architecture and database ownership requirements.

## 10.4 Mega Project Phases

| Phase | Project Activity |
|---|---|
| MP01 | Infrastructure and database readiness |
| MP02 | JDBC Driver and Provider configuration |
| MP03 | DataSource, JNDI and J2C configuration |
| MP04 | Connection pool configuration and tuning |
| MP05 | DigiStack Bank application integration |
| MP06 | Cluster-wide JDBC configuration and testing |
| MP07 | Database failure, failover and connection pool simulations |
| MP08 | XA, transaction recovery and driver upgrade exercises |
| MP09 | Security hardening: SSL/TLS, password rotation, identity propagation |
| MP10 | JDBC automation using wsadmin and Ansible |
| MP11 | Production monitoring, troubleshooting, RCA and PMR |
| MP12 | Final production-readiness assessment |

## 10.5 Final Production Failure Scenarios

| Scenario | What You Must Investigate |
|---|---|
| DataSource Test Connection fails | Driver, URL, credentials, network and database |
| Application gets `NameNotFoundException` | JNDI and resource mapping |
| One JVM works, another fails | Node-level driver, configuration and connectivity |
| Connection pool reaches maximum | Pool usage, query duration and connection release |
| Database restarts | Stale connections and recovery |
| PostgreSQL primary / Oracle RAC node fails | Failover behavior, stale-connection storm, retry settings |
| Application reports JDBC timeout | Pool waiting, database response and timeout settings |
| `ORA-01000` / too many cursors | Statement cache × pool × datasource math |
| Driver upgrade breaks application | Driver compatibility and configuration |
| Fund Transfer fails | Application, JDBC and transaction behavior |
| In-doubt XA transaction after crash | Transaction logs, prepared transactions, recovery |
| Database certificate expires | SSL/TLS trust, keystore and truststore |
| Password rotation causes errors | Alias update, pool purge, rollout order |
| Cluster member cannot connect | Cluster configuration and node-specific issues |
| Application is slow | Pool statistics, SQL performance and database health |

## 10.6 Final Project Deliverables

- [ ] JDBC architecture diagram.
- [ ] JDBC Provider and DataSource inventory.
- [ ] JNDI mapping document.
- [ ] J2C alias inventory (without passwords).
- [ ] Connection pool configuration sheet and sizing worksheet.
- [ ] Cluster validation report.
- [ ] Security standard and password-rotation runbook.
- [ ] JDBC troubleshooting runbook.
- [ ] Driver upgrade and rollback procedure.
- [ ] wsadmin automation scripts (including pool health check and bulk rotation).
- [ ] Ansible automation playbooks.
- [ ] Production incident reports (RCA + PMR versions).
- [ ] Final practical assessment report.

---

# 11. Standard Practical Lab Format

Every practical lab follows this structure:

1. What are we doing?
2. Why are we doing it?
3. Explain the architecture and request flow.
4. Pre-checks — WebSphere, Linux, database and network.
5. Step-by-step configuration.
6. Admin Console instructions.
7. wsadmin equivalent (every configuration topic: Console **and** wsadmin).
8. Linux commands.
9. Expected output.
10. Validation and testing.
11. Controlled failure simulation (every HA topic: practice the failover drill, not just theory).
12. Troubleshooting and root cause analysis.
13. Production impact and recovery.
14. Interview questions.
15. Lab completion checklist.

---

# 12. Course Progress Tracker

## Theory Progress

| Level | Completed | Total |
|---|---:|---:|
| Level 0 — DB Foundations (parallel) | 0 | 22 |
| Level 1 — Fundamentals | 7 | 7 |
| Level 2 — Configuration | 7 | 7 |
| Level 3 — Connection Pool | 0 | 10 |
| Level 4 — Transactions, HA, Production | 0 | 10 |
| Level 5 — Security | 0 | 4 |
| Level 6 — Operations and Automation | 0 | 8 |
| Level 7 — Lead and Interview | 0 | 6 |
| **Core Total (Levels 1–7)** | **14** | **52** |

## Practical Lab Progress

| Level | Labs Planned | Completed |
|---|---:|---:|
| Level 0 | 22 | 0 |
| Level 1 | 7 | 0 recorded |
| Level 2 | 7 | 0 recorded |
| Level 3 | 10 | 0 |
| Level 4 | 10 | 0 |
| Level 5 | 4 | 0 |
| Level 6 | 8 | 0 |
| Level 7 | 6 | 0 |
| **Total** | **74** | **0 recorded** |

*Lab progress is not yet recorded in this tracker. It does not mean no practice has ever been performed.*

---

# 13. Fixed Course Teaching Rules

1. Complete the theory lesson before starting its practical lab.
2. Teach from absolute beginner level.
3. Use simple and understandable English.
4. Explain one concept at a time.
5. Explain WHY, HOW and WHAT happens behind the scenes.
6. Use DigiStack Bank real-time banking examples.
7. Include **Oracle and PostgreSQL** wherever applicable (no other databases).
8. Include WebSphere Admin Console steps **and** wsadmin for every configuration topic.
9. Include Linux commands and expected outputs.
10. Include safe production-style failure simulations; practice failover drills, not just theory.
11. Explain troubleshooting and root cause analysis.
12. For every outage story, also write the PMR / MustGather + RCA template version.
13. Answer scenarios aloud, interview style.
14. Module tests are mandatory — retention drops without them.
15. Do not skip lessons; do not change the lesson order.
16. Do not repeat completed lessons unless revision is requested.
17. If a day is missed, shift the plan by one day and use a buffer week.

---

# 14. Toolkit (From Day 1)

| Tool | Use |
|---|---|
| Oracle XE and PostgreSQL 13 | Sandbox databases |
| WAS ND 9.0.5.28 (and Liberty) | Practice cell |
| `sqlplus`, `psql` | Database clients |
| wsadmin Jython scripts folder | Build incrementally |
| Ansible playbooks folder | Build incrementally |
| RCA / Runbook / PMR checklist templates | Reuse in incident labs |
| Diagram: App → WAS → Pool → Driver → DB | Redraw after every level |

---

# 15. Final Self-Certification (Exit Criteria)

- [ ] Build any DataSource (Oracle / PostgreSQL / XA) from memory in under 30 minutes.
- [ ] Explain 2PC with the ₹50,000 transfer story.
- [ ] Answer "PostgreSQL primary fails — does WebSphere auto-recover?" with multi-host URL, purge policy and retry detail.
- [ ] Answer "Oracle RAC node fails — what happens to the pool?" with FAN/FCF detail.
- [ ] Do an `open_cursors` RCA with full math.
- [ ] Size a pool for 500 TPS and validate against DB limits.
- [ ] Write pool health-check and bulk password-rotation wsadmin scripts.
- [ ] Explain Wallet, proxy authentication and Kerberos trade-offs.
- [ ] Rotate a password with zero downtime.
- [ ] Compare Traditional vs Liberty datasource configuration.
- [ ] Write 5 personal outage war stories with metrics, RCA and PMR versions.
- [ ] Pass the full mock interview at Lead level.

---

# 16. Current Learning Position

**Completed:** Lessons 1–14.

**Next Lesson:** Lesson 15 — Connection Pool Architecture.

**Next Practical Lab:** Lab 3.1 — Trace Physical and Logical Connection Lifecycle.

**Final Goal:** Independently configure, monitor, troubleshoot, tune, secure and automate JDBC resources in a production-style IBM WebSphere banking environment, at Lead level.

---