# IBM WebSphere Troubleshooting – Zero to Pro Master Course

## Beginner to Senior Production Administrator

| Course Detail | Information |
|---|---|
| Project | DigiStack Bank |
| Course | IBM WebSphere Troubleshooting |
| Platform | IBM WebSphere Application Server ND 9.0.5.28 |
| Java | Java 8 |
| Operating System | RHEL / Rocky Linux 8.x |
| Database | PostgreSQL 13 |
| Messaging | IBM MQ 9.x |
| Web Server | IBM HTTP Server (IHS) |
| Automation | Linux Shell, wsadmin, Ansible |
| Target Level | Senior WebSphere Administrator (10-year level) |
| Learning Method | Theory + Practical Labs + Production Scenarios + Mega Project |
| Total Theory Lessons | 140 |
| Total Practical Labs | 139 |
| Mega Project Assignments | 10 |
| Production Incident Simulations | 10 |

---

# 1. Course Objective

The objective of this course is to master IBM WebSphere Application Server troubleshooting from absolute beginner level to senior production administrator level.

The student will learn how to:

1. Troubleshoot WebSphere from basics to advanced.
2. Investigate application startup and deployment failures.
3. Troubleshoot JVM CPU, memory and performance issues.
4. Analyse SystemOut.log, SystemErr.log and FFDC.
5. Investigate thread dumps, heap dumps and core dumps.
6. Troubleshoot DMGR, Node Agent and cluster failures.
7. Troubleshoot IHS and WebSphere Plugin.
8. Investigate JDBC and database connectivity problems.
9. Troubleshoot SSL, certificates and security.
10. Investigate session management problems.
11. Troubleshoot JMS, IBM MQ, REST and SOAP.
12. Investigate Linux and network-related failures.
13. Handle P1/P2 production incidents.
14. Prepare professional Root Cause Analysis (RCA).
15. Independently manage WebSphere production troubleshooting.

# 2. Teaching Methodology

Every lesson must follow this teaching structure:

1. Concept explanation in very simple English.
2. Why the concept is required.
3. How it works behind the scenes.
4. Real-time banking example.
5. DigiStack Bank application example.
6. Architecture diagram or flow diagram.
7. WebSphere Administrative Console steps.
8. Linux commands and explanations.
9. Expected command outputs.
10. Production troubleshooting procedure.
11. Common mistakes.
12. Troubleshooting scenarios.
13. Interview questions.
14. Practical lab.
15. Lab validation and assessment.
16. Revision notes.

## Teaching Rules

- Start from absolute beginner level.
- Do not assume Java developer knowledge.
- Explain one concept at a time.
- Use simple English and short sentences.
- Explain technical terms before using them.
- Explain WHY before HOW.
- Use banking examples wherever possible.
- Explain the administrator's responsibility.
- Provide exact commands and expected outputs.
- Do not skip troubleshooting steps.
- Never recommend restarting servers without investigation.
- Use safe, controlled failure simulations.
- Maintain theory, lab and assessment progress separately.

---

# 3. DigiStack Bank Lab Environment

We will use DigiStack Bank as the real-world banking simulation application.

## Infrastructure Topology

### VM-1: DMGR Server

- WebSphere ND 9.0.5.28
- Deployment Manager profile
- Administrative Console
- Central configuration management

### VM-2: Application Server Node 1

- Custom profile
- Node Agent
- JVM 1
- JVM 2

### VM-3: Application Server Node 2

- Custom profile
- Node Agent
- JVM 3
- JVM 4

### Additional Infrastructure

- IBM HTTP Server
- WebSphere Plugin
- PostgreSQL database
- IBM MQ
- DigiStack Bank EAR application
- Linux infrastructure
- Ansible controller

## Application Request Flow

```text
Bank Customers
      |
      v
Load Balancer
      |
      v
IBM HTTP Server
      |
      v
WebSphere Plugin
      |
      v
WebSphere ND Cluster
      |
      +-------------------+
      |                   |
      v                   v
   Node 1              Node 2
      |                   |
   JVM 1, 2            JVM 3, 4
      |                   |
      +---------+---------+
                |
                v
          PostgreSQL
                |
                v
             IBM MQ

DMGR manages the WebSphere cell.
```

---

# 4. Complete Course Roadmap

# PHASE 1 – Troubleshooting Fundamentals

**Level:** Beginner

**Lessons:** 1–6

**Objective:** Understand what troubleshooting means and how to investigate a production issue.

| Lesson | Topic | Practical Lab |
|---|---|---|
| 1 | What is troubleshooting? | LAB-001: Understand DigiStack Bank request flow |
| 2 | How WebSphere requests work behind the scenes | LAB-002: Trace customer login from IHS to JVM |
| 3 | How to approach a production issue | LAB-003: Investigate application URL failure |
| 4 | Symptoms vs Root Cause | LAB-004: Identify symptoms and root causes |
| 5 | Troubleshooting methodology | LAB-005: Perform structured incident investigation |
| 6 | Identify which component is failing | LAB-006: Identify IHS, JVM, application or database failure |

### Phase Assessment

Scenario:

DigiStack Bank customers cannot log in.

Investigate:

- Is IHS running?
- Is the WebSphere JVM running?
- Is the application started?
- Is the database reachable?
- Which component is failing?

**Expected result:** Identify the actual failure component without randomly restarting servers.

---

# PHASE 2 – WebSphere Logs Mastery

**Level:** Beginner to Intermediate

**Lessons:** 7–17

**Objective:** Master WebSphere log locations, log analysis and error investigation.

| Lesson | Topic | Practical Lab |
|---|---|---|
| 7 | Understanding WebSphere logs | LAB-007: Explore profile log directories |
| 8 | SystemOut.log | LAB-008: Analyse SystemOut.log |
| 9 | SystemErr.log | LAB-009: Analyse SystemErr.log |
| 10 | startServer.log | LAB-010: Investigate startup failure |
| 11 | stopServer.log | LAB-011: Investigate shutdown failure |
| 12 | native_stdout.log and native_stderr.log | LAB-012: Analyse native logs |
| 13 | FFDC logs | LAB-013: Locate and analyse FFDC |
| 14 | Reading WebSphere exceptions | LAB-014: Identify meaningful stack-trace errors |
| 15 | Understanding error timestamps | LAB-015: Correlate errors by timestamp |
| 16 | grep, tail, less, awk and log analysis | LAB-016: Build Linux log analysis toolkit |
| 17 | Log rotation and log management | LAB-016 extension: Configure and validate log relocation and rotation |

### Additional Topics

- WebSphere profile log directory structure.
- Application-specific logs.
- DMGR logs.
- Node Agent logs.
- Cluster member logs.
- Log rotation.
- Log retention.
- Disk space management.
- Centralised log collection.

### Phase Assessment

Scenario:

Fund transfer application fails.

Find the actual exception using WebSphere logs.

---

# PHASE 3 – JVM Troubleshooting

**Level:** Intermediate

**Lessons:** 18–29

**Objective:** Understand JVM failures, CPU, memory, garbage collection and diagnostic files.

| Lesson | Topic | Practical Lab |
|---|---|---|
| 18 | JVM failure fundamentals | LAB-017: Investigate JVM startup failure |
| 19 | JVM not starting | LAB-017 extension: Startup diagnostics |
| 20 | JVM unexpectedly stopping | LAB-018: Investigate stopped JVM |
| 21 | JVM high CPU | LAB-019: Identify CPU consumption |
| 22 | JVM high memory | LAB-020: Simulate high memory usage |
| 23 | OutOfMemoryError | LAB-021: Investigate controlled OOM |
| 24 | Java heap troubleshooting | LAB-022: Change heap settings and validate |
| 25 | Garbage Collection | LAB-023: Enable and analyse verbose GC |
| 26 | Thread dumps | LAB-024: Generate javacore and inspect threads |
| 27 | Heap dumps | LAB-025: Generate and investigate heap dump |
| 28 | Core dumps | LAB-026: Investigate JVM core dump |
| 29 | Java process troubleshooting | LAB-027: Correlate Java processes with WebSphere server names |

### Additional Practical Exercise

LAB-028: Build a JVM diagnostic report.

### Important Commands

```bash
ps -ef | grep java

top -H -p <PID>

free -m

jcmd <PID> Thread.print

kill -3 <PID>

df -h
```

Use only the diagnostic commands supported by the installed IBM Java version. Validate tool availability before execution.

### Phase Assessment

Scenario:

DigiStack Bank fund transfer application becomes extremely slow due to JVM resource problems.

---

# PHASE 4 – WebSphere Application Troubleshooting

**Level:** Intermediate

**Lessons:** 30–40

**Objective:** Troubleshoot application deployment, startup and runtime failures.

| Lesson | Topic | Practical Lab |
|---|---|---|
| 30 | Application not starting | LAB-029: Investigate application startup |
| 31 | Application deployment failure | LAB-030: Simulate EAR deployment failure |
| 32 | Application startup exceptions | LAB-031: Analyse startup exceptions |
| 33 | ClassNotFoundException | LAB-032: Diagnose missing class |
| 34 | NoClassDefFoundError | LAB-033: Diagnose class-loading failure |
| 35 | NoSuchMethodError | LAB-034: Investigate library version mismatch |
| 36 | NullPointerException | LAB-035: Investigate NPE in application logs |
| 37 | HTTP 500 | LAB-036: Troubleshoot HTTP 500 |
| 38 | HTTP 404 | LAB-037: Troubleshoot HTTP 404 |
| 39 | HTTP 403 | LAB-038: Troubleshoot HTTP 403 |
| 40 | HTTP 503 | LAB-039: Troubleshoot HTTP 503 |

### Phase Assessment

Scenario:

DigiStack Bank login EAR fails after deployment.

Investigate deployment, class loading, application startup and runtime errors.

---

# PHASE 5 – Cluster and Node Agent Troubleshooting

**Level:** Intermediate to Advanced

**Lessons:** 41–50

**Objective:** Troubleshoot WebSphere Network Deployment infrastructure.

| Lesson | Topic | Practical Lab |
|---|---|---|
| 41 | Node Agent not starting | LAB-040: Node Agent startup failure |
| 42 | Node Agent communication failure | LAB-041: Communication failure |
| 43 | Node synchronization failure | LAB-042: Synchronization failure |
| 44 | Node federation issues | LAB-043: Federation troubleshooting |
| 45 | Cluster member startup failure | LAB-044: Member startup failure |
| 46 | Unexpected member shutdown | LAB-045: Investigate stopped member |
| 47 | One cluster member not receiving traffic | LAB-046: Investigate traffic distribution |
| 48 | Cluster synchronization issues | LAB-047: Configuration inconsistency |
| 49 | DMGR communication problems | LAB-048: DMGR connectivity |
| 50 | Cluster failover troubleshooting | LAB-049: Controlled cluster failover |

### Phase Assessment

Scenario:

One cluster JVM goes down.

Another JVM continues serving customers.

Validate failover and recover the failed member.

---

# PHASE 6 – IHS and Web Server Troubleshooting

**Level:** Intermediate to Advanced

**Lessons:** 51–60

**Objective:** Troubleshoot IBM HTTP Server and WebSphere Plugin.

| Lesson | Topic | Practical Lab |
|---|---|---|
| 51 | IHS not starting | LAB-050: IHS startup failure |
| 52 | IHS configuration errors | LAB-051: Configuration syntax error |
| 53 | HTTP 403, 404 and 500 | LAB-052: HTTP error investigation |
| 54 | HTTP 502 and 503 | LAB-053: Gateway and backend errors |
| 55 | WebSphere Plugin troubleshooting | LAB-054: Plugin troubleshooting |
| 56 | Plugin configuration issues | LAB-055: plugin-cfg.xml investigation |
| 57 | IHS-to-WebSphere connectivity | LAB-056: Backend connectivity |
| 58 | Request routing failures | LAB-057: Request routing failures |
| 59 | Web server logs analysis | LAB-058: Access and error log analysis |
| 60 | IHS performance troubleshooting | LAB-059: Performance investigation |

### Phase Assessment

Scenario:

WebSphere JVMs are running, but customers receive HTTP 503.

Investigate IHS, Plugin, routing and backend connectivity.

---

# PHASE 7 – JDBC and Database Troubleshooting

**Level:** Intermediate to Advanced

**Lessons:** 61–70

**Objective:** Troubleshoot WebSphere JDBC, PostgreSQL and connection pools.

| Lesson | Topic | Practical Lab |
|---|---|---|
| 61 | JDBC troubleshooting fundamentals | LAB-060: Understand JDBC connection flow |
| 62 | DataSource connection failure | LAB-061: Investigate DataSource |
| 63 | Test Connection failure | LAB-062: Diagnose Test Connection |
| 64 | Database connectivity issues | LAB-063: PostgreSQL connectivity |
| 65 | Connection pool exhaustion | LAB-064: Controlled pool exhaustion |
| 66 | Connection timeout | LAB-065: Investigate timeout |
| 67 | Stale connections | LAB-066: Diagnose stale connections |
| 68 | Database authentication failure | LAB-067: Authentication failure |
| 69 | JDBC driver problems | LAB-068: Driver troubleshooting |
| 70 | Database vs WebSphere slowness | LAB-069: Identify performance bottleneck |

### Phase Assessment

Scenario:

Customers can log in but cannot view account balances.

Investigate WebSphere DataSource, PostgreSQL, credentials and connection pools.

---

# PHASE 8 – SSL and Security Troubleshooting

**Level:** Advanced

**Lessons:** 71–80

**Objective:** Troubleshoot certificates, TLS, truststores, keystores and authentication.

| Lesson | Topic | Practical Lab |
|---|---|---|
| 71 | SSL handshake failure | LAB-070: Handshake failure |
| 72 | Certificate expiration | LAB-071: Simulate certificate expiration |
| 73 | Truststore problems | LAB-072: Truststore troubleshooting |
| 74 | Keystore problems | LAB-073: Keystore troubleshooting |
| 75 | Certificate chain problems | LAB-074: Certificate chain validation |
| 76 | TLS protocol mismatch | LAB-075: Protocol mismatch |
| 77 | Authentication failure | LAB-076: Authentication failure |
| 78 | Authorization failure | LAB-077: Authorization failure |
| 79 | LTPA authentication problems | LAB-078: LTPA troubleshooting |
| 80 | LDAP connectivity problems | LAB-079: LDAP connectivity |

### Phase Assessment

Scenario:

DigiStack Bank API integration fails because the certificate chain is not trusted.

---

# PHASE 9 – Session Management Troubleshooting

**Level:** Advanced

**Lessons:** 81–86

**Objective:** Troubleshoot customer session issues and cluster session replication.

| Lesson | Topic | Practical Lab |
|---|---|---|
| 81 | Session creation failure | LAB-080: Investigate session creation |
| 82 | Session timeout issues | LAB-081: Troubleshoot session timeout |
| 83 | Session replication failure | LAB-082: Investigate replication failure |
| 84 | Sticky session problems | LAB-083: Test sticky session behaviour |
| 85 | Repeated user logout | LAB-084: Investigate repeated logout |
| 86 | Session lost during failover | LAB-085: Test session survival during failover |

### Phase Assessment

Scenario:

Customer logs in and starts a fund transfer.

A cluster member fails, and the customer gets logged out.

Investigate session replication and failover behaviour.

---

# PHASE 10 – Performance Troubleshooting

**Level:** Advanced

**Lessons:** 87–94

**Objective:** Diagnose application slowness and performance bottlenecks.

| Lesson | Topic | Practical Lab |
|---|---|---|
| 87 | Application slowness investigation | LAB-086: End-to-end slowness investigation |
| 88 | High response time | LAB-087: Analyse response time |
| 89 | Thread pool exhaustion | LAB-088: Investigate thread exhaustion |
| 90 | Web container thread problems | LAB-089: Investigate Web Container threads |
| 91 | JDBC pool performance | LAB-090: Investigate connection pool performance |
| 92 | Memory leak investigation | LAB-091: Controlled memory leak investigation |
| 93 | Slow database queries | LAB-092: Identify slow SQL queries |
| 94 | End-to-end performance analysis | LAB-093: Prepare performance report |

### Phase Assessment

Scenario:

Fund transfer normally takes 3 seconds but now takes 45 seconds.

Identify the actual bottleneck.

---

# PHASE 11 – Linux and Network Troubleshooting

**Level:** Advanced

**Lessons:** 95–102

**Objective:** Investigate Linux and network problems affecting WebSphere.

| Lesson | Topic | Practical Lab |
|---|---|---|
| 95 | Linux CPU troubleshooting | LAB-094: Investigate high CPU |
| 96 | Linux memory troubleshooting | LAB-095: Investigate memory pressure |
| 97 | Disk space problems | LAB-096: Simulate disk space exhaustion |
| 98 | File descriptor exhaustion | LAB-097: Investigate file descriptor exhaustion |
| 99 | Port connectivity issues | LAB-098: Troubleshoot WebSphere ports |
| 100 | Firewall troubleshooting | LAB-099: Troubleshoot firewalld |
| 101 | DNS resolution problems | LAB-100: Investigate DNS resolution |
| 102 | Network latency and packet loss | LAB-101: Investigate network latency |

### Important Commands

```bash
top
free -m
df -h
df -i
ps -ef
ss -lntp
ss -ant
lsof
ulimit -a
getent hosts <hostname>
nslookup <hostname>
curl -vk <URL>
```

### Phase Assessment

Scenario:

Application server cannot communicate with DMGR over SOAP port 8879.

Investigate DNS, routing, firewall and listening ports.

---

# PHASE 12 – Messaging and Integration Troubleshooting

**Level:** Advanced

**Lessons:** 103–109

**Objective:** Troubleshoot JMS, IBM MQ and external system integration.

| Lesson | Topic | Practical Lab |
|---|---|---|
| 103 | JMS troubleshooting | LAB-102: Investigate JMS configuration |
| 104 | IBM MQ connectivity | LAB-103: Troubleshoot MQ connectivity |
| 105 | JMS queue problems | LAB-104: Investigate queue problems |
| 106 | Message stuck in queue | LAB-105: Investigate stuck messages |
| 107 | REST API failures | LAB-106: Troubleshoot REST failures |
| 108 | SOAP service failures | LAB-107: Troubleshoot SOAP failures |
| 109 | External system connectivity | LAB-108: Investigate external connectivity |

### Phase Assessment

Scenario:

Customer withdrawal completes, but SMS notification is not delivered.

Investigate JMS, MQ connectivity, queue depth and message processing.

---

# PHASE 13 – Advanced WebSphere Troubleshooting

**Level:** Expert

**Lessons:** 110–119

**Objective:** Master advanced WebSphere and IBM JVM diagnostics.

| Lesson | Topic | Practical Lab |
|---|---|---|
| 110 | FFDC deep analysis | LAB-109: Deep FFDC analysis |
| 111 | IBM JVM diagnostics | LAB-110: Use JVM diagnostic tools |
| 112 | Thread dump analysis | LAB-111: Analyse multiple thread dumps |
| 113 | Heap dump analysis | LAB-112: Investigate heap dumps |
| 114 | Verbose GC analysis | LAB-113: Analyse GC patterns |
| 115 | wsadmin troubleshooting | LAB-114: Troubleshoot using wsadmin |
| 116 | Configuration repository problems | LAB-115: Investigate repository issues |
| 117 | Synchronization and deployment inconsistencies | LAB-116: Troubleshoot configuration inconsistencies |
| 118 | Hung thread investigation | LAB-117: Investigate hung threads |
| 119 | Deadlock investigation | LAB-118: Investigate Java deadlocks |

### Phase Assessment

Scenario:

Application is running, but customer requests are stuck.

Investigate thread dumps, hung threads and deadlocks.

---

# PHASE 14 – Real-Time Production Troubleshooting Scenarios

**Level:** Senior Administrator

**Lessons:** 120–130

**Objective:** Handle real-world production incidents.

| Lesson | Production Scenario | Practical Lab |
|---|---|---|
| 120 | Entire banking application is down | LAB-119: Complete outage investigation |
| 121 | Only login functionality is failing | LAB-120: Login failure investigation |
| 122 | All cluster members are unavailable | LAB-121: Cluster outage |
| 123 | One JVM consuming 100% CPU | LAB-122: High CPU incident |
| 124 | Application keeps restarting | LAB-123: Restart loop investigation |
| 125 | Database connection pool exhausted | LAB-124: Database pool incident |
| 126 | SSL certificate suddenly expired | LAB-125: Certificate incident |
| 127 | IHS returns HTTP 503 | LAB-126: Web server outage |
| 128 | Application slow during peak hours | LAB-127: Performance incident |
| 129 | Production deployment caused outage | LAB-128: Deployment recovery |
| 130 | Multiple simultaneous failures | LAB-129: Multi-component incident |

### Phase Assessment

Conduct a simulated production war room.

Responsibilities:

- Identify customer impact.
- Establish incident priority.
- Collect technical evidence.
- Identify root cause.
- Decide recovery sequence.
- Restore services.
- Validate banking transactions.
- Prepare RCA.

---

# PHASE 15 – Senior-Level Troubleshooting and Interview Preparation

**Level:** Senior WebSphere Administrator

**Lessons:** 131–140

**Objective:** Develop independent production troubleshooting and incident ownership skills.

| Lesson | Topic | Practical Lab |
|---|---|---|
| 131 | Handling P1 production incidents | LAB-130: P1 incident simulation |
| 132 | Troubleshooting without developer support | LAB-131: Independent investigation |
| 133 | Root Cause Analysis | LAB-132: Prepare RCA document |
| 134 | Incident management and communication | LAB-133: Production communication |
| 135 | Production recovery and rollback | LAB-134: Execute controlled rollback |
| 136 | Preventive monitoring | LAB-135: Design monitoring process |
| 137 | Change management and troubleshooting | LAB-136: Troubleshooting under change control |
| 138 | Banking war-room simulation | LAB-137: Lead incident war room |
| 139 | Senior WebSphere Admin interview scenarios | LAB-138: Senior interview practical |
| 140 | Independent troubleshooting assessment | LAB-139: Final troubleshooting assessment |

---

# 5. Mega Project – DigiStack Bank Troubleshooting Command Centre

**Project Type:** Enterprise Banking Production Troubleshooting Simulation

**Target:** Senior WebSphere Administrator

## 5.1 Project Objective

After completing all 15 phases, build and operate a complete troubleshooting environment for DigiStack Bank.

Act as the Lead WebSphere Production Support Administrator.

You are responsible for:

- Application availability.
- JVM health.
- Cluster availability.
- Database connectivity.
- IHS and Plugin.
- SSL and certificates.
- Session management.
- JMS and IBM MQ.
- Performance.
- Incident management.
- Root Cause Analysis.

## 5.2 Project Architecture

```text
                BANK CUSTOMERS
                       |
                       v
                 LOAD BALANCER
                       |
                       v
                IBM HTTP SERVER
                       |
                       v
                WAS PLUGIN
                       |
                       v
              WEBSPHERE ND CLUSTER
                       |
             +---------+---------+
             |                   |
             v                   v
          NODE 1              NODE 2
             |                   |
          JVM 1               JVM 3
          JVM 2               JVM 4
             |                   |
             +---------+---------+
                       |
                +------+------+
                |             |
                v             v
            POSTGRESQL      IBM MQ

              DMGR
        CENTRAL MANAGEMENT
```

## 5.3 Ten Mega Project Assignments

| Assignment | Project Work | Deliverable |
|---|---|---|
| MP-01 | Infrastructure baseline | Server, JVM, profile and port inventory |
| MP-02 | Log investigation system | Log collection and analysis runbook |
| MP-03 | JVM diagnostic system | CPU, memory, GC and dump analysis |
| MP-04 | Application troubleshooting | Deployment and recovery guide |
| MP-05 | Cluster troubleshooting | Node, cluster and failover runbook |
| MP-06 | IHS troubleshooting | Plugin and routing investigation guide |
| MP-07 | Database troubleshooting | JDBC and PostgreSQL recovery guide |
| MP-08 | SSL and session troubleshooting | Security and session recovery guide |
| MP-09 | Performance and infrastructure | Performance and Linux investigation report |
| MP-10 | Complete production outage | Final war-room report and RCA |

---

# 6. Final Production Incident Simulations

These ten incidents are mandatory for the final assessment.

| Incident | Production Problem | Expected Outcome |
|---|---|---|
| INC-001 | Entire banking application down | Restore application availability |
| INC-002 | JVM CPU reaches 100% | Identify CPU root cause and recover service |
| INC-003 | JDBC connection pool exhausted | Restore database connectivity |
| INC-004 | Cluster member unexpectedly stops | Restore cluster health |
| INC-005 | IHS returns HTTP 503 | Restore request routing |
| INC-006 | SSL handshake failure | Restore secure communication |
| INC-007 | Application deployment failure | Restore previous or corrected release |
| INC-008 | JVM OutOfMemoryError | Restore JVM and investigate memory |
| INC-009 | Banking notification failure | Restore MQ notification processing |
| INC-010 | Multiple simultaneous failures | Lead complete production recovery |

## 6.1 Incident Investigation Procedure

Every incident must follow this workflow:

```text
PRODUCTION ALERT
       |
       v
IDENTIFY CUSTOMER IMPACT
       |
       v
ESTABLISH INCIDENT PRIORITY
       |
       v
COLLECT TECHNICAL EVIDENCE
       |
       v
INVESTIGATE COMPONENTS
       |
       v
IDENTIFY ROOT CAUSE
       |
       v
DECIDE RECOVERY ACTION
       |
       v
RESTORE SERVICE
       |
       v
VALIDATE APPLICATION
       |
       v
PREPARE RCA
       |
       v
PREVENT RECURRENCE
```

---

# 7. Required Project Documentation

Create the following GitHub project structure:

```text
DigiStack_Bank_Troubleshooting/
|
+-- README.md
|
+-- 01_Infrastructure_Inventory/
|   +-- Server_Inventory.md
|   +-- Profile_Inventory.md
|   +-- JVM_Inventory.md
|   +-- Port_Inventory.md
|   +-- Application_Inventory.md
|
+-- 02_Troubleshooting_Runbooks/
|   +-- JVM_Troubleshooting.md
|   +-- Application_Troubleshooting.md
|   +-- Cluster_Troubleshooting.md
|   +-- JDBC_Troubleshooting.md
|   +-- SSL_Troubleshooting.md
|   +-- IHS_Troubleshooting.md
|
+-- 03_Log_Analysis/
|   +-- SystemOut_Analysis.md
|   +-- SystemErr_Analysis.md
|   +-- FFDC_Analysis.md
|   +-- Log_Collection.md
|
+-- 04_JVM_Diagnostics/
|   +-- CPU_Investigation.md
|   +-- Memory_Investigation.md
|   +-- GC_Analysis.md
|   +-- Thread_Dump_Analysis.md
|   +-- Heap_Dump_Analysis.md
|
+-- 05_Application_and_Cluster/
|   +-- Deployment_Troubleshooting.md
|   +-- NodeAgent_Troubleshooting.md
|   +-- Cluster_Failover.md
|   +-- Application_Recovery.md
|
+-- 06_IHS_JDBC_SSL_JMS/
|   +-- IHS_Troubleshooting.md
|   +-- JDBC_Troubleshooting.md
|   +-- SSL_Troubleshooting.md
|   +-- JMS_MQ_Troubleshooting.md
|
+-- 07_Performance_and_Network/
|   +-- Performance_Investigation.md
|   +-- Linux_Troubleshooting.md
|   +-- Network_Troubleshooting.md
|
+-- 08_Incident_Reports/
|   +-- Incident_Register.md
|   +-- P1_Incidents.md
|   +-- P2_Incidents.md
|   +-- Recovery_Reports.md
|
+-- 09_RCA_Documents/
|   +-- RCA_Template.md
|   +-- P1_RCA.md
|   +-- P2_RCA.md
|
+-- 10_Automation_Scripts/
|   +-- Server_Status/
|   +-- Log_Collection/
|   +-- Port_Check/
|   +-- Health_Check/
|   +-- Ansible_Playbooks/
|
+-- 11_Final_Assessment/
    +-- Practical_Assessment.md
    +-- Interview_Questions.md
    +-- War_Room_Report.md
    +-- Course_Completion_Report.md
```

---

# 8. Mandatory Troubleshooting Commands

The following commands will be taught and practised throughout the course.

## Linux Commands

```bash
ps -ef
top
free -m
df -h
df -i
du -sh
ss -lntp
ss -ant
lsof
ulimit -a
getent hosts
nslookup
curl
ping
traceroute
grep
tail
less
awk
find
```

## WebSphere Commands

```bash
serverStatus.sh -all

serverStatus.sh server1

startServer.sh server1

stopServer.sh server1

startNode.sh

stopNode.sh

syncNode.sh

addNode.sh

wsadmin.sh
```

Commands must be executed from the correct profile and binary directories. Their availability and exact options must be checked against the installed WebSphere version.

## IBM JVM Diagnostic Tools

```text
javacore
heapdump
core dump
verbose GC
IBM Thread and Monitor Dump
IBM Health Center (where applicable)
```

## Network Troubleshooting

```bash
ss -lntp
nc -zv hostname 8879
curl -vk https://hostname
openssl s_client -connect hostname:port
getent hosts hostname
```

All commands must be explained with:

- Purpose.
- Syntax.
- Parameters.
- Expected output.
- How to interpret the output.
- Production usage.
- Safety precautions.

---

# 9. Production RCA Template

Every major incident must have a documented RCA.

## Incident Details

| Field | Details |
|---|---|
| Incident ID | INC-XXX |
| Application | DigiStack Bank |
| Environment | UAT / PROD |
| Severity | P1 / P2 / P3 |
| Start Time | |
| End Time | |
| Affected Servers | |
| Affected JVMs | |
| Customer Impact | |

## Investigation

1. What happened?
2. What was the first symptom?
3. Which component failed?
4. Which logs were analysed?
5. What commands were executed?
6. What evidence was collected?
7. What was the actual root cause?

## Recovery

1. What corrective action was taken?
2. Was a restart required?
3. Was a rollback required?
4. Was the application validated?
5. Were banking transactions tested?

## Prevention

1. How can this issue be prevented?
2. What monitoring should be added?
3. What configuration should be reviewed?
4. What automation can help?
5. Who owns the preventive action?

---

# 10. Final Assessment

The final assessment will be based on 100 marks.

| Assessment Area | Marks |
|---|---:|
| Incident investigation | 15 |
| Log analysis | 15 |
| JVM troubleshooting | 15 |
| WebSphere troubleshooting | 15 |
| Database and network troubleshooting | 10 |
| Recovery and validation | 15 |
| RCA documentation | 10 |
| Production communication | 5 |
| **Total** | **100** |

**Target passing score: 80/100.**

Critical recovery and production safety checks must also be passed.

---

# 11. Course Progress Tracker

Theory, practical labs and mega project must be tracked separately.

| Category | Total | Completed | Pending |
|---|---:|---:|---:|
| Theory lessons | 140 | 0 | 140 |
| Practical labs | 139 | 0 | 139 |
| Mega project assignments | 10 | 0 | 10 |
| Production incidents | 10 | 0 | 10 |

## Phase Completion Tracker

| Phase | Lessons | Labs | Status |
|---|---:|---:|---|
| Phase 1 – Fundamentals | 6 | 6 | Not Started |
| Phase 2 – Logs | 11 | 10 | Not Started |
| Phase 3 – JVM | 12 | 12 | Not Started |
| Phase 4 – Applications | 11 | 11 | Not Started |
| Phase 5 – Clustering | 10 | 10 | Not Started |
| Phase 6 – IHS | 10 | 10 | Not Started |
| Phase 7 – JDBC | 10 | 10 | Not Started |
| Phase 8 – SSL | 10 | 10 | Not Started |
| Phase 9 – Sessions | 6 | 6 | Not Started |
| Phase 10 – Performance | 8 | 8 | Not Started |
| Phase 11 – Linux/Network | 8 | 8 | Not Started |
| Phase 12 – Messaging | 7 | 7 | Not Started |
| Phase 13 – Advanced | 10 | 10 | Not Started |
| Phase 14 – Production | 11 | 11 | Not Started |
| Phase 15 – Senior Admin | 10 | 10 | Not Started |
| **Total** | **140** | **139** | **Not Started** |

---

# 12. Rules for Completing Each Lesson and Lab

A lesson can be marked complete only after:

- [ ] Theory explanation completed.
- [ ] Concept understood.
- [ ] Behind-the-scenes flow understood.
- [ ] Banking example understood.
- [ ] Commands executed or demonstrated.
- [ ] Expected output verified.
- [ ] Practical lab completed.
- [ ] Troubleshooting questions answered.
- [ ] Interview questions answered.
- [ ] Assessment passed.

A lab must not be marked complete merely because the instructions were read.

The practical result must be verified.

---

# 13. Learning Sequence

Follow this sequence without skipping phases:

```text
PHASE 1
Troubleshooting Fundamentals
        |
        v
PHASE 2
WebSphere Logs
        |
        v
PHASE 3
JVM Troubleshooting
        |
        v
PHASE 4
Application Troubleshooting
        |
        v
PHASE 5
Cluster and Node Agent
        |
        v
PHASE 6
IHS and Plugin
        |
        v
PHASE 7
JDBC and Database
        |
        v
PHASE 8
SSL and Security
        |
        v
PHASE 9
Session Management
        |
        v
PHASE 10
Performance
        |
        v
PHASE 11
Linux and Network
        |
        v
PHASE 12
JMS and Integration
        |
        v
PHASE 13
Advanced Troubleshooting
        |
        v
PHASE 14
Production Incidents
        |
        v
PHASE 15
Senior Administrator Assessment
        |
        v
DIGISTACK BANK
FINAL MEGA PROJECT
```

---

# 14. Final Learning Goal

At the end of this course, the student should be able to independently handle WebSphere production troubleshooting.

The final expected skill set:

- Understand the complete WebSphere architecture.
- Investigate failures without random restarts.
- Read and interpret WebSphere logs.
- Diagnose JVM CPU and memory issues.
- Analyse thread and heap dumps.
- Troubleshoot applications and deployments.
- Investigate cluster and Node Agent failures.
- Troubleshoot IHS and Plugin routing.
- Investigate JDBC and database problems.
- Resolve SSL and security issues.
- Investigate session and performance problems.
- Troubleshoot JMS and MQ integration.
- Understand Linux and network dependencies.
- Lead P1/P2 incident investigations.
- Perform controlled service recovery.
- Prepare professional RCA reports.
- Build automated troubleshooting scripts.
- Independently manage WebSphere production environments.

## Course Starting Point

**Phase:** 1 – Troubleshooting Fundamentals

**Lesson:** 1 – What is Troubleshooting?

**First Practical Lab:** LAB-001 – Understand the Complete DigiStack Bank Request Flow.

**First Objective:** Learn how a customer request travels through IHS, WebSphere, the application and PostgreSQL.

**Final Objective:** Become an independent Senior WebSphere Production Troubleshooting Administrator.

---

**Course Status:** Not Started

**Platform Baseline:** IBM WebSphere ND 9.0.5.28

**Project:** DigiStack Bank

**Learning Approach:** Theory → Practical Lab → Failure Simulation → Investigation → Root Cause → Recovery → RCA

**Golden Rule:**

Never restart a WebSphere server blindly.

First investigate. Collect evidence. Identify the root cause. Choose the safest recovery action. Validate the service. Document the incident.

**END OF MASTER SYLLABUS**