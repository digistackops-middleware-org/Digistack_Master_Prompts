# IBM WebSphere IHS – Independent Zero-to-Pro Master Course

## New Consolidated Master Syllabus (IHS Only)

---

## 📌 Project: DigiStack Bank – Enterprise Web Infrastructure

| Item | Detail |
|---|---|
| Platform | IBM HTTP Server 9.0.5 + WebSphere ND 9.0.5.28 |
| OS | RHEL 8 / Rocky Linux 8 |
| Training Target | Senior IBM WebSphere IHS Administrator – 10 years experience level |

---

## 1. Final Course Structure

**60-lesson IHS-only course, organized into 13 phases.**

This combines:
- All 50 lessons from the original IHS course
- Additional IHS administration and configuration depth from the 78-day merged course
- Detailed `httpd.conf` configuration
- Plug-in architecture and `plugin-cfg.xml`
- Clone ID and session affinity from the IHS routing perspective
- SSL, security, performance, rewrite rules and high availability
- Production troubleshooting, automation and senior-level interviews

> ✅ The same concept is **never taught twice**.

---

## 2. Complete Phase-Wise Syllabus

### Phase 1 – Web and Network Fundamentals
**Lessons 1–3 | Beginner**

| Lesson | Topic |
|---|---|
| 1 | What is a Server? Web Server vs Application Server vs Database Server |
| 2 | HTTP, HTTPS, DNS, IP Addresses and Ports |
| 3 | HTTP Status Codes, Browser Developer Tools and `curl -v` |

**Practical work:**
- Trace a customer request
- Understand HTTP response codes
- Test connectivity using `curl`, `nc`, `ss` and `nslookup`

---

### Phase 2 – IBM HTTP Server Fundamentals
**Lessons 4–7 | Beginner**

| Lesson | Topic |
|---|---|
| 4 | What is IBM HTTP Server and Why Do Banks Use It? |
| 5 | IHS vs Apache vs Nginx vs WebSphere |
| 6 | IHS Architecture, Processes, Threads and Request Processing |
| 7 | IHS Modules, Components, Binaries and Directory Structure |

**Practical work:**
- Identify IHS processes
- Understand Apache-based IHS architecture
- Identify static and dynamic requests
- Understand IHS administrator responsibilities

---

### Phase 3 – IHS Installation and Linux Administration
**Lessons 8–14 | Beginner to Intermediate**

| Lesson | Topic |
|---|---|
| 8 | IHS Installation Prerequisites |
| 9 | IBM Installation Manager and IHS Packages |
| 10 | Step-by-Step IHS Installation |
| 11 | WebSphere Plug-in Installation |
| 12 | IHS Directory Structure and Important Files |
| 13 | Linux Users, Groups, Permissions and Ownership |
| 14 | IHS Start, Stop, Restart, Graceful Restart and Port Verification |

**Practical work:**
- Install IHS 9.0.5
- Install the compatible WebSphere Plug-in
- Configure service users
- Start and stop IHS
- Serve a static DigiStack Bank welcome page
- Verify processes and listening ports

---

### Phase 4 – httpd.conf Mastery
**Lessons 15–21 | Intermediate to Advanced**

> ⭐ One of the most important phases for an IHS administrator.

| Lesson | Topic |
|---|---|
| 15 | Understanding httpd.conf Architecture and Configuration Flow |
| 16 | ServerRoot, Listen, ServerName and LoadModule |
| 17 | Line-by-Line httpd.conf Deep Dive |
| 18 | DocumentRoot, Directory, Alias and Options |
| 19 | Include, IncludeOptional and Modular Configuration |
| 20 | Timeout, KeepAlive and Connection Settings |
| 21 | Configuration Validation, Graceful Restart and Troubleshooting |

**Practical work:**
- Modify `httpd.conf`
- Understand directives and their purpose
- Configure multiple configuration files
- Identify configuration errors
- Use `apachectl -t` before applying changes

---

### Phase 5 – IHS Administration and Lifecycle Management
**Lessons 22–24 | Intermediate**

| Lesson | Topic |
|---|---|
| 22 | IHS Process Management and Lifecycle |
| 23 | IHS Service Management and Automatic Startup After Reboot |
| 24 | IHS Health Checks, Port Verification and Operational Checklist |

**Practical work:**
- Manage IHS lifecycle
- Verify process ownership
- Identify port conflicts
- Configure startup procedures
- Create a basic operational checklist

---

### Phase 6 – WebSphere Plug-in Deep Dive
**Lessons 25–31 | Intermediate to Advanced**

> 🔴 Critical senior-admin phase

| Lesson | Topic |
|---|---|
| 25 | What is WebSphere Plug-in and Why Is It Required? |
| 26 | Plug-in Architecture and Internal Request Processing |
| 27 | plugin-cfg.xml Part 1 – Config, Log and VirtualHostGroup |
| 28 | plugin-cfg.xml Part 2 – ServerCluster, Server and Transport |
| 29 | plugin-cfg.xml Part 3 – UriGroup, Route and Request Matching |
| 30 | Plug-in Load Balancing, Clone ID and Session Affinity |
| 31 | Plug-in Logging, Generation, Propagation and Troubleshooting |

**Practical work:**
- Read and understand `plugin-cfg.xml`
- Trace a banking request through the Plug-in
- Understand how a JVM is selected
- Understand clone IDs and sticky sessions
- Configure Plug-in logging
- Generate and validate Plug-in configuration

> ⚠️ **Boundary:** We study how the Plug-in maintains routing affinity. We do **not** study internal WAS session replication or DRS configuration here.

---

### Phase 7 – IHS and WebSphere ND Integration
**Lessons 32–35 | Intermediate to Advanced**

| Lesson | Topic |
|---|---|
| 32 | Web Server Definition in WebSphere DMGR |
| 33 | Managed vs Unmanaged Web Servers |
| 34 | WebSphere Plug-ins Configuration Tool (PCT) |
| 35 | IHS-DMGR Integration, Configuration Synchronization and Propagation |

**Practical work:**
- Register IHS in the existing WAS ND cell
- Configure web server properties
- Generate Plug-in configuration from DMGR
- Propagate configuration
- Validate IHS-to-WAS connectivity

---

### Phase 8 – IHS Configuration and Application Routing
**Lessons 36–40 | Advanced**

| Lesson | Topic |
|---|---|
| 36 | Virtual Hosts – Architecture and Configuration |
| 37 | Name-Based Virtual Hosts and Multiple Domains |
| 38 | Context Roots, URI Matching and Application Routing |
| 39 | Static and Dynamic Content Routing |
| 40 | Multiple Applications, Multiple Web Servers and Rewrite-Based Routing |

**Practical work:**
- Configure multiple banking domains
- Configure `www.digistackbank.com`
- Configure `login.digistackbank.com`
- Configure static and dynamic content
- Test application routing

---

### Phase 9 – IHS with WebSphere Clustering
**Lessons 41–45 | Advanced**

| Lesson | Topic |
|---|---|
| 41 | IHS Integration with WebSphere Clusters |
| 42 | Load Balancing and Workload Distribution |
| 43 | Sticky Sessions, Clone IDs and Session Affinity – Practical Deep Dive |
| 44 | JVM Failure, Plug-in Failover and Recovery |
| 45 | Cluster Member Addition, Removal and Routing Validation |

**Practical work:**
- Connect IHS to a four-JVM cluster
- Understand workload distribution
- Test session affinity
- Stop one JVM and observe routing
- Recover a failed JVM
- Analyze Plug-in routing decisions

---

### Phase 10 – SSL and HTTPS
**Lessons 46–50 | Advanced**

| Lesson | Topic |
|---|---|
| 46 | SSL/TLS Fundamentals and Handshake |
| 47 | Digital Certificates, CA, CSR and Certificate Chains |
| 48 | CMS Key Database (KDB), GSKit and iKeyman |
| 49 | IHS HTTPS Configuration and HTTP-to-HTTPS Redirection |
| 50 | Certificate Renewal, Expiry and SSL Troubleshooting |

**Practical work:**
- Create a lab certificate
- Create and manage KDB files
- Configure HTTPS
- Configure certificate trust
- Test SSL using `openssl s_client`
- Renew a certificate safely

---

### Phase 11 – IHS Security, Rewrite, HA and Performance
**Lessons 51–55 | Advanced / Expert**

| Lesson | Topic |
|---|---|
| 51 | IHS Security Hardening and Server Information Protection |
| 52 | HTTP Security Headers, HTTP Methods and IP Access Restrictions |
| 53 | mod_rewrite – RewriteRule, RewriteCond and Redirects |
| 54 | IHS High Availability – F5/Load Balancer, Dual IHS and DC/DR |
| 55 | Performance Tuning – MPM, Threads, KeepAlive, Compression and Timeouts |

**Practical work:**
- Disable unnecessary HTTP methods
- Configure security headers
- Force HTTPS
- Create a banking maintenance page
- Configure controlled redirects
- Understand IHS behind an F5 load balancer
- Perform performance testing

---

### Phase 12 – Production Monitoring and Troubleshooting
**Lessons 56–58 | Production Level**

| Lesson | Topic |
|---|---|
| 56 | IHS Access Logs, Error Logs, Plug-in Logs and Monitoring |
| 57 | Production Troubleshooting – HTTP 404, 500, 502, 503 and 504 |
| 58 | IHS Backup, Restore, Log Rotation, Patching and Rollback |

**Practical work:**
- Analyze production-style logs
- Trace failed banking requests
- Troubleshoot connection failures
- Identify stale Plug-in configuration
- Backup and restore IHS
- Perform controlled maintenance

---

### Phase 13 – Automation, Production Scenarios and Interviews
**Lessons 59–60 | Expert / Senior Administrator**

| Lesson | Topic |
|---|---|
| 59 | IHS Automation Using Ansible – Installation, Configuration, Health Checks, Backup and Rolling Maintenance |
| 60 | Enterprise Banking Production Scenarios, Architecture Design and Senior-Level Interview Marathon |

**Practical work:**
- Build Ansible inventory
- Automate IHS health checks
- Automate configuration backups
- Deploy configuration changes
- Collect logs automatically
- Handle IHS production incidents
- Design an enterprise IHS architecture

---

# 4. Final Big Project – DigiStack Bank Enterprise IHS Implementation

**Project Type:** Enterprise Banking Infrastructure
**Level:** Senior Production Administrator
**Status:** 🚫 NOT STARTED

## Project Objective

Build a complete enterprise banking web infrastructure using IBM HTTP Server and WebSphere ND.

## Target Architecture

```text
                    BANK CUSTOMERS
                          |
                 www.digistackbank.com
                          |
                     DNS / VIP
                          |
                LOAD BALANCER (OPTIONAL)
                          |
                ---------------------
                |                   |
              IHS01               IHS02
                |                   |
          WebSphere Plugin    WebSphere Plugin
                |                   |
                ---------------------
                          |
                    WAS ND CELL
                          |
              -----------------------
              |                     |
            VM-1                  VM-2 / VM-3
            DMGR                 APP NODE                              4 JVM MEMBERS
                                    |
                          DIGISTACKBANK CLUSTER
                                    |
                               POSTGRESQL
```

---

Note: IHS02 and the load balancer are advanced additions. We will first establish a working single-IHS architecture, then introduce frontend high availability.

## Project Implementation Stages

| Stage | Activity | Deliverable |
|---|---|---|
| P01 | Infrastructure assessment | Infrastructure inventory |
| P02 | Network and firewall planning | Network port matrix |
| P03 | IHS Linux server preparation | Ready Linux VM |
| P04 | Install IBM HTTP Server | Working IHS |
| P05 | Install WebSphere Plug-in | Plug-in installed |
| P06 | Integrate IHS with DMGR | Web Server Definition |
| P07 | Configure cluster routing | Generated `plugin-cfg.xml` |
| P08 | Configure DigiStack Bank URLs | Working application URL |
| P09 | Configure SSL/HTTPS | Secure banking website |
| P10 | Implement IHS security hardening | Security checklist |
| P11 | Implement load balancing and session affinity | Cluster routing verified |
| P12 | Configure second IHS server | IHS01 and IHS02 |
| P13 | Implement frontend high availability | Failover verified |
| P14 | Configure Ansible automation | Automated administration |
| P15 | Execute production failure simulations | Troubleshooting and recovery report |

---

# 5. Final Project – Production Failure Scenarios

The following scenarios must be completed before considering the course finished.

## Scenario 1 – IHS Server Failure

- Stop IHS01.
- Verify monitoring alerts.
- Identify the root cause.
- Recover IHS01.
- Verify customer access.
- Test frontend failover through IHS02.

## Scenario 2 – WebSphere Plug-in Failure

- Simulate an invalid Plug-in configuration in the lab.
- Identify Plug-in loading issues.
- Analyze Plug-in logs.
- Restore valid configuration.
- Verify application routing.

## Scenario 3 – JVM Failure

- Stop one WebSphere cluster member.
- Check Plug-in routing.
- Verify remaining cluster members.
- Test new requests.
- Investigate existing session behaviour.
- Recover the failed JVM.

## Scenario 4 – SSL Certificate Expiry

- Inspect certificate validity.
- Prepare a replacement certificate.
- Backup existing KDB.
- Import the replacement certificate.
- Verify certificate chain.
- Test HTTPS connectivity.

## Scenario 5 – Banking Website Performance Issue

- Generate test traffic.
- Analyze IHS access logs.
- Analyze Plug-in logs.
- Check CPU and memory.
- Investigate backend response times.
- Tune relevant settings.
- Compare results.

## Scenario 6 – Failed Configuration Deployment

- Introduce an invalid configuration in the lab.
- Run configuration validation.
- Identify the syntax problem.
- Restore the backup.
- Validate and restart safely.
- Document rollback.

## Scenario 7 – Complete IHS Server Replacement

- Prepare a new Linux VM.
- Install IHS and Plug-in.
- Restore configuration.
- Restore certificates.
- Integrate with WebSphere.
- Validate application access.
- Add the replacement server to the frontend traffic path.

---

# 6. Final Project Acceptance Checklist

The following tasks must be completed.

- [ ] Install IHS independently.
- [ ] Install WebSphere Plug-in.
- [ ] Integrate IHS with DMGR.
- [ ] Create Web Server Definition.
- [ ] Generate and propagate `plugin-cfg.xml`.
- [ ] Access DigiStackBank through IHS.
- [ ] Configure multiple banking URLs.
- [ ] Configure HTTPS.
- [ ] Manage SSL certificates.
- [ ] Harden IHS security.
- [ ] Integrate IHS with WebSphere cluster.
- [ ] Demonstrate load balancing.
- [ ] Demonstrate session affinity.
- [ ] Simulate JVM failure.
- [ ] Simulate IHS failure.
- [ ] Configure frontend high availability.
- [ ] Analyze IHS and Plug-in logs.
- [ ] Configure backup and restore.
- [ ] Automate administration using Ansible.
- [ ] Complete production troubleshooting exercises.
- [ ] Prepare production documentation.

---

# 7. Required Project Documentation

Maintain one consolidated DigiStack Bank IHS project document containing:

1. IHS Architecture Document.
2. Server and IP Inventory.
3. Network and Firewall Port Matrix.
4. IHS Installation Procedure.
5. IHS Configuration Document.
6. WebSphere Plug-in Integration Document.
7. SSL Certificate Management Procedure.
8. IHS Security Hardening Checklist.
9. IHS Troubleshooting Runbook.
10. IHS Backup and Recovery Procedure.
11. Ansible Automation Playbooks.
12. Production Implementation and Rollback Plan.

---

# 8. Course Progress Tracker

## Overall Progress

- Total lessons: 50
- Completed lessons: 2
- Remaining lessons: 48
- Current progress: 4%

## Phase Status

| Phase | Total Lessons | Completed | Status |
|---|---:|---:|---|
| Phase 1 – Fundamentals | 2 | 2 | COMPLETED |
| Phase 2 – IHS Fundamentals | 4 | 0 | NOT STARTED |
| Phase 3 – Installation | 8 | 0 | NOT STARTED |
| Phase 4 – Plug-in | 6 | 0 | NOT STARTED |
| Phase 5 – ND Integration | 5 | 0 | NOT STARTED |
| Phase 6 – Routing | 5 | 0 | NOT STARTED |
| Phase 7 – Clustering | 5 | 0 | NOT STARTED |
| Phase 8 – SSL/HTTPS | 5 | 0 | NOT STARTED |
| Phase 9 – Security/Performance | 4 | 0 | NOT STARTED |
| Phase 10 – Troubleshooting | 4 | 0 | NOT STARTED |
| Phase 11 – Automation | 2 | 0 | NOT STARTED |
| **TOTAL** | **50** | **2** | **4%** |

## Practical Lab Completion Tracking

A lesson is not considered fully complete until its theory, practical lab and assessment are completed.

| Phase | Theory | Practical Labs | Assessment |
|---|---|---|---|
| Phase 1 | COMPLETED | PENDING VERIFICATION | PENDING |
| Phase 2 | NOT STARTED | NOT STARTED | NOT STARTED |
| Phase 3 | NOT STARTED | NOT STARTED | NOT STARTED |
| Phase 4 | NOT STARTED | NOT STARTED | NOT STARTED |
| Phase 5 | NOT STARTED | NOT STARTED | NOT STARTED |
| Phase 6 | NOT STARTED | NOT STARTED | NOT STARTED |
| Phase 7 | NOT STARTED | NOT STARTED | NOT STARTED |
| Phase 8 | NOT STARTED | NOT STARTED | NOT STARTED |
| Phase 9 | NOT STARTED | NOT STARTED | NOT STARTED |
| Phase 10 | NOT STARTED | NOT STARTED | NOT STARTED |
| Phase 11 | NOT STARTED | NOT STARTED | NOT STARTED |

---

# 9. Teaching Methodology

For every lesson, follow this teaching sequence:

1. What is the concept?
2. Why do we need it?
3. How does it work behind the scenes?
4. Real-time DigiStack Bank example.
5. Architecture diagram.
6. Linux commands explained line by line.
7. Step-by-step practical lab.
8. Expected output.
9. Common production mistakes.
10. Troubleshooting scenarios.
11. Senior-level interview questions.
12. Knowledge assessment.
13. Update course progress.

## Important Teaching Rules

- Start from absolute beginner level.
- Use very simple English.
- Explain one concept at a time.
- Explain WHY before HOW.
- Never assume developer knowledge.
- Use real banking examples.
- Include practical Linux commands.
- Do not skip fundamentals.
- Explain production responsibilities.
- Track lessons and labs separately.
- Do not mark a lab completed until it has been verified.

---

# 10. Final Learning Target

By the end of this course and the DigiStack Bank Enterprise Project, I should be able to independently:

- Install and configure IBM HTTP Server.
- Integrate IHS with WebSphere ND.
- Manage WebSphere Plug-in.
- Configure banking application routing.
- Manage WebSphere cluster traffic.
- Configure SSL and HTTPS.
- Secure IHS.
- Perform performance tuning.
- Troubleshoot production outages.
- Manage IHS backup and recovery.
- Automate operations using Ansible.
- Handle senior-level IHS administration responsibilities.

**Final Goal: Become a confident IBM WebSphere IHS Administrator capable of independently managing real banking production infrastructure.**

---

# 11. Next Lesson

**Lesson 3 – What is IBM HTTP Server?**

Topics:

- What exactly is IBM HTTP Server?
- Why did IBM create IHS?
- Is IHS based on Apache?
- How IHS works internally.
- Why banks use IHS with WebSphere.
- Real-world banking architecture.
- Practical architecture lab.

**Current course position: Lesson 2 completed. Next: Lesson 3.**