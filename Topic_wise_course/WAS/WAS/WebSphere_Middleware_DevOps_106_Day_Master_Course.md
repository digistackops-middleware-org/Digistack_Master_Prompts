# WebSphere Middleware DevOps – Zero to Pro
## 106-Day Master Course | DigiStack Bank Production Story

**Target role:** Senior WebSphere Middleware DevOps Engineer  
**Duration:** 106 days  
**Structure:** 15 modules, 106 lessons, practical labs, production incidents, and a final banking project  
**Learning approach:** One continuous DigiStack Bank production story, taught in simple English from a WebSphere Middleware Administrator's point of view.

---

## 1. Course objective

This course is designed for an IBM WebSphere Middleware Administrator who wants to build the practical skills, troubleshooting ability, automation knowledge, and independent decision-making expected of a Senior WebSphere Middleware DevOps Engineer.

The goal is not merely to learn DevOps tools. The goal is to understand where and why DevOps is used in a real banking middleware environment, how the tools work together, and how to operate and troubleshoot the resulting platform independently.

By the end of the course, the learner should be able to:

- Understand the DevOps lifecycle in an enterprise banking environment.
- Administer and troubleshoot Linux systems hosting WebSphere.
- Automate routine middleware operations using shell scripts and Python.
- Maintain automation code using Git and GitHub.
- Automate WebSphere configuration and deployment using wsadmin/Jython.
- Understand application builds, EAR/WAR artifacts, Maven, Nexus, and SonarQube.
- Build and troubleshoot Jenkins CI/CD pipelines.
- Integrate Jenkins, Ansible, wsadmin, and WebSphere.
- Understand infrastructure provisioning using Terraform.
- Apply security, access-control, secrets-management, and change-management practices.
- Monitor and troubleshoot WebSphere and application environments.
- Understand Docker, WebSphere Liberty, Kubernetes, and OpenShift.
- Handle production incidents, deployment rollback, and root-cause analysis.
- Explain the architecture and operational workflows confidently in senior-level interviews.

---

## 2. DigiStack Bank – Continuous production story

All modules use one fictional banking organization: **DigiStack Bank**.

DigiStack Bank operates business-critical services such as:

- Internet Banking
- UPI Payment Services
- Credit and Debit Card Services
- Fund Transfer Services
- Customer Banking Portal

The learner joins DigiStack Bank as a WebSphere Middleware Administrator. At first, the learner handles traditional WebSphere administration. Over time, responsibilities expand to Linux operations, scripting, version control, WebSphere automation, application builds, CI/CD, infrastructure automation, monitoring, containers, and production support.

Every module must continue the same story. Do not restart the story at the beginning of each module. Each module's production incident should build on the infrastructure, scripts, configurations, decisions, and lessons established earlier.

---

## 3. Lab environment

Use the learner's existing VMware lab wherever possible.

| Component | Lab details |
|---|---|
| Operating system | RHEL 8 / Rocky Linux 8 |
| WebSphere | IBM WebSphere ND 9.0.5.28 |
| IBM HTTP Server | IHS 9.0.5.28 |
| Java | IBM Java 8 |
| WebSphere Plug-ins | Installed |
| Database | PostgreSQL 16 |
| Messaging | IBM MQ 9.x |
| WebSphere topology | DMGR and two cluster members |
| Monitoring | PMI, TPV, Prometheus, Grafana, ELK |

### Latest VM topology

| VM | Role |
|---|---|
| VM1 | IBM HTTP Server (IHS) |
| VM2 | Deployment Manager (DMGR) + Node1 |
| VM3 | Node2 |

Keep this topology consistent unless a lesson requires an additional VM. Do not assume Jenkins, Nexus, Terraform, Docker, Kubernetes, or OpenShift is already installed. Explain prerequisites and safe lab setup when required.

Use realistic enterprise banking practices, but distinguish common practices from bank-specific implementation choices. Do not assume every bank uses the same products or architecture.

---

# 4. Complete 106-Day Course Syllabus

## Module 1 – DevOps Fundamentals for WebSphere Middleware
**Days 1–5**

| Day | Lesson |
|---:|---|
| 1 | DevOps in a Bank: The Full Picture |
| 2 | Traditional Middleware Administration vs DevOps Engineering |
| 3 | SDLC, Agile, CI, Continuous Delivery and Continuous Deployment |
| 4 | End-to-End DevOps Architecture in a Banking Environment |
| 5 | WebSphere Middleware Administrator's Role in a DevOps Team |

**Production incident/story:** DigiStack Bank has frequent manual deployment failures and inconsistent production configurations. Understand how DevOps can improve repeatability, traceability, collaboration, and release safety.

## Module 2 – Linux Administration for WebSphere
**Days 6–17**

| Day | Lesson |
|---:|---|
| 6 | Linux Filesystem and WebSphere Installation Directories |
| 7 | Linux Files, Search and Text Commands for Middleware Administration |
| 8 | Linux Users, Groups and Permissions in WebSphere |
| 9 | Linux Processes and WebSphere Java PIDs |
| 10 | CPU and Memory Troubleshooting for WebSphere |
| 11 | Disk Space, Log Rotation and WebSphere Log Cleanup |
| 12 | Linux Networking, Ports and Firewall Troubleshooting |
| 13 | Reading SystemOut.log and SystemErr.log |
| 14 | Linux Services and WebSphere Startup Scripts |
| 15 | SSH, SCP and Cron for Middleware Administration |
| 16 | Linux Administration Automation and Daily Health Checks |
| 17 | Production Incident: Disk Full on WebSphere Node02 |

**Production incident:** Node02 runs out of disk space because of accumulated WebSphere logs. Investigate filesystem usage, identify the cause safely, recover space, verify services, and prevent recurrence.

## Module 3 – Shell Scripting for WebSphere Automation
**Days 18–25**

| Day | Lesson |
|---:|---|
| 18 | Shell Scripting Fundamentals: Variables and Input |
| 19 | Shell Script Conditions and Decision Making |
| 20 | Loops and Repetitive WebSphere Administration Tasks |
| 21 | Functions, Exit Codes and Error Handling |
| 22 | Start and Stop Script for DigiBankCluster |
| 23 | WebSphere Application Server Health Check Script |
| 24 | WebSphere Log Archive and Alert Script |
| 25 | Production Incident: WebSphere Servers Not Starting After Reboot |

**Production incident:** After a planned Linux reboot, WebSphere servers do not start correctly. Investigate startup dependencies, process checks, permissions, sequencing, and script error handling.

## Module 4 – Git and GitHub for Middleware
**Days 26–33**

| Day | Lesson |
|---:|---|
| 26 | Why Version Control Is Required for WebSphere Administration |
| 27 | Git Add, Commit, History and Repository Management |
| 28 | Git Branching Strategy for DEV, UAT and PROD |
| 29 | Git Merging, Merge Conflicts and Resolution |
| 30 | GitHub Integration, Pull Requests and Code Reviews |
| 31 | Storing wsadmin Scripts, Properties and Ansible Playbooks |
| 32 | Git Tags, Releases and Production Script Rollback |
| 33 | Production Incident: Wrong Script Version Executed in Production |

**Production incident:** An administrator executes an outdated script in production. Identify the version, recover the correct script, review the change history, and introduce controls to prevent recurrence.

## Module 5 – Python for Middleware Automation
**Days 34–38**

| Day | Lesson |
|---:|---|
| 34 | Python Fundamentals for Middleware Administrators |
| 35 | Python Variables, Conditions, Loops and Functions |
| 36 | Python File Handling, Log Analysis and Exception Handling |
| 37 | Python JSON, YAML and REST API Fundamentals |
| 38 | Practical Lab: Build a Python-Based WebSphere Health Check Tool |

**Production incident/story:** Middleware administrators need a consolidated health report across multiple WebSphere environments without manually logging in to every server. Build and test a safe Python health-check utility.

## Module 6 – WebSphere wsadmin and Jython Automation
**Days 39–50**

| Day | Lesson |
|---:|---|
| 39 | Jython Fundamentals for WebSphere Automation |
| 40 | AdminConfig: Automating WebSphere Configuration |
| 41 | AdminControl: Automating Runtime Operations |
| 42 | AdminApp: Automating EAR/WAR Application Deployment |
| 43 | AdminTask: Automating Advanced WebSphere Administrative Tasks |
| 44 | Properties Files for DEV, UAT and PROD Environments |
| 45 | Automating WebSphere JDBC Data Source Configuration |
| 46 | Automating JVM Settings and WebContainer Configuration |
| 47 | Application Deployment Automation Using wsadmin |
| 48 | WebSphere Rolling Updates and Application Rollback |
| 49 | wsadmin Error Handling, Logging and Troubleshooting |
| 50 | Production Incident: Wrong Database Data Source Configured in Production |

**Production incident:** A wrong JDBC data source configuration is introduced into production. Investigate environment properties, wsadmin scripts, WebSphere configuration, synchronization, database connectivity, recovery, and validation.

## Module 7 – Maven, Application Build and Artifact Management
**Days 51–58**

| Day | Lesson |
|---:|---|
| 51 | WAR and EAR Structure: Understanding WebSphere Application Artifacts |
| 52 | Maven Fundamentals and Enterprise Build Architecture |
| 53 | Maven pom.xml and Application EAR Build |
| 54 | Maven Dependencies, Repositories and Build Failure Troubleshooting |
| 55 | Nexus Repository Manager Architecture and Configuration |
| 56 | Application Artifact Version Numbering and Release Management |
| 57 | SonarQube Integration and Application Quality Checks |
| 58 | Production Incident: Old EAR File Accidentally Deployed |

**Production incident:** The wrong EAR version is deployed into production. Investigate build numbers, artifact versions, repository history, release traceability, and recovery.

## Module 8 – Jenkins Fundamentals and CI/CD Pipelines
**Days 59–70**

| Day | Lesson |
|---:|---|
| 59 | CI/CD Concepts and Their Role in WebSphere Production |
| 60 | Jenkins Installation and Initial Configuration on Linux |
| 61 | Jenkins Architecture: Controller, Agents and Executors |
| 62 | Jenkins Jobs, Freestyle Projects, Builds and Workspaces |
| 63 | GitHub Integration and Webhook-Based Pipeline Triggering |
| 64 | Jenkins Credentials, Secrets and User Management |
| 65 | Jenkins Pipeline Architecture and Jenkinsfile Fundamentals |
| 66 | Declarative Pipeline, Stages, Steps and Environment Variables |
| 67 | Jenkins Parameters, Build and Artifact Publishing Stages |
| 68 | WebSphere Deployment Stage Using Ansible and wsadmin |
| 69 | Production Approvals and ServiceNow Change Management Integration |
| 70 | Health Checks, Automatic Rollback and Jenkins Troubleshooting |

**Production incident:** A Jenkins pipeline fails halfway through a deployment. One WebSphere cluster member has the new application version while the other has the old version. Investigate pipeline execution, deployment consistency, recovery, rollback, and application-level verification.

## Module 9 – Ansible for WebSphere Production Automation
**Days 71–79**

| Day | Lesson |
|---:|---|
| 71 | Ansible Architecture and Middleware Automation Use Cases |
| 72 | Ansible Inventory, Groups, Variables and Ad Hoc Commands |
| 73 | Ansible Playbooks for WebSphere Administration |
| 74 | Ansible Variables, Templates and Environment-Specific Configuration |
| 75 | Ansible Roles and Reusable WebSphere Automation |
| 76 | Ansible Vault and Secure Middleware Credentials |
| 77 | Automating IHS and WebSphere Plugin Configuration |
| 78 | WebSphere Fix Pack Installation and Patching Automation |
| 79 | Production Incident: Configuration Drift Between WebSphere Cluster Nodes |

**Production incident:** Two WebSphere cluster members have inconsistent configurations. Investigate configuration drift, identify the source of truth, and automate safe consistency checks and recovery.

## Module 10 – Terraform and Infrastructure as Code
**Days 80–82**

| Day | Lesson |
|---:|---|
| 80 | Infrastructure as Code Fundamentals and Terraform Architecture |
| 81 | Terraform Providers, Resources, Variables, State, Plan and Apply |
| 82 | Terraform + Ansible Integration: Provisioning and Preparing Middleware Infrastructure |

**Production incident/story:** DigiStack Bank requires a new UAT middleware VM. Understand infrastructure provisioning, configuration management, and the boundary between Terraform and WebSphere administration.

## Module 11 – DevOps Security and Production Governance
**Days 83–85**

| Day | Lesson |
|---:|---|
| 83 | DevOps Security Architecture in Banking Environments |
| 84 | Jenkins Credentials, SSH Keys, Ansible Vault and Secrets Management |
| 85 | Least Privilege, Production Access Controls, Approval Gates and Audit Trails |

**Production incident:** An administrator accidentally exposes a production database password in a Jenkinsfile. Investigate exposure, rotate credentials, correct the pipeline, review access, and prevent recurrence.

## Module 12 – Monitoring and Production Incident Management
**Days 86–92**

| Day | Lesson |
|---:|---|
| 86 | Monitoring Fundamentals: PMI, TPV and WebSphere Performance Metrics |
| 87 | Splunk Log Searches and Centralized Log Analysis |
| 88 | Prometheus and Grafana Integration for Middleware Monitoring |
| 89 | Dynatrace, AppDynamics and ELK Integration Concepts |
| 90 | Production Thread Dumps, Hung Threads and Thread Pool Troubleshooting |
| 91 | Heap Dumps, OutOfMemory Errors, SSL Expiry Alerts and Automated Notifications |
| 92 | Production Incident: Slow Fund Transfers During Salary Day |

**Production incident:** During salary day, customers report slow fund transfers. Investigate the transaction path: Browser → IHS → WebSphere Plug-in → WebSphere Cluster → JDBC/Database → IBM MQ where applicable. Correlate logs, metrics, thread dumps, and application behaviour to identify the bottleneck.

## Module 13 – Docker and WebSphere Liberty
**Days 93–98**

| Day | Lesson |
|---:|---|
| 93 | Containers in Plain English: Why Banks Are Moving Towards Containers |
| 94 | Docker Images, Containers and Container Architecture |
| 95 | Dockerfile and Building Middleware Container Images |
| 96 | IBM WebSphere Liberty Fundamentals and Architecture |
| 97 | Migrating an Application from Traditional WebSphere ND to Liberty |
| 98 | Production Incident: WebSphere Liberty Container Keeps Restarting |

**Production incident:** A Liberty container repeatedly restarts. Investigate application startup, configuration, container logs, health checks, and resource limitations.

## Module 14 – Kubernetes and OpenShift for Middleware Administrators
**Days 99–103**

| Day | Lesson |
|---:|---|
| 99 | Kubernetes Architecture: Pods, Deployments and ReplicaSets |
| 100 | Kubernetes Services, Ingress and OpenShift Routes |
| 101 | ConfigMaps, Secrets and Application Configuration Management |
| 102 | Scaling, Rolling Updates and Rollback in Kubernetes |
| 103 | Production Incident: Middleware Pod Crashes Because of Low Memory |

**Production incident:** A middleware application pod repeatedly crashes because of low memory. Investigate pod events, logs, resource requests and limits, JVM memory configuration, and application behaviour.

## Module 15 – Final Banking Production Project and Interview Preparation
**Days 104–106**

| Day | Lesson |
|---:|---|
| 104 | Complete DigiStack Bank Project: GitHub + Jenkins + Maven + Nexus + Ansible + wsadmin + WebSphere |
| 105 | Production Support, Incident Management, Rollback and Root Cause Analysis Reports |
| 106 | Complete Mock Interview: Beginner to Senior WebSphere Middleware DevOps Engineer |

**Final project:** Design, implement, and verify an end-to-end WebSphere CI/CD release. Include build, quality checks, artifact management, approvals, deployment, configuration synchronization, IHS/plugin validation where required, application health checks, rollback, monitoring, and deployment reporting.

---

# 5. Final end-to-end architecture

The course will progressively build understanding of this workflow:

```text
Developer
   |
   v
GitHub – Source Code and Automation Scripts
   |
   v
Jenkins – CI/CD Orchestration
   |
   +----> Maven – Application Build
   |
   +----> SonarQube – Quality Checks
   |
   v
Nexus – Versioned EAR/WAR Artifacts
   |
   v
Jenkins – Approved Release Pipeline
   |
   v
Ansible – Remote Automation
   |
   v
wsadmin + Jython – WebSphere Administration
   |
   v
WebSphere ND – Application Deployment
   |
   v
IHS + WebSphere Plug-in – Application Traffic Routing
   |
   v
Health Checks, Monitoring, Logs and Deployment Report
```

Terraform is used where appropriate for infrastructure provisioning. Docker, Liberty, Kubernetes, and OpenShift are introduced in the later modules as modern middleware platform technologies.

This is a learning architecture, not a claim that every bank uses exactly this product combination.

---

# 6. Mandatory teaching rules

Use these rules throughout all 15 modules.

1. Teach only one lesson at a time.
2. Each module is taught in a separate ChatGPT conversation.
3. Preserve exact module names, day numbers, and lesson titles.
4. Never skip, reorder, or silently merge lessons.
5. Never start the next lesson automatically.
6. Wait until the learner says **"Next Lesson"**.
7. Use simple English and explain concepts from fundamentals.
8. Continue one DigiStack Bank production story across all modules.
9. Explain every technology from a WebSphere Middleware Administrator's point of view.
10. Include architecture, internal working, commands, configuration examples, and practical labs.
11. Explain expected output and how to verify success.
12. Include realistic production failure scenarios and troubleshooting.
13. Include senior-level interview questions and detailed answers.
14. Teach independent problem-solving and solo-job responsibilities.
15. Explain change management, approvals, access controls, backups, rollback, audit trails, and production validation.
16. Distinguish traditional WebSphere ND from Liberty and container-based deployment models.
17. Do not assume a pipeline succeeded merely because its stages completed. Teach application-level verification.
18. Do not execute or recommend dangerous production changes without explaining the impact and providing safe lab instructions.

---

# 7. Mandatory format for every lesson

Follow this structure for each daily lesson.

### A. Story continuation
Continue the DigiStack Bank story from the previous lesson.

### B. Production situation
Explain the real banking problem that creates the need for the lesson.

### C. Concept from zero
Explain the concept in very simple English. Define technical terms before using them.

### D. Why a WebSphere administrator needs it
Connect the topic directly to middleware administration responsibilities.

### E. Architecture and internal working
Explain components, communication, request flow, and internal behaviour. Use diagrams when useful.

### F. Real production workflow
Explain how an experienced middleware engineer performs the task.

### G. Commands and configuration
Provide actual commands, scripts, YAML, Jenkinsfiles, properties, or configuration examples as appropriate. Explain important lines.

### H. Practical lab
Give step-by-step instructions. Clearly identify:
- VM to log in to.
- Required user and permissions.
- Directory and files.
- Commands to execute.
- Expected output.
- Verification steps.
- Troubleshooting steps.

### I. Production failure scenario
Explain symptoms, evidence collection, investigation, root cause, recovery, verification, and prevention.

### J. Senior administrator thinking
Explain how a senior engineer approaches the same task independently.

### K. Interview preparation
Include basic, intermediate, and senior-level questions, including scenario-based questions and detailed answers.

### L. Lesson summary
Summarize the lesson and explain where the knowledge is used in banking production.

### M. Practical assignment
Give an assignment to complete before moving to the next lesson.

---

# 8. Solo-job preparation

For every important activity, explain how to perform it when a senior engineer is unavailable.

Teach the learner to:

- Collect the correct information before acting.
- Perform initial checks in a safe order.
- Identify the correct logs, commands, metrics, and configuration.
- Preserve evidence and timestamps.
- Form and test root-cause hypotheses.
- Understand the risk and business impact of a change.
- Know when to stop and escalate.
- Coordinate with application, database, Linux, network, security, and operations teams.
- Verify service recovery.
- Communicate status clearly.
- Prepare incident and root-cause reports.

---

# 9. Module-to-module continuity handover

At the end of the final lesson of every module, create a self-contained section named:

## NEXT MODULE STORY CONTINUATION HANDOVER

Include:

1. DigiStack Bank story so far.
2. Current learner role and responsibilities.
3. Completed days and technical skills.
4. Infrastructure and architecture established.
5. Scripts, configurations, repositories, and automation created.
6. Production incidents encountered.
7. Root causes and solutions.
8. Important technical decisions.
9. Pending work and known limitations.
10. Exact situation from which the next module must begin.
11. Next module number, name, day range, and exact lesson titles.

The learner will paste this handover into the next module's new chat. Make it detailed enough to preserve continuity without requiring the previous chat.

---

# 10. Recommended daily study routine

Approximately two hours per day:

| Activity | Time |
|---|---:|
| Story and concept learning | 30 minutes |
| Commands and configuration | 30 minutes |
| Practical lab | 40 minutes |
| Troubleshooting and interview practice | 20 minutes |

Do not rush through lessons. Complete the practical assignment and understand the expected output before moving forward.

---

# 11. Final course objective

At the end of Day 106, the learner should be able to explain and demonstrate an end-to-end WebSphere Middleware DevOps workflow, troubleshoot realistic production incidents, manage controlled application releases, understand modern middleware platforms, and approach senior-level interviews with practical technical confidence.

**The 106-day syllabus is the master roadmap. Keep its module sequence, day numbers, and lesson titles unchanged. Every module is a chapter in the same DigiStack Bank production story.**
