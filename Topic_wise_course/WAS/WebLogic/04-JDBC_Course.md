
# WebSphere JDBC Zero-to-Pro Master Course

**Complete Syllabus: Theory + Practical Labs + Final Mega Project**

| Course Detail | Information |
|---|---|
| Platform | IBM WebSphere Application Server ND 9.0.5.28 |
| Java | Java 8 |
| Operating System | RHEL / Rocky Linux 8.x |
| Databases | PostgreSQL 13 and Oracle |
| Application | DigiStack Bank |
| Automation | wsadmin and Ansible |
| Course Levels | Beginner, Intermediate, Advanced, Expert |
| Total Theory Lessons | 38 |
| Total Practical Labs | 38 |
| Final Project | DigiStack Bank JDBC Administration |

---

# 1. Course Progress

- [x] Level 1 - JDBC Fundamentals (7/7)
- [x] Level 2 - WebSphere JDBC Configuration (7/7)
- [ ] Level 3 - Connection Pool Management (0/8)
- [ ] Level 4 - Production JDBC Administration (0/8)
- [ ] Level 5 - Senior Administrator / Production Mastery (0/8)

**Current Progress: 14/38 lessons completed (36.8%).**

**Next Lesson: Lesson 15 - Connection Pool Architecture.**

---

# 2. Level 1 - Beginner: JDBC Fundamentals

**Objective:** Understand JDBC from absolute basics.

**Theory Progress: 7/7 Completed**

| Lesson | Theory Topic | Practical Lab |
|---|---|---|
| 1 | What is JDBC? Why WebSphere needs JDBC? | Lab 1.1 - Understand application-to-database communication |
| 2 | JDBC Driver - Oracle and PostgreSQL | Lab 1.2 - Identify JDBC drivers, JAR files and driver classes |
| 3 | JDBC Provider - Oracle and PostgreSQL | Lab 1.3 - Understand JDBC Provider architecture |
| 4 | DataSource - Complete Fundamentals | Lab 1.4 - Identify DataSource properties |
| 5 | JNDI - Resource Lookup | Lab 1.5 - Understand JNDI lookup and resource mapping |
| 6 | Connection Pool - Fundamentals | Lab 1.6 - Understand connection reuse |
| 7 | Complete JDBC Architecture and Request Flow | Lab 1.7 - Trace DigiStack Bank Check Balance request |

## Level 1 - Practical Outcomes

- Explain JDBC architecture.
- Understand JDBC Driver, Provider, DataSource and JNDI.
- Explain how a banking application connects to a database.
- Understand the complete application-to-database request flow.

**Final Deliverable:** JDBC architecture diagram and explanation.

---

# 3. Level 2 - Beginner to Intermediate: WebSphere JDBC Configuration

**Objective:** Independently configure JDBC resources using the WebSphere Admin Console.

**Theory Progress: 7/7 Completed**

| Lesson | Theory Topic | Practical Lab |
|---|---|---|
| 8 | JDBC Driver Installation and Directory Structure | Lab 2.1 - Install PostgreSQL JDBC driver |
| 9 | Oracle JDBC Provider Creation | Lab 2.2 - Create Oracle JDBC Provider |
| 10 | PostgreSQL JDBC Provider Creation | Lab 2.3 - Create PostgreSQL JDBC Provider |
| 11 | Oracle and PostgreSQL DataSource Creation | Lab 2.4 - Create both DataSources |
| 12 | JNDI Configuration and Application Mapping | Lab 2.5 - Configure JNDI and resource references |
| 13 | JAAS/J2C Authentication Alias | Lab 2.6 - Create and configure authentication aliases |
| 14 | Scope Configuration and Test Connection | Lab 2.7 - Configure scope and test connections |

## Level 2 - Practical Outcomes

- Install Oracle and PostgreSQL JDBC drivers.
- Configure JDBC Providers.
- Create Oracle and PostgreSQL DataSources.
- Configure JNDI names.
- Configure J2C authentication aliases.
- Understand Cell, Node, Cluster and Server scopes.
- Test database connectivity.

**Final Deliverable:** Working Oracle and PostgreSQL JDBC configurations with validation evidence.

---

# 4. Level 3 - Intermediate: Connection Pool Management

**Objective:** Manage JDBC connection pools like a production WebSphere Administrator.

**Theory Progress: 0/8**

| Lesson | Theory Topic | Practical Lab |
|---|---|---|
| 15 | Connection Pool Architecture - Deep Practical Understanding | Lab 3.1 - Trace physical and logical connection lifecycle |
| 16 | Minimum and Maximum Connections | Lab 3.2 - Configure minimum and maximum pool size |
| 17 | Connection Timeout | Lab 3.3 - Simulate connection waiting and timeout |
| 18 | Unused Connection Timeout | Lab 3.4 - Configure idle connection timeout |
| 19 | Reap Time | Lab 3.5 - Configure and observe connection reap time |
| 20 | Unused Connection Cleanup | Lab 3.6 - Understand unused connection cleanup |
| 21 | Connection Validation and Purge Policy | Lab 3.7 - Configure validation and purge behavior |
| 22 | Connection Pool Monitoring and Performance | Lab 3.8 - Monitor JDBC pool statistics using PMI |

## Level 3 - Practical Outcomes

- Configure minimum and maximum pool sizes.
- Understand connection timeout.
- Understand unused connection timeout and reap time.
- Configure connection validation and purge policy.
- Monitor JDBC connection pool statistics.
- Identify connection pool exhaustion.
- Understand how pool settings affect Oracle and PostgreSQL.

**Final Deliverable:** Configured and monitored JDBC connection pools with documented settings.

---

# 5. Level 4 - Advanced: Production JDBC Administration

**Objective:** Handle real-world database connectivity and transaction problems.

**Theory Progress: 0/8**

| Lesson | Theory Topic | Practical Lab |
|---|---|---|
| 23 | XA vs Non-XA DataSources | Lab 4.1 - Configure and compare XA and Non-XA resources |
| 24 | Database Transactions - Commit and Rollback | Lab 4.2 - Demonstrate transaction commit and rollback |
| 25 | Transaction Recovery | Lab 4.3 - Understand and practice transaction recovery |
| 26 | Oracle and PostgreSQL JDBC Driver Upgrade | Lab 4.4 - Perform controlled JDBC driver upgrade |
| 27 | Oracle RAC, SCAN and Database Failover | Lab 4.5 - Understand and validate RAC connectivity and failover |
| 28 | JDBC Connection Leaks | Lab 4.6 - Simulate and troubleshoot connection leaks |
| 29 | Stale Connections and Database Restart | Lab 4.7 - Restart database and investigate stale connections |
| 30 | JDBC Performance Tuning | Lab 4.8 - Tune JDBC connection pool and investigate performance |

## Level 4 - Practical Outcomes

- Understand XA and Non-XA DataSources.
- Understand transaction commit and rollback.
- Understand transaction recovery.
- Perform controlled JDBC driver upgrades.
- Understand Oracle RAC and database failover.
- Troubleshoot JDBC connection leaks.
- Handle stale connections and database restarts.
- Perform JDBC performance tuning.

**Final Deliverable:** Production JDBC troubleshooting and maintenance runbook.

---

# 6. Level 5 - Expert: Senior Administrator / Production Mastery

**Objective:** Work independently as a senior WebSphere Administrator.

**Theory Progress: 0/8**

| Lesson | Theory Topic | Practical Lab |
|---|---|---|
| 31 | JDBC Production Troubleshooting | Lab 5.1 - Troubleshoot real production JDBC incidents |
| 32 | Cluster-wide JDBC Configuration | Lab 5.2 - Configure and validate JDBC across cluster members |
| 33 | Multiple Applications and Multiple DataSources | Lab 5.3 - Configure resources for multiple applications |
| 34 | JDBC Automation Using wsadmin | Lab 5.4 - Automate JDBC configuration using wsadmin |
| 35 | JDBC Automation Using Ansible | Lab 5.5 - Automate JDBC configuration using Ansible |
| 36 | Production Incident Management | Lab 5.6 - Investigate and resolve production incidents |
| 37 | Real-time Banking JDBC Scenarios | Lab 5.7 - Execute complete banking JDBC scenarios |
| 38 | Senior-Level JDBC Interview Questions | Lab 5.8 - Complete senior-level practical assessment |

## Level 5 - Practical Outcomes

- Troubleshoot production JDBC incidents.
- Configure cluster-wide JDBC resources.
- Manage multiple applications and DataSources.
- Automate JDBC using wsadmin.
- Automate JDBC using Ansible.
- Prepare incident reports and root cause analysis.
- Independently support production JDBC environments.
- Demonstrate senior-level practical and interview skills.

**Final Deliverable:** JDBC automation framework, troubleshooting guide and production operations runbook.

---

# 7. Final Mega Project - DigiStack Bank JDBC Administration

**Objective:** Combine all 38 lessons and practical labs into one real-world banking simulation.

This is the final practical examination of the course.

## 7.1 Project Environment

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

## 7.2 Target Architecture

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
                    JDBC RESOURCES
                          |
                 +--------+--------+
                 |                 |
                 v                 v
             POSTGRESQL          ORACLE
             DIGISTACK DB        CBS DB
```

**Note:** This is a logical target architecture. The actual number of nodes and JVMs will be adjusted to the available lab infrastructure.

## 7.3 DigiStack Bank Application Modules

| Application Module | JDBC Requirement |
|---|---|
| Login | User authentication data |
| Customer Dashboard | Customer and account information |
| Account Inquiry | Account balance and account details |
| Fund Transfer | Transaction and transfer records |
| Beneficiary Management | Beneficiary records |
| Transaction History | Transaction history |
| CBS Integration | External core banking database connectivity |

Not every module requires a separate DataSource. The final DataSource design will follow the application architecture and database ownership requirements.

## 7.4 Mega Project Phases

| Phase | Project Activity |
|---|---|
| MP01 | Infrastructure and database readiness |
| MP02 | JDBC Driver and Provider configuration |
| MP03 | DataSource, JNDI and J2C configuration |
| MP04 | Connection pool configuration and tuning |
| MP05 | DigiStack Bank application integration |
| MP06 | Cluster-wide JDBC configuration and testing |
| MP07 | Database failure and connection pool simulations |
| MP08 | XA, transaction recovery and driver upgrade exercises |
| MP09 | JDBC automation using wsadmin and Ansible |
| MP10 | Production monitoring, troubleshooting and RCA |
| MP11 | Final production-readiness assessment |

## 7.5 Final Production Failure Scenarios

| Scenario | What You Must Investigate |
|---|---|
| DataSource Test Connection fails | Driver, URL, credentials, network and database |
| Application gets NameNotFoundException | JNDI and resource mapping |
| One JVM works, another fails | Node-level driver, configuration and connectivity |
| Connection pool reaches maximum | Pool usage, query duration and connection release |
| Database restarts | Stale connections and recovery |
| Application reports JDBC timeout | Pool waiting, database response and timeout settings |
| Driver upgrade breaks application | Driver compatibility and configuration |
| Fund Transfer fails | Application, JDBC and transaction behavior |
| Cluster member cannot connect | Cluster configuration and node-specific issues |
| Application is slow | Pool statistics, SQL performance and database health |

## 7.6 Final Project Deliverables

- [ ] JDBC architecture diagram.
- [ ] JDBC Provider and DataSource inventory.
- [ ] JNDI mapping document.
- [ ] J2C alias inventory (without passwords).
- [ ] Connection pool configuration sheet.
- [ ] Cluster validation report.
- [ ] JDBC troubleshooting runbook.
- [ ] Driver upgrade and rollback procedure.
- [ ] wsadmin automation scripts.
- [ ] Ansible automation playbooks.
- [ ] Production incident reports.
- [ ] Final practical assessment report.

---

# 8. Standard Practical Lab Format

Every practical lab will follow this structure:

1. What are we doing?
2. Why are we doing it?
3. Explain the architecture and request flow.
4. Pre-checks - WebSphere, Linux, database and network.
5. Step-by-step configuration.
6. Admin Console instructions.
7. Linux commands.
8. Expected output.
9. Validation and testing.
10. Controlled failure simulation.
11. Troubleshooting and root cause analysis.
12. Production impact and recovery.
13. Interview questions.
14. Lab completion checklist.

---

# 9. Course Progress Tracker

## Theory Progress

| Level | Completed | Total |
|---|---:|---:|
| Level 1 - Fundamentals | 7 | 7 |
| Level 2 - Configuration | 7 | 7 |
| Level 3 - Connection Pool | 0 | 8 |
| Level 4 - Production | 0 | 8 |
| Level 5 - Expert | 0 | 8 |
| **Total** | **14** | **38** |

## Practical Lab Progress

| Level | Labs Planned | Completed |
|---|---:|---:|
| Level 1 | 7 | 0 recorded |
| Level 2 | 7 | 0 recorded |
| Level 3 | 8 | 0 |
| Level 4 | 8 | 0 |
| Level 5 | 8 | 0 |
| **Total** | **38** | **0 recorded** |

*Lab progress is not yet recorded in this course tracker. It does not mean no practice has ever been performed.*

---

# 10. Fixed Course Teaching Rules

1. Complete the theory lesson before starting its practical lab.
2. Teach from absolute beginner level.
3. Use simple and understandable English.
4. Explain one concept at a time.
5. Explain WHY, HOW and WHAT happens behind the scenes.
6. Use DigiStack Bank real-time banking examples.
7. Include Oracle and PostgreSQL wherever applicable.
8. Include WebSphere Admin Console steps.
9. Include Linux commands and expected outputs.
10. Include safe production-style failure simulations.
11. Explain troubleshooting and root cause analysis.
12. Include senior-level interview questions.
13. Do not skip lessons.
14. Do not change the original 38-lesson order.
15. Do not repeat already completed lessons unless revision is requested.

---

# 11. Current Learning Position

**Completed:** Lessons 1–14.

**Next Lesson:** Lesson 15 - Connection Pool Architecture - Deep Practical Understanding.

**Next Practical Lab:** Lab 3.1 - Trace Physical and Logical Connection Lifecycle.

**Final Goal:** Become capable of independently configuring, monitoring, troubleshooting, tuning and automating JDBC resources in a production-style IBM WebSphere banking environment.

---

**END OF MASTER SYLLABUS**
