# Apache Tomcat – Ultimate Zero to Pro Master Course
## DigiBank Production Edition

**Target Role:** Senior Tomcat Middleware Administrator (10-Year Experience Level)  
**Duration:** 90 Days  
**Daily Study:** Approximately 2 Hours  
**Modules:** 15  
**Lessons:** 90  
**Primary Platform:** Apache Tomcat 10.1  
**Java:** Java 17  
**Operating System:** RHEL 8 / Rocky Linux 8  

---

# 1. Course Goal

By the end of 90 days, the learner should be capable of independently managing an enterprise Apache Tomcat production environment in a banking organization.

The course focuses on two major objectives:

1. Crack Senior Tomcat Middleware Administrator interviews.
2. Independently manage Tomcat production infrastructure, deployments, performance, security and production incidents.

The learner should develop the practical knowledge, troubleshooting skills and decision-making ability expected from an experienced Senior Middleware Administrator.

# 2. DigiBank Production Story

Throughout the entire course, we will follow one continuous banking production story.

The learner joins DigiBank as a Middleware Administrator.

DigiBank operates two major applications:

- **NetBanking:** Internet banking, customer dashboards, account information and fund transfers.
- **Payments API:** UPI, card payments and money transfers.

The learner is responsible for the complete Tomcat infrastructure.

## Production Lab Topology

| Server | Role | Responsibility |
|---|---|---|
| VM1 | Apache HTTPD | Reverse proxy and load balancer |
| VM2 | Tomcat Node 1 | NetBanking and Payments API |
| VM3 | Tomcat Node 2 | NetBanking and Payments API |
| VM4 | Database | Accounts and transactions |

## Lab Environment

| Component | Version / Technology |
|---|---|
| Apache Tomcat | 10.1 |
| Java | 17 |
| Operating System | RHEL 8 / Rocky Linux 8 |
| Web Server | Apache HTTP Server |
| Reverse Proxy | Nginx |
| Database | PostgreSQL |
| Load Testing | Apache JMeter |
| Monitoring | JMX, Prometheus and Grafana |
| Centralized Logging | ELK Stack |
| Automation | Bash, Jython and Ansible |
| Heap Analysis | Eclipse Memory Analyzer (MAT) |

Tomcat 9.0 will also be covered for legacy administration and migration to Tomcat 10.1.

# 3. Teaching Methodology

Every lesson must follow this structure:

1. Simple real-world analogy.
2. Today's lesson objective.
3. DigiBank banking production story.
4. Why the technology or configuration is required.
5. What it is and how it works internally.
6. Complete technical explanation.
7. Architecture and request flow wherever relevant.
8. Tomcat Manager Web Application steps wherever supported.
9. Configuration-file steps wherever Manager cannot perform the task.
10. Linux command-line practical steps.
11. Jython/JMX automation wherever relevant.
12. Production troubleshooting step by step.
13. Practical VMware lab.
14. Expected output and verification.
15. Production mistakes and risks.
16. Rollback procedure.
17. Beginner interview questions.
18. Intermediate interview questions.
19. Senior-level interview questions with answers.
20. Solo Middleware Administrator checklist.

## Important Teaching Rules

- Teach in very simple English.
- Assume the learner is a beginner in each new concept.
- Explain WHY before WHAT and HOW.
- Use continuous DigiBank banking production scenarios.
- Preserve all lesson numbers and lesson titles.
- Never skip, reorder or merge lessons.
- Teach only the current lesson.
- Never automatically start the next lesson.
- Wait until the learner says **Next Lesson**.
- Avoid unnecessary repetition of previous lessons.
- Explain commands, parameters, permissions and expected outputs.
- Explain production risks and rollback procedures.
- Maintain continuity between modules using Story Handover Records.

**Important:** Tomcat Manager is not equivalent to the complete WebSphere Admin Console. Use Manager for supported application-management operations and configuration files, Linux commands and JMX for other administrative tasks. Tomcat does not provide wsadmin; Jython can interact with Java JMX interfaces using appropriate Java libraries.

---

# PHASE 1 – FOUNDATIONS AND INSTALLATION

# Module 1 – Foundations and Tomcat Architecture
**Days 1–5**

**DigiBank Story:** The learner joins DigiBank. Management decides to migrate NetBanking and Payments API to Apache Tomcat. The learner must understand the infrastructure before performing administration.

| Day | Lesson |
|---|---|
| 1 | What Is Middleware? Web Server vs Servlet Container vs Application Server |
| 2 | Apache Tomcat Fundamentals – Why Banks Use Tomcat |
| 3 | Tomcat Architecture – Catalina, Coyote, Jasper and Internal Components |
| 4 | Complete Browser-to-Tomcat Request Processing and Response Flow |
| 5 | Tomcat Components, Responsibilities and Enterprise Banking Architecture |

**Practical Focus:**
- Understand Tomcat architecture.
- Understand browser-to-server communication.
- Identify the responsibilities of each component.
- Understand how a banking application reaches Tomcat.

**Production Scenario:** DigiBank management asks you to explain how customer requests reach the NetBanking application.

---

# Module 2 – Java, Installation and Linux Administration
**Days 6–10**

**DigiBank Story:** Your manager provides Linux virtual machines and asks you to build the Tomcat environment.

| Day | Lesson |
|---|---|
| 6 | Java Fundamentals for Tomcat – JVM, JRE, JDK and JAVA_HOME |
| 7 | Tomcat Installation Prerequisites, Download and Linux Preparation |
| 8 | Tomcat 10.1 Installation and Configuration on RHEL/Rocky Linux |
| 9 | Tomcat Directory Structure, CATALINA_HOME vs CATALINA_BASE and Multiple Instances |
| 10 | Tomcat Startup, Shutdown, Restart and systemd Service Configuration |

**Practical Lab:**
- Install Java 17.
- Configure JAVA_HOME.
- Install Tomcat 10.1.
- Understand Tomcat directory structure.
- Configure CATALINA_HOME and CATALINA_BASE.
- Run two independent Tomcat instances on one machine.
- Configure systemd services.
- Verify automatic startup after reboot.

**Production Scenario:** Tomcat does not come back after a Linux server reboot.

---

# PHASE 2 – CONFIGURATION AND APPLICATION ADMINISTRATION

# Module 3 – server.xml, Connectors and Thread Management
**Days 11–16**

**DigiBank Story:** DigiBank experiences heavy customer traffic during salary day. NetBanking becomes slow because all Tomcat request threads are busy.

| Day | Lesson |
|---|---|
| 11 | Complete server.xml Architecture – Server, Service, Engine, Host and Context |
| 12 | Tomcat Connector Fundamentals – HTTP, HTTPS, Ports and Protocols |
| 13 | Connector Tuning – maxThreads, maxConnections, acceptCount and Timeouts |
| 14 | Shared Executor, Thread Pools and Virtual Hosts |
| 15 | Understanding context.xml, web.xml, catalina.properties and logging.properties |
| 16 | Production Thread Exhaustion Troubleshooting and Connector Configuration Lab |

**Practical Lab:**
- Configure HTTP connectors.
- Understand connector attributes.
- Configure thread pools.
- Configure shared executors.
- Configure virtual hosts.
- Reduce thread pool size.
- Generate traffic and observe request queuing.

**Production Scenario:** NetBanking freezes on salary day because all request threads are occupied.

---

# Module 4 – Application Deployment and Rollback
**Days 17–22**

**DigiBank Story:** The application team releases Payments API version 2. Customers start receiving HTTP 404 errors, and the old application version appears to keep running.

| Day | Lesson |
|---|---|
| 17 | Java Web Application Architecture – WAR, JAR, EAR and Exploded WAR |
| 18 | Understanding WAR Structure, WEB-INF, web.xml and Application Class Loading |
| 19 | Manual Deployment, Automatic Deployment and Tomcat Manager Deployment |
| 20 | Context Path, Context Configuration and Parallel Deployment with Versions |
| 21 | Application Startup Failure, 404 Errors and Deployment Troubleshooting |
| 22 | Production Deployment, Version Rollback and Release Validation Lab |

**Practical Lab:**
- Understand WAR file structure.
- Deploy WAR applications.
- Deploy using Tomcat Manager.
- Deploy manually.
- Understand application class loading.
- Configure context paths.
- Deploy version 2.
- Validate the application.
- Roll back to version 1.

**Production Scenario:** Payments API deployment returns 404 errors after a release.

---

# Module 5 – Logs and Production Troubleshooting
**Days 23–28**

**DigiBank Story:** During month-end processing, Tomcat logs consume the available disk space. The application starts failing.

| Day | Lesson |
|---|---|
| 23 | Tomcat Logging Architecture – catalina.out, localhost and Application Logs |
| 24 | Access Logs – Request, Response, IP Address, Status and Response Time |
| 25 | logging.properties, Log Levels, Log Rotation and Retention |
| 26 | HTTP Status Codes – 400, 401, 403, 404, 500, 502, 503 and 504 |
| 27 | Step-by-Step Production Triage – Logs, Processes, Ports, Resources and Network |
| 28 | Production Log Troubleshooting and Disk-Full Practical Lab |

**Practical Lab:**
- Analyze catalina.out.
- Analyze localhost logs.
- Configure access logs.
- Understand log levels.
- Use grep, tail, awk and sed.
- Configure log rotation.
- Investigate 404 and 500 errors.
- Diagnose startup failures.
- Troubleshoot disk exhaustion.

**Production Scenario:** Tomcat logs fill the filesystem during month-end processing.

---

# PHASE 3 – DATABASE AND SECURITY CONNECTIVITY

# Module 6 – Database Connections and JNDI DataSource
**Days 29–33**

**DigiBank Story:** Payments API stops processing transactions because database connections are exhausted by leaked connections.

| Day | Lesson |
|---|---|
| 29 | JDBC Fundamentals and Tomcat Database Connection Architecture |
| 30 | JNDI DataSource, context.xml and Database Driver Placement |
| 31 | JDBC Connection Pool Configuration and Sizing |
| 32 | Connection Validation, Abandoned Connections, Leak Detection and Password Protection |
| 33 | Database Pool Exhaustion Troubleshooting and Practical Leak Investigation |

**Practical Lab:**
- Understand JDBC.
- Understand JNDI.
- Configure DataSource.
- Place database drivers correctly.
- Configure JDBC connection pools.
- Configure validation queries.
- Understand connection leaks.
- Investigate pool exhaustion.
- Protect database credentials.

**Production Scenario:** Payments API stops because database connections are not released.

---

# Module 7 – SSL/TLS and Certificate Management
**Days 34–39**

**DigiBank Story:** An expired SSL certificate breaks communication between the payment gateway and DigiBank.

| Day | Lesson |
|---|---|
| 34 | SSL/TLS Fundamentals, HTTPS and Banking Security Requirements |
| 35 | Keystore, Truststore, JKS, PKCS12, PEM and Certificate Requests |
| 36 | Tomcat HTTPS Connector Configuration |
| 37 | TLS Versions, Cipher Suites and Mutual TLS Authentication |
| 38 | Certificate Expiry, Renewal, Reloading and SSL Handshake Troubleshooting |
| 39 | Production Certificate Management and Expiry Monitoring Lab |

**Practical Lab:**
- Understand SSL/TLS.
- Generate keystores.
- Understand truststores.
- Generate certificate requests.
- Configure HTTPS.
- Configure TLS protocols and cipher suites.
- Configure mutual TLS.
- Renew certificates.
- Verify certificate reload behavior.
- Automate expiry checking.

**Production Scenario:** Payment gateway communication fails because of an expired certificate.

---

# PHASE 4 – ENTERPRISE WEB TIER AND HIGH AVAILABILITY

# Module 8 – Reverse Proxy and Web Tier Integration
**Days 40–45**

**DigiBank Story:** Customers receive HTTP 502, 503 and 504 errors when accessing NetBanking.

| Day | Lesson |
|---|---|
| 40 | Reverse Proxy Architecture – Why Apache HTTPD or Nginx Sits Before Tomcat |
| 41 | Apache HTTPD to Tomcat Integration Using mod_proxy_http |
| 42 | Apache HTTPD Integration Using mod_jk and Understanding AJP |
| 43 | Nginx Reverse Proxy Integration with Tomcat |
| 44 | Forwarded Headers, Client IP Preservation, Health Checks and AJP Security |
| 45 | Production 502, 503 and 504 Troubleshooting and Web Tier Lab |

**Practical Lab:**
- Install Apache HTTPD.
- Configure reverse proxy.
- Integrate HTTPD with Tomcat.
- Understand mod_proxy_http.
- Understand mod_jk.
- Understand AJP.
- Configure Nginx reverse proxy.
- Configure forwarded headers.
- Preserve client IP.
- Troubleshoot gateway errors.

**Production Scenario:** DigiBank customers cannot access NetBanking because of web-tier routing failures.

---

# Module 9 – Load Balancing, Clustering and Session Management
**Days 46–52**

**DigiBank Story:** A customer starts a fund transfer on Tomcat Node 1. Node 1 fails, and the customer gets logged out.

| Day | Lesson |
|---|---|
| 46 | Load Balancing Architecture and Traffic Distribution Between Tomcat Nodes |
| 47 | Sticky Sessions, Session Affinity and jvmRoute |
| 48 | Tomcat Clustering Architecture – Membership and Node Communication |
| 49 | Session Replication Using DeltaManager |
| 50 | BackupManager, External Session Stores and Session Replication Limitations |
| 51 | Node Failure, Session Failover and Application Transaction Safety |
| 52 | Two-Node Tomcat Clustering, Load Balancing and Failover Practical Lab |

**Practical Lab:**
- Configure two Tomcat nodes.
- Configure load balancing.
- Understand sticky sessions.
- Understand jvmRoute.
- Configure cluster membership.
- Configure DeltaManager.
- Understand BackupManager.
- Understand external session stores.
- Simulate node failure.
- Validate session behavior after failover.

**Production Scenario:** Customers lose their login sessions when one Tomcat node fails during fund transfers.

---

# PHASE 5 – JVM AND PERFORMANCE TUNING

# Module 10 – JVM and Performance Tuning
**Days 53–60**

**DigiBank Story:** Repeated Payments API deployments cause memory pressure. Customers experience slow responses and application failures.

| Day | Lesson |
|---|---|
| 53 | JVM Architecture – Heap, Stack, Metaspace and Native Memory |
| 54 | Heap Memory Configuration – Xms, Xmx and Object Lifecycle |
| 55 | Young Generation, Old Generation and Garbage Collection Algorithms |
| 56 | GC Logs, Garbage Collection Analysis and Performance Interpretation |
| 57 | Thread Dumps – Collection, Analysis, Deadlocks and Blocked Threads |
| 58 | Heap Dumps – Collection and Analysis Using Eclipse MAT |
| 59 | High CPU, Memory Leak, Metaspace and OutOfMemoryError Troubleshooting |
| 60 | Tomcat JMX Monitoring, JMeter Load Testing and End-to-End Performance Tuning |

**Practical Lab:**
- Understand JVM architecture.
- Configure heap.
- Understand Metaspace.
- Understand garbage collection.
- Enable GC logging.
- Analyze GC logs.
- Collect thread dumps.
- Analyze deadlocks.
- Collect heap dumps.
- Analyze memory leaks using Eclipse MAT.
- Investigate high CPU.
- Investigate OutOfMemoryError.
- Monitor using JMX.
- Load test using JMeter.
- Perform end-to-end performance tuning.

**Production Scenario:** Payments API experiences memory leaks, high CPU and slow responses.

---

# PHASE 6 – SECURITY AND OPERATIONS

# Module 11 – Tomcat Security Hardening
**Days 61–65**

**DigiBank Story:** A security audit discovers an exposed Tomcat Manager application with weak credentials.

| Day | Lesson |
|---|---|
| 61 | Tomcat Security Architecture and Production Security Baseline |
| 62 | Removing Default Applications, Manager and Host Manager Security |
| 63 | Linux Least-Privilege Service Accounts, File Permissions and Process Security |
| 64 | Tomcat Realms, Authentication, LDAP Integration and Account Lockout |
| 65 | Security Headers, Server Information Hiding, CVE Analysis and Security Hardening Lab |

**Practical Lab:**
- Remove unnecessary default applications.
- Secure Tomcat Manager.
- Secure Host Manager.
- Configure least-privilege accounts.
- Configure file permissions.
- Understand Tomcat Realms.
- Integrate LDAP.
- Configure account lockout where supported.
- Configure security headers.
- Understand vulnerability management.
- Harden a default installation.

**Production Scenario:** DigiBank security audit discovers an exposed Manager application.

---

# Module 12 – Monitoring, Operations and Automation
**Days 66–72**

**DigiBank Story:** Management wants proactive monitoring instead of waiting for customers to report application problems.

| Day | Lesson |
|---|---|
| 66 | Tomcat Monitoring Architecture – What a Senior Administrator Must Monitor |
| 67 | JMX Monitoring, JVM Metrics, Thread Pool and JDBC Pool Monitoring |
| 68 | Prometheus and Grafana Integration, Dashboards and Alerting |
| 69 | Centralized Logging with ELK Stack and Production Log Correlation |
| 70 | Linux Operations – Processes, Ports, File Descriptors, Disk and Memory |
| 71 | Tomcat Administration Automation Using Bash and Jython Through JMX |
| 72 | Ansible Automation, Configuration Management and Automated Health Checks |

**Practical Lab:**
- Understand monitoring architecture.
- Configure JMX monitoring.
- Monitor JVM metrics.
- Monitor thread pools.
- Monitor database pools.
- Integrate Prometheus.
- Build Grafana dashboards.
- Configure alerts.
- Integrate ELK.
- Automate health checks.
- Write Bash scripts.
- Use Jython with JMX.
- Automate using Ansible.

**Production Scenario:** Management wants immediate visibility into Tomcat health and application performance.

---

# PHASE 7 – PATCHING, MIGRATION AND SENIOR OPERATIONS

# Module 13 – Patching, Backup, Upgrade and Migration
**Days 73–77**

**DigiBank Story:** An urgent security patch must be installed during business hours without interrupting NetBanking.

| Day | Lesson |
|---|---|
| 73 | Tomcat Backup and Restore – Configuration, Applications and Recovery |
| 74 | Tomcat Patching, Security Updates and CVE Remediation |
| 75 | Zero-Downtime Patching and Rolling Maintenance of Two Tomcat Nodes |
| 76 | Java 17 Upgrade Planning, Compatibility and Rollback |
| 77 | Tomcat 9.0 to 10.1 Migration – javax to jakarta, Compatibility and Migration Testing |

**Practical Lab:**
- Back up Tomcat.
- Restore Tomcat.
- Apply security patches.
- Understand CVEs.
- Perform rolling maintenance.
- Patch Node 1.
- Patch Node 2.
- Upgrade Java.
- Understand compatibility.
- Migrate Tomcat 9 applications to Tomcat 10.1.
- Understand javax to jakarta migration.
- Perform rollback.

**Production Scenario:** DigiBank must apply an urgent security patch without downtime.

**Migration Note:** Tomcat 9.0 support is scheduled to end on 31 March 2027. Tomcat 10.1 is the primary learning platform. Migration must include application compatibility assessment, especially javax to jakarta changes.

---

# Module 14 – Production Architecture and Incident Management
**Days 78–83**

**DigiBank Story:** A major production outage occurs. You are responsible for leading the investigation and preparing the root cause report.

| Day | Lesson |
|---|---|
| 78 | Production Incident Management – P1, P2, Escalation and Communication |
| 79 | Change Management, Problem Management and Root Cause Analysis |
| 80 | Tomcat Production Architecture Design – High Availability and Capacity Planning |
| 81 | Disaster Recovery, Backup Strategy, RTO, RPO and Recovery Testing |
| 82 | Production Runbooks, SOPs, Maintenance Windows and Operational Handover |
| 83 | Complete End-to-End Banking Incident Investigation and RCA Preparation |

**Practical Lab:**
- Handle P1/P2 incidents.
- Understand incident lifecycle.
- Perform root cause analysis.
- Design production architecture.
- Perform capacity planning.
- Understand high availability.
- Prepare disaster recovery procedures.
- Understand RTO and RPO.
- Create runbooks.
- Prepare RCA reports.
- Conduct a complete incident simulation.

**Production Scenario:** DigiBank experiences a major payment application outage, and you must lead the response independently.

---

# PHASE 8 – CAPSTONE AND SENIOR INTERVIEW PREPARATION

# Module 15 – Senior Administrator Capstone and Interviews
**Days 84–90**

**DigiBank Story:** You are now the primary Tomcat Middleware Administrator. Your manager evaluates whether you can independently manage the entire banking infrastructure.

| Day | Lesson |
|---|---|
| 84 | Capstone 1 – Site Hung, CPU 100%, Too Many Open Files and Port Already in Use |
| 85 | Capstone 2 – Heap Space, Metaspace, GC and Memory Leak |
| 86 | Capstone 3 – Database Pool Exhaustion, Blocked Threads and Slow Applications |
| 87 | Capstone 4 – Deployment Failure, SSL Handshake and Suspicious Files in webapps |
| 88 | Capstone 5 – Load Balancer 503, Node Failure and Session Loss After Failover |
| 89 | Senior Tomcat Administrator Mock Interview – Architecture, Configuration, Security and Operations |
| 90 | Final Practical Examination – Independently Manage DigiBank Tomcat Production |

**Final Practical Examination:**

The learner must independently:

- Investigate a production outage.
- Diagnose JVM and application problems.
- Resolve database pool exhaustion.
- Troubleshoot load balancer failures.
- Perform a safe deployment and rollback.
- Investigate SSL problems.
- Handle node failures.
- Prepare a production RCA.
- Explain the complete architecture.
- Answer senior-level interview questions.

---

# 4. Mandatory Production Incident Drills

The following 12 incidents must be covered during the course.

| No. | Production Incident | Required Investigation |
|---|---|---|
| 1 | Site hung, process still running | Request flow, thread pools and dependencies |
| 2 | CPU at 100% | Linux processes, JVM threads and profiling |
| 3 | OutOfMemoryError: Java heap space | Heap, GC logs and heap dump |
| 4 | OutOfMemoryError: Metaspace | Class loading, classloader leaks and Metaspace |
| 5 | Database connection pool exhausted | JDBC pool, leaks and database |
| 6 | Too many open files | File descriptors, sockets and Linux limits |
| 7 | Port already in use | Listening processes and port conflicts |
| 8 | Deployment failed at startup | Application logs, dependencies and class loading |
| 9 | SSL handshake failure | Certificates, truststores and TLS |
| 10 | Load balancer returns 503 | Backend health, connectors and node availability |
| 11 | Sessions lost after failover | Sticky sessions and replication |
| 12 | Suspicious file found in webapps | Application integrity and security incident response |

## Required Incident Investigation Format

For every incident, explain:

1. Production symptoms.
2. Customer impact.
3. Initial checks.
4. Step-by-step investigation.
5. Linux commands.
6. Expected command outputs.
7. Root cause identification.
8. Immediate resolution.
9. Permanent fix.
10. Verification.
11. Prevention and monitoring.
12. Production communication.
13. RCA preparation.
14. Interview explanation.

---

# 5. Senior Administrator Interview Preparation

Every lesson must include questions at three levels.

## Beginner Level

- What is Tomcat?
- What is a Connector?
- What is server.xml?
- What is a WAR file?
- What is JVM heap?

## Intermediate Level

- How do you deploy a WAR?
- How do you configure a JDBC connection pool?
- How do you configure HTTPS?
- How do you troubleshoot a 404 error?
- How do you collect a thread dump?

## Senior Level

- How do you investigate Tomcat thread exhaustion?
- How do you troubleshoot a production memory leak?
- How do you perform zero-downtime patching?
- How do you design a two-node Tomcat architecture?
- How do you troubleshoot a payment application outage?
- How do you perform a complete production RCA?

The learner must understand the technical reasoning behind every answer, not memorize interview answers.

---

# 6. Solo Middleware Administrator – Final Job Readiness Checklist

## Installation and Administration

- [ ] Install Tomcat without notes.
- [ ] Configure Java and environment variables.
- [ ] Configure systemd.
- [ ] Configure multiple Tomcat instances.
- [ ] Understand server.xml and other configuration files.
- [ ] Start, stop and restart Tomcat safely.

## Application Administration

- [ ] Deploy WAR applications.
- [ ] Perform application validation.
- [ ] Troubleshoot deployment failures.
- [ ] Perform application rollback.
- [ ] Understand parallel deployment.

## Production Infrastructure

- [ ] Integrate Apache HTTPD with Tomcat.
- [ ] Configure Nginx reverse proxy.
- [ ] Configure load balancing.
- [ ] Configure sticky sessions.
- [ ] Configure clustering and session replication.
- [ ] Troubleshoot node failures.

## Database and Security

- [ ] Configure JNDI DataSource.
- [ ] Troubleshoot JDBC connection pools.
- [ ] Investigate connection leaks.
- [ ] Configure SSL/TLS.
- [ ] Renew certificates.
- [ ] Configure mutual TLS.
- [ ] Harden Tomcat security.

## Performance and Troubleshooting

- [ ] Monitor JVM memory.
- [ ] Analyze GC logs.
- [ ] Collect and analyze thread dumps.
- [ ] Collect and analyze heap dumps.
- [ ] Troubleshoot CPU problems.
- [ ] Troubleshoot memory leaks.
- [ ] Troubleshoot blocked threads.
- [ ] Perform load testing.

## Senior Operations

- [ ] Configure monitoring and alerting.
- [ ] Automate administration tasks.
- [ ] Perform backups and restores.
- [ ] Perform rolling patches.
- [ ] Migrate Tomcat 9 to 10.1.
- [ ] Prepare production runbooks.
- [ ] Lead a production incident.
- [ ] Prepare RCA reports.

## Interview Readiness

- [ ] Explain Tomcat architecture.
- [ ] Explain complete request processing.
- [ ] Explain deployment and rollback.
- [ ] Explain JVM performance tuning.
- [ ] Explain clustering and failover.
- [ ] Explain SSL/TLS.
- [ ] Answer senior-level production troubleshooting questions.
- [ ] Complete all 12 production incident drills.
- [ ] Independently manage the DigiBank lab.

---

# 7. Module-to-Module Story Continuity

Each module must end with a detailed Story Handover Record.

The record must include:

- DigiBank production architecture.
- Server names and responsibilities.
- Installed versions.
- Applications and their status.
- Configurations completed.
- Practical labs completed.
- Production incidents encountered.
- Root causes identified.
- Fixes implemented.
- Pending tasks.
- Knowledge covered.
- Exact next module and starting lesson.

When starting the next module in a new chat, the learner must paste the previous module's actual Story Handover Record.

The new module must continue the same story without restarting DigiBank from zero.

---

# 8. Final Course Outcome

By Day 90, the learner should be capable of taking ownership of the DigiBank Tomcat environment.

The final target is not simply to know Tomcat commands.

The target is to think, troubleshoot, configure, deploy, monitor, tune and make production decisions like a Senior Tomcat Middleware Administrator.

**One continuous DigiBank story.  
15 modules.  
90 lessons.  
Real production scenarios.  
Independent administration.**

**END OF MASTER COURSE SYLLABUS**
