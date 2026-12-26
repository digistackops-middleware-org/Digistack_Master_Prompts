IBM WebSphere Application Deployment – Unified Master Course

Project: DigiStack Bank
Prepared for: Venkatesh
Date: 27 December 2026
Duration: 84 Days
Daily Commitment: Approximately 2 Hours
Target Role: Senior IBM WebSphere Middleware Administrator (10-Year Experience Level)

---

1. Course Overview

This course is designed to develop IBM WebSphere Application Server deployment skills from fundamentals to advanced production-level administration.

The course covers application packaging, deployment, resource configuration, classloading, cluster releases, troubleshooting, automation, CI/CD, governance, backup and disaster recovery.

The training uses the DigiStack Bank VMware lab environment and realistic banking application deployment scenarios.

Course Objectives

By the end of this course, you should be able to:

- Understand the complete WebSphere application deployment lifecycle.
- Inspect and validate EAR, WAR and JAR packages.
- Deploy applications using the WebSphere Admin Console.
- Deploy and manage applications using wsadmin/Jython.
- Configure application targets, virtual hosts and context roots.
- Configure JDBC, JMS, JNDI and application dependencies.
- Troubleshoot classloading and application startup failures.
- Perform application updates and rollback.
- Execute controlled cluster deployments.
- Understand rolling, blue-green and canary deployment strategies.
- Automate deployments using wsadmin, Ansible and Jenkins.
- Handle production deployment incidents.
- Prepare implementation plans, validation reports and rollback procedures.
- Own end-to-end enterprise application deployments.

---

2. Training Environment

Component| Version / Configuration
WebSphere Application Server| ND 9.0.5.28
Java| Java 8
Operating System| RHEL 8.10 / Rocky Linux 8.x
Web Server| IBM HTTP Server 9.0.5
Database| PostgreSQL 13 / Oracle CBS simulation
Messaging| IBM MQ 9.x
Automation| wsadmin (Jython), Ansible
CI/CD| Jenkins
Virtualization| VMware

Database note: PostgreSQL 13 reached end of life in November 2025. It can be retained for lab exercises, but should not be selected for a new production deployment.

2.1 DigiStack Bank Lab Topology

VM| Components
VM1| IBM HTTP Server
VM2| Deployment Manager + Node-01
VM3| Node-02

WebSphere environment:

- One Deployment Manager.
- Two WebSphere nodes.
- Two cluster members.
- IBM HTTP Server and WebSphere Plug-in.
- PostgreSQL / Oracle CBS simulation.
- IBM MQ.

2.2 Application Portfolio

Application| Business Function
DigiBankWeb.ear| Internet banking screens
DigiBankAuth.ear| Customer authentication
DigiBankCBS.ear| Core banking integration
DigiBankPayment.ear| Fund transfers
DigiBankUPI.ear| UPI payments
DigiBankAdmin.ear| Bank operations

---

3. Teaching Methodology

Every lesson follows this structure:

1. Simple real-world analogy.
2. What the concept is and why it exists.
3. Internal WebSphere working and background processing.
4. WebSphere Admin Console navigation and configuration.
5. Linux commands with output explanations.
6. wsadmin/Jython implementation where applicable.
7. DigiStack Bank production scenario.
8. Hands-on practical lab.
9. Troubleshooting and corrective actions.
10. Interview questions:
    - Beginner level
    - Intermediate level
    - Senior administrator level

Training Rules

- Teach one lesson at a time.
- Follow the syllabus and original lesson sequence.
- Never skip, merge or reorder lessons.
- Do not automatically start the next lesson.
- Wait until the student says "Next Lesson".
- Use simple and understandable English.
- Avoid unnecessary repetition of previously completed topics.
- Explain commands and their expected output.
- Perform practical exercises in the VMware lab.
- Track theory and practical completion separately.
- A lab is complete only after execution and verification.
- Every module must end with revision and interview assessment.
- Minimum confidence level of 4/5 before moving to the next module.
- Never assume that rolling deployment guarantees zero downtime.
- Production changes require approved change and rollback plans.

---

4. Complete 84-Day Course Syllabus

Part 1 – Deployment Fundamentals and Packaging

Module 01 – Deployment Fundamentals and Packaging

Duration: Days 01–07

Objective: Understand application deployment from the developer's package to the WebSphere JVM.

Day| Lesson| Practical Lab
01| Deployment Fundamentals – Installing vs Starting vs Running| Draw the deployment lifecycle
02| End-to-End Request Flow – Browser → IHS → Plug-in → WebSphere JVM| Trace a customer request
03| Java Application Packaging – JAR, WAR, EAR and Java EE Structure| Inspect each package type
04| Inside a WAR – WEB-INF, web.xml, Classes and Libraries| Extract DigiBankWeb.war
05| Inside an EAR – application.xml, Modules and Dependencies| Extract DigiStackBank.ear
06| IBM WebSphere Descriptors, Bindings and Extensions| Identify IBM deployment descriptors
07| Module Revision, Package Inspection Lab and Interview Assessment| Inspect a package without notes

Module Outcome:

Inspect an EAR package and identify its modules, dependencies, descriptors and potential deployment problems.

---

Part 2 – Admin Console Application Deployment

Module 02 – Application Deployment Using Admin Console

Duration: Days 08–14

Objective: Learn to install applications using the WebSphere Administrative Console.

Day| Lesson| Practical Lab
08| Deployment Prerequisites – DMGR, Node Agent, JVM, Disk and Network| Deployment readiness checklist
09| Fast Path vs Detailed Application Installation| Compare both installation methods
10| EAR Selection, Application Name and Installation Options| Fast Path installation
11| Module Mapping, Virtual Host and Context Root Configuration| Detailed installation of DigiBankWeb.ear
12| Shared Library Configuration During Deployment| Create and attach a shared library
13| Save, Synchronize, Application Startup and Deployment Verification| Verify deployment across nodes
14| Complete Admin Console Deployment Lab and Interview Assessment| Full console deployment

Module Outcome:

Independently deploy an enterprise application using the WebSphere Admin Console.

---

Part 3 – Application Targets and Configuration Mapping

Module 03 – Deployment Targets and Mapping

Duration: Days 15–21

Objective: Understand application targets, module mapping and WebSphere configuration organization.

Day| Lesson| Practical Lab
15| Standalone Server vs Cluster Deployment Targets| Compare deployment targets
16| Web Module and EJB Module Mapping| Map application modules
17| Virtual Hosts, Host Aliases and Context Roots| Configure custom values
18| WebSphere Configuration Repository – Application Configuration Files| Inspect config/cells/.../applications
19| Cell, Node, Cluster and Server Configuration Scopes| Compare configuration scopes
20| Multiple Applications and Multiple Cluster Targeting| Separate public and admin applications
21| Multi-Module Application Deployment Lab and Interview Assessment| Deploy a multi-module application

Module Outcome:

Understand where each application module runs and where its configuration is stored.

---

Part 4 – Resource Bindings and Application Dependencies

Module 04 – Resource Bindings and Dependencies

Duration: Days 22–28

Objective: Configure application dependencies without modifying application source code.

Day| Lesson| Practical Lab
22| Resource References vs JNDI Names| Trace resource references
23| JDBC DataSource Configuration and JNDI Mapping| Configure jdbc/BankDS
24| Resource Reference Mapping – Web and EJB Modules| Map application references
25| Environment Entries and Resource Environment References| Configure environment entries
26| JMS Connection Factories, Queues and Topics| Map transaction messaging
27| Environment-Specific Binding Files – DEV, UAT and PROD| Prepare environment bindings
28| Complete JDBC and JMS Dependency Deployment Lab and Assessment| Deploy with JDBC and JMS

Module Outcome:

Resolve JDBC, JMS and JNDI mapping problems during application deployment.

---

Part 5 – Classloading and Shared Libraries

Module 05 – Classloading and Shared Libraries

Duration: Days 29–35

Objective: Understand Java classloading and diagnose application library conflicts.

Day| Lesson| Practical Lab
29| WebSphere Classloader Architecture and Hierarchy| Draw classloader hierarchy
30| Parent First vs Parent Last Classloading| Compare classloading behaviour
31| EAR-Level and WAR-Level Classloader Configuration| Configure both levels
32| Single vs Multiple Classloader Policies| Test application isolation
33| Shared Libraries and Isolated Libraries| Create and associate libraries
34| ClassNotFoundException, NoClassDefFoundError, LinkageError and NoSuchMethodError| Diagnose library conflicts
35| Classloader Troubleshooting Lab and Interview Assessment| Solve classloading failures

Module Outcome:

Identify missing, duplicate and incompatible application libraries.

---

Part 6 – Application Lifecycle, Updates and Version Management

Module 06 – Application Lifecycle and Version Management

Duration: Days 36–42

Objective: Manage the application lifecycle, updates and recovery.

Day| Lesson| Practical Lab
36| Application Lifecycle – Install, Start, Stop, Restart and Uninstall| Perform complete lifecycle operations
37| Application Update vs Reinstallation| Compare both approaches
38| Full Application Replacement vs Partial Application Update| Compare update methods
39| Updating JSPs, Classes, Static Files and Application Metadata| Perform partial updates
40| Application Export, Backup and Version Register| Export current application version
41| Application Rollback and Recovery Procedures| Restore after failed update
42| Complete Application Upgrade and Rollback Lab and Assessment| Upgrade and roll back

Module Outcome:

Manage application versions, updates and recovery safely.

---

Part 7 – Cluster Deployment and Production Release Strategies

Module 07 – Cluster Deployment and Release Strategies

Duration: Days 43–49

Objective: Execute controlled application releases in a clustered WebSphere environment.

Day| Lesson| Practical Lab
43| Deploying Applications to WebSphere Clusters| Deploy DigiBankWeb
44| Cluster Members, Application Availability and Runtime Validation| Check all cluster members
45| Rolling Deployment – Rollout Update and AdminTask.updateAppOnCluster| Member-by-member rollout
46| Session Affinity, Persistence and Session Behaviour During Deployment| Observe session behaviour
47| Application Version Upgrade and Compatibility – v1.0 to v2.0| Upgrade application version
48| Production Implementation Plan, Change Approval and Release Window| Simulate a 2 AM release
49| Blue-Green and Canary Deployment Concepts, Release Validation and Rollback| Controlled release and rollback

Module Outcome:

Manage cluster releases and understand different enterprise deployment strategies.

Important: Rolling, blue-green and canary deployments do not automatically guarantee zero downtime. Application architecture, session handling, database compatibility and routing must also support the deployment strategy.

---

Part 8 – Deployment Troubleshooting and Production Incidents

Module 08 – Troubleshooting and Incident Management

Duration: Days 50–56

Objective: Troubleshoot deployment problems using evidence and structured investigation.

Day| Lesson| Practical Lab
50| Application Installation Failures and EAR Validation| Deploy an invalid EAR
51| Application Startup Failures and JVM Log Analysis| Analyse SystemOut.log
52| Stuck Application States, Node Synchronization and Availability Problems| Investigate synchronization issues
53| JDBC, JNDI and JMS Deployment-Related Failures| Break and fix resource mappings
54| HTTP 404/500, Context Root and Virtual Host Troubleshooting| Fix URL failures
55| FFDC, SystemOut, SystemErr and WebSphere Trace Analysis| Investigate an incident
56| Production Deployment Incident Lab and Interview Assessment| Troubleshooting assessment

Module Outcome:

Find the actual cause of application deployment and runtime failures before taking corrective action.

---

Part 9 – wsadmin Application Deployment

Module 09 – wsadmin and Jython Deployment

Duration: Days 57–63

Objective: Perform application administration using WebSphere scripting.

Day| Lesson| Practical Lab
57| wsadmin Fundamentals and Connection Types| Connect to DMGR using SOAP
58| AdminApp, AdminConfig, AdminControl and AdminTask| Explore wsadmin objects
59| AdminApp.install() – Application Installation| Install DigiBankWeb.ear
60| Module, Virtual Host and Resource Mapping Through wsadmin| Install with explicit mappings
61| Application update(), edit(), list() and isAppReady()| Update and verify applications
62| Application Uninstall, Export and Configuration Saving| Export and reinstall
63| Complete wsadmin Deployment Lab and Interview Assessment| Write deployment scripts

Module Outcome:

Manage the application lifecycle through wsadmin and Jython.

---

Part 10 – Deployment Automation, CI/CD and DevOps

Module 10 – Automation and DevOps Integration

Duration: Days 64–70

Objective: Build repeatable and environment-aware deployment automation.

Day| Lesson| Practical Lab
64| Advanced Jython and Reusable Deployment Functions| Build reusable deployment script
65| Environment-Specific Properties Files – DEV, UAT and PROD| Prepare environment properties
66| Automated Pre-checks, Deployment, Save and Verification| Build deployment workflow
67| Automated Node Synchronization and Application Health Checks| Automate synchronization
68| Ansible Fundamentals – Inventory, Connectivity and Playbooks| Create inventory and test connectivity
69| CI/CD Fundamentals and Jenkins Integration with wsadmin| Create Jenkins deployment job
70| End-to-End Automated Deployment Lab and Assessment| One-command deployment

Module Outcome:

Automate application deployment using wsadmin, Ansible and Jenkins.

---

Part 11 – Deployment Governance, Backup and Disaster Recovery

Module 11 – Governance, Backup and DR

Duration: Days 71–77

Objective: Learn enterprise-level application governance and operational ownership.

Day| Lesson| Practical Lab
71| Change Management, CAB, Release Freeze and Approval| Prepare change request
72| Application Inventory, Naming Standards and Version Tracking| Create application registry
73| Environment Parity, Configuration Drift and DEV/UAT/PROD Comparison| Compare environments
74| WebSphere backupConfig, Application Exports and Recovery Backups| Take backups
75| Disaster Recovery – Application Restoration in Recovery Environment| Restore in recovery environment
76| Application Decommissioning and Configuration Cleanup| Remove application and verify leftovers
77| Production Deployment Runbook Lab and Interview Assessment| Prepare deployment runbook

Module Outcome:

Own application deployment governance, backup, recovery and decommissioning.

---

Part 12 – Final Mastery and Production Project

Module 12 – End-to-End Deployment Mastery

Duration: Days 78–84

Objective: Demonstrate independent ownership of an enterprise application deployment.

Day| Activity| Assessment
78| Complete Package Inspection to Application Startup| Admin Console
79| Repeat Application Deployment Through Scripting| wsadmin
80| Configure Virtual Host, JDBC and JMS Dependencies| Advanced configuration
81| Deploy DigiStack Bank UPI Application Across the Cluster| Controlled rollout
82| Simulate Failed Production Release and Execute Rollback| Incident simulation
83| Senior WebSphere Administrator Mock Interview| Production questions
84| Final End-to-End Deployment Mega Project| Independent assessment

Module Outcome:

Independently plan, deploy, validate, troubleshoot, automate and roll back enterprise WebSphere applications.

---

5. Final Mega Project – DigiStack Bank

Project Role

Lead WebSphere Application Deployment Administrator

Project Architecture

Customers access DigiStack Bank through IBM HTTP Server.

The IBM WebSphere Plug-in routes requests to WebSphere cluster members running on Node-01 (VM2) and Node-02 (VM3).

The application JVMs communicate with the database and IBM MQ.

The Deployment Manager manages the cell, while Node Agents manage their respective nodes.

Application Deployment Portfolio

Application| Business Function
DigiBankWeb.ear| Internet banking screens
DigiBankAuth.ear| Customer authentication
DigiBankCBS.ear| Core banking integration
DigiBankPayment.ear| Fund transfers
DigiBankUPI.ear| UPI payments
DigiBankAdmin.ear| Bank operations

Project Execution Stages

Stage| Activity| Expected Result
MP-01| Infrastructure assessment| Verified environment
MP-02| Application inventory| Version register
MP-03| EAR package inspection| Validation report
MP-04| Deployment readiness checks| Approved checklist
MP-05| Application target preparation| Correct cluster mapping
MP-06| JDBC and JNDI configuration| Database connectivity
MP-07| Security and session readiness| Security readiness
MP-08| Authentication application deployment| Working login
MP-09| Web and CBS integration| Screens connected to CBS
MP-10| Payment and UPI deployment| Validated transfers
MP-11| Admin application deployment| Operations screens
MP-12| IHS and plug-in integration| Working customer URLs
MP-13| wsadmin, Ansible and Jenkins automation| Repeatable deployment
MP-14| Production release simulation| Upgrade, monitoring and rollback
MP-15| Final acceptance| Documentation and sign-off

---

6. Failure Simulation Scenarios

All failure simulations will be performed in the lab environment.

6.1 Package and Mapping Failures

- Invalid EAR file.
- Incorrect application target.
- Incorrect JNDI binding.
- Classloader conflict.
- Missing application dependency.

6.2 Runtime Failures

- Node synchronization failure.
- Application startup failure.
- JDBC connectivity failure.
- Unavailable cluster member.
- Application initialization failure.

6.3 Web Access Failures

- Incorrect context root.
- Virtual host mismatch.
- Plug-in routing problem.
- HTTP 404.
- HTTP 500.

6.4 Release Failures

- Failed application update.
- Session disruption during rollout.
- Application version incompatibility.
- Failed rollback.
- Recovery procedure.

---

7. Final Course Deliverables

The following deliverables must be prepared during the training.

No.| Deliverable
01| Application Inventory
02| Deployment Architecture
03| Application Dependency Matrix
04| EAR Inspection Report
05| Deployment Readiness Checklist
06| Configuration and Mapping Document
07| Production Deployment Implementation Plan
08| Post-Deployment Validation Report
09| Application Rollback Plan
10| Troubleshooting and Incident Report
11| wsadmin Deployment Scripts
12| Ansible Playbook
13| Jenkins CI/CD Workflow Document
14| Backup and Recovery Procedure
15| Production Deployment Runbook
16| Project Completion and Sign-off Report

---

8. Progress Tracking

Theory and practical progress must be tracked independently.

Module Completion Checklist

Module| Theory| Practical| Assessment| Confidence
01 – Fundamentals| [ ]| [ ]| [ ]| /5
02 – Admin Console| [ ]| [ ]| [ ]| /5
03 – Targets and Mapping| [ ]| [ ]| [ ]| /5
04 – Resource Bindings| [ ]| [ ]| [ ]| /5
05 – Classloading| [ ]| [ ]| [ ]| /5
06 – Lifecycle and Versions| [ ]| [ ]| [ ]| /5
07 – Cluster Deployment| [ ]| [ ]| [ ]| /5
08 – Troubleshooting| [ ]| [ ]| [ ]| /5
09 – wsadmin| [ ]| [ ]| [ ]| /5
10 – Automation and DevOps| [ ]| [ ]| [ ]| /5
11 – Governance and DR| [ ]| [ ]| [ ]| /5
12 – Final Mastery| [ ]| [ ]| [ ]| /5

Daily Completion Rules

- [ ] Theory completed.
- [ ] Practical lab executed.
- [ ] Expected output verified.
- [ ] Troubleshooting understood.
- [ ] Interview questions answered.
- [ ] Confidence level recorded.

Practical completion must never be assumed just because the theory has been completed.

---

9. Final Expected Skills

After completing the 84-day training, the student should be able to:

1. Inspect and validate enterpri