# IBM WebSphere Application Deployment – Enterprise Zero to Pro Master Course

**Project:** DigiStack Bank\
**Platform:** IBM WebSphere Application Server ND 9.0.5.28\
**Java:** Java 8\
**Operating System:** RHEL 8.10 / Rocky Linux 8.x\
**Web Server:** IBM HTTP Server 9.0.5\
**Database:** PostgreSQL 13 / Oracle CBS simulation\
**Messaging:** IBM MQ 9.x\
**Automation:** wsadmin (Jython), Ansible\
**Target:** Senior WebSphere Middleware Administrator – 10 years experience\
**Duration:** 84 days\
**Study time:** Approximately 2 hours per day

---

# MODULE 01 – DEPLOYMENT FUNDAMENTALS AND APPLICATION PACKAGING

**Days 01–07**



Objective: Understand what the WebSphere administrator receives from development and how to inspect an application before deployment.

| Day | Topic                                                                                 | Practical Lab                                                            |
| --- | ------------------------------------------------------------------------------------- | ------------------------------------------------------------------------ |
| 01  | What is application deployment? Installation vs starting vs running                   | Draw the complete DigiStack Bank deployment lifecycle                    |
| 02  | How a customer request reaches an application JVM                                     | Trace Browser → IHS → Plug-in → WebSphere JVM                            |
| 03  | JAR vs WAR vs EAR; Java EE application structure                                      | Identify and inspect JAR, WAR and EAR files                              |
| 04  | Inside a WAR: WEB-INF, web.xml, classes, lib and resources                            | Extract and inspect DigiBankWeb.war                                      |
| 05  | Inside an EAR: META-INF, application.xml, deployment descriptors and module inventory | Extract and inspect DigiStackBank.ear                                    |
| 06  | IBM-specific descriptors, bindings and extensions                                     | Identify ibm-web-bnd.xml, ibm-web-ext.xml and applicable IBM descriptors |
| 07  | REVISION AND INTERVIEW PRACTICE                                                       | Complete an application package inspection without notes                 |

**Module outcome:**



Independently inspect an EAR package and identify its modules, descriptors, dependencies and potential deployment problems.

# MODULE 02 – WEBSPHERE ADMIN CONSOLE DEPLOYMENT

**Days 08–14**



Objective: Master application installation using the WebSphere Administrative Console.

| Day | Topic                                                                                             | Practical Lab                                                 |
| --- | ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------- |
| 08  | Deployment prerequisites: DMGR, Node Agent, JVM, disk space and connectivity                      | Prepare a deployment readiness checklist                      |
| 09  | Fast Path vs Detailed installation                                                                | Compare both installation methods                             |
| 10  | EAR selection, application name and installation options                                          | Install a test EAR using Fast Path                            |
| 11  | Detailed installation wizard: module mapping, virtual host, context root and application settings | Install DigiBankWeb.ear using Detailed installation           |
| 12  | Shared library configuration during deployment                                                    | Create and associate a test shared library                    |
| 13  | Save, synchronize and application installation verification                                       | Save configuration, synchronize nodes and verify installation |
| 14  | REVISION AND INTERVIEW PRACTICE                                                                   | Perform a complete console deployment independently           |

**Module outcome:**



Independently install an enterprise application using the Admin Console.

# MODULE 03 – ADVANCED DEPLOYMENT CONFIGURATION AND TARGET MAPPING

**Days 15–21**



Objective: Understand where applications are deployed and how WebSphere maps application modules to the correct runtime components.

| Day | Topic                                                                     | Practical Lab                                                                        |
| --- | ------------------------------------------------------------------------- | ------------------------------------------------------------------------------------ |
| 15  | Application deployment targets: standalone server vs cluster              | Compare server and cluster deployment                                                |
| 16  | Mapping web modules, EJB modules and application modules                  | Map modules to the correct application servers                                       |
| 17  | Virtual hosts, host aliases and context roots                             | Configure a custom virtual host and context root                                     |
| 18  | Application deployment configuration and config repository                | Inspect config/cells/.../applications                                                |
| 19  | Application scope, cell scope, node scope, server scope and cluster scope | Compare configuration scopes                                                         |
| 20  | Multiple applications and multiple clusters                               | Simulate public banking and internal administration applications on separate targets |
| 21  | REVISION AND INTERVIEW PRACTICE                                           | Deploy a multi-module application with correct target and virtual host mappings      |

**Module outcome:**



Understand precisely where each application module runs and how its deployment configuration is maintained.

# MODULE 04 – APPLICATION RESOURCE BINDINGS AND DEPENDENCIES

**Days 22–28**



Objective: Configure application dependencies correctly from the WebSphere administration side.

| Day | Topic                                                   | Practical Lab                                                                 |
| --- | ------------------------------------------------------- | ----------------------------------------------------------------------------- |
| 22  | Resource references vs actual JNDI resource names       | Trace resource references from application descriptors to WebSphere resources |
| 23  | JDBC DataSource mapping and JNDI configuration          | Map DigiStack Bank jdbc/BankDS                                                |
| 24  | EJB resource references and MapResRefToEJB              | Configure an EJB resource reference                                           |
| 25  | Environment entries and resource environment references | Configure application environment entries                                     |
| 26  | JMS Connection Factory, Queue and Topic mapping         | Map banking transaction JMS resources                                         |
| 27  | Binding files and environment-specific resource mapping | Prepare a reusable bindings package for UAT and Production                    |
| 28  | REVISION AND INTERVIEW PRACTICE                         | Deploy an application with JDBC and JMS dependencies                          |

**Module outcome:**



Troubleshoot and configure application-to-WebSphere resource mappings without modifying application business logic.

# MODULE 05 – CLASSLOADING AND SHARED LIBRARY MANAGEMENT

**Days 29–35**



Objective: Understand how WebSphere loads application classes and how to troubleshoot library conflicts.

| Day | Topic                                                                            | Practical Lab                                               |
| --- | -------------------------------------------------------------------------------- | ----------------------------------------------------------- |
| 29  | WebSphere classloader architecture                                               | Draw the application classloader hierarchy                  |
| 30  | Parent First vs Parent Last                                                      | Compare classloader delegation policies                     |
| 31  | EAR-level and WAR-level classloader configuration                                | Configure and compare classloader policies                  |
| 32  | Single vs multiple application classloader policies                              | Test classloader isolation                                  |
| 33  | Shared libraries: scope, association and isolated libraries                      | Create and associate shared libraries                       |
| 34  | ClassNotFoundException, NoClassDefFoundError, LinkageError and NoSuchMethodError | Simulate and diagnose library conflicts                     |
| 35  | REVISION AND INTERVIEW PRACTICE                                                  | Troubleshoot a simulated DigiStack Bank classloader failure |

**Module outcome:**



Diagnose application startup and runtime failures caused by missing, duplicate or incompatible libraries.

# MODULE 06 – APPLICATION LIFECYCLE, UPDATE AND VERSION MANAGEMENT

**Days 36–42**



Objective: Manage applications throughout their lifecycle.

| Day | Topic                                                                | Practical Lab                                                  |
| --- | -------------------------------------------------------------------- | -------------------------------------------------------------- |
| 36  | Install, start, stop, restart and uninstall application              | Practise complete application lifecycle operations             |
| 37  | Application update vs uninstall and reinstall                        | Compare both approaches                                        |
| 38  | Full application update vs partial update                            | Update a test application and compare results                  |
| 39  | Updating JSP, class files, static resources and application metadata | Practise supported partial update operations                   |
| 40  | Application export, backup and version management                    | Export the existing application and prepare a version register |
| 41  | Application deployment rollback and recovery                         | Restore the previous application version after a failed update |
| 42  | REVISION AND INTERVIEW PRACTICE                                      | Perform an application upgrade and rollback exercise           |

**Module outcome:**



Safely manage application installation, updates, version history and recovery.

# MODULE 07 – CLUSTER DEPLOYMENT AND PRODUCTION RELEASE MANAGEMENT

**Days 43–49**



Objective: Learn how enterprise banking applications are deployed across multiple JVMs with controlled service impact.

| Day | Topic                                                                   | Practical Lab                                                      |
| --- | ----------------------------------------------------------------------- | ------------------------------------------------------------------ |
| 43  | Cluster architecture and application deployment to clusters             | Deploy DigiBankWeb to a test cluster                               |
| 44  | Cluster members, JVM mapping and application availability               | Validate application status on every cluster member                |
| 45  | Rolling application update and rolloutAppUpdate                         | Practise member-by-member rollout in a suitable test cluster       |
| 46  | Session affinity, session persistence and impact of application rollout | Observe session behaviour during controlled updates                |
| 47  | Application version upgrades and compatibility checks                   | Upgrade DigiBankWeb v1.0 to v2.0                                   |
| 48  | Production deployment window, change approval and release execution     | Simulate a 2 AM banking production release                         |
| 49  | REVISION AND INTERVIEW PRACTICE                                         | Prepare and execute a controlled cluster release and rollback plan |

**Module outcome:**



Understand how to perform controlled cluster deployments and manage application availability during releases.

# MODULE 08 – DEPLOYMENT TROUBLESHOOTING AND INCIDENT MANAGEMENT

**Days 50–56**



Objective: Develop systematic troubleshooting skills rather than relying on unnecessary server restarts.

| Day | Topic                                                                                       | Practical Lab                                    |
| --- | ------------------------------------------------------------------------------------------- | ------------------------------------------------ |
| 50  | Application installation failures and EAR validation errors                                 | Deploy an invalid EAR and analyse the failure    |
| 51  | Application installed but failed to start                                                   | Investigate SystemOut.log and startup exceptions |
| 52  | Application stuck in Starting or Stopping state                                             | Investigate application and JVM status           |
| 53  | JDBC, JNDI and JMS deployment dependency failures                                           | Simulate resource mapping failures               |
| 54  | HTTP 404, HTTP 500, context root and virtual host problems                                  | Troubleshoot application URL failures            |
| 55  | FFDC, SystemOut.log, SystemErr.log, deployment-related messages and relevant trace analysis | Investigate a simulated production incident      |
| 56  | REVISION AND INTERVIEW PRACTICE                                                             | Complete a deployment troubleshooting assessment |

**Module outcome:**



Identify the actual cause of deployment incidents and determine the correct recovery action.

# MODULE 09 – WSADMIN APPLICATION DEPLOYMENT

**Days 57–63**



Objective: Master application deployment through the WebSphere scripting interface.

| Day | Topic                                                               | Practical Lab                                                    |
| --- | ------------------------------------------------------------------- | ---------------------------------------------------------------- |
| 57  | Introduction to wsadmin, connection types and scripting environment | Connect to DMGR using SOAP                                       |
| 58  | AdminApp, AdminConfig, AdminControl and AdminTask                   | Explore the four major wsadmin objects                           |
| 59  | AdminApp.install() and installation options                         | Install DigiBankWeb.ear using wsadmin                            |
| 60  | Module mapping, virtual host mapping and resource reference mapping | Install an application with explicit target mappings             |
| 61  | AdminApp.update(), edit(), list() and isAppReady()                  | Update and verify an application                                 |
| 62  | AdminApp.uninstall(), export() and configuration saving             | Export, uninstall and reinstall a test application               |
| 63  | REVISION AND INTERVIEW PRACTICE                                     | Write a deployment script without referring to previous examples |

**Module outcome:**



Independently install, update, verify, export and uninstall applications using wsadmin.

# MODULE 10 – DEPLOYMENT AUTOMATION AND CI/CD

**Days 64–70**



Objective: Build repeatable deployment processes using scripts and automation tools.

| Day | Topic                                                             | Practical Lab                                                    |
| --- | ----------------------------------------------------------------- | ---------------------------------------------------------------- |
| 64  | Jython scripting fundamentals for WebSphere administration        | Write a reusable deployment script                               |
| 65  | Properties-driven deployment and environment separation           | Create DEV, UAT and PROD property files                          |
| 66  | Deployment automation: pre-checks, install, save and verification | Build a reusable deployment workflow                             |
| 67  | Node synchronization and post-deployment verification automation  | Automate node synchronization and checks                         |
| 68  | Ansible fundamentals for WebSphere administrators                 | Prepare an Ansible inventory and connectivity test               |
| 69  | Jenkins-to-wsadmin deployment pipeline fundamentals               | Build a simulated EAR build-to-deployment workflow               |
| 70  | REVISION AND INTERVIEW PRACTICE                                   | Execute an automated deployment from a single controlled command |

**Module outcome:**



Build reusable, repeatable and environment-aware deployment automation.

# MODULE 11 – PRODUCTION GOVERNANCE, BACKUP AND DISASTER RECOVERY

**Days 71–77**



Objective: Develop senior administrator and deployment ownership skills.

| Day | Topic                                                                    | Practical Lab                                              |
| --- | ------------------------------------------------------------------------ | ---------------------------------------------------------- |
| 71  | Change management, CAB approval, maintenance windows and release freeze  | Prepare a production change request                        |
| 72  | Application inventory, version registry, context root and JNDI standards | Create a centralized application registry                  |
| 73  | Environment parity and deployment configuration drift                    | Compare DEV, UAT and PROD deployment settings              |
| 74  | backupConfig, application exports and recovery strategy                  | Perform configuration and application backups              |
| 75  | Disaster recovery and application restoration                            | Simulate application restoration on a recovery environment |
| 76  | Application decommissioning and cleanup                                  | Remove an application and verify related resources         |
| 77  | REVISION AND INTERVIEW PRACTICE                                          | Prepare an enterprise application deployment runbook       |

**Module outcome:**



Take ownership of application deployment governance, backup, recovery and controlled decommissioning.

# MODULE 12 – FINAL ENTERPRISE MASTERY

**Days 78–84**



Objective: Prove that you can independently manage enterprise application deployment activities.

| Day | Activity                                                           | Practical Assessment                                                    |
| --- | ------------------------------------------------------------------ | ----------------------------------------------------------------------- |
| 78  | Complete deployment from package inspection to application startup | Deploy using Admin Console                                              |
| 79  | Repeat deployment using wsadmin                                    | Deploy and verify using a script                                        |
| 80  | Advanced configuration and resource binding                        | Configure virtual host, JDBC and JMS mappings                           |
| 81  | Cluster deployment and controlled rollout                          | Deploy across cluster members                                           |
| 82  | Production incident and rollback simulation                        | Troubleshoot a failed release                                           |
| 83  | Senior administrator mock interview                                | Answer real production deployment questions                             |
| 84  | FINAL MEGA PROJECT AND ASSESSMENT                                  | Complete an end-to-end DigiStack Bank deployment and explain every step |

---

# 3. Final Mega Project – DigiStack Bank Enterprise Deployment

**Your role:** Lead WebSphere Application Deployment Administrator.

## Application inventory

| Application         | Business function        |
| ------------------- | ------------------------ |
| DigiBankWeb.ear     | Internet banking UI      |
| DigiBankAuth.ear    | Customer authentication  |
| DigiBankCBS.ear     | Core Banking integration |
| DigiBankPayment.ear | Fund transfers           |
| DigiBankAdmin.ear   | Bank operations          |

These are proposed deployment units. Use the actual DigiStack Bank modules where possible.

## Deployment architecture
```
             BANK CUSTOMERS
                    |
                    v
             IBM HTTP SERVER
                    |
                    v
              WEBSPHERE ND
                    |
           +--------+--------+
           |                 |
           v                 v
         VM-2              VM-3
       Node-01           Node-02
           |                 |
       Application       Application
         JVMs              JVMs
           |                 |
           +--------+--------+
                    |
                    v
            DATABASE / IBM MQ

       DMGR manages the entire cell.
       Node Agents manage their nodes.
```

Use the existing two application VMs initially. Add JVMs and cluster members only when your hardware permits.

## Mega Project – 15 implementation stages

| Stage | Activity                           | Expected result                       |
| ----- | ---------------------------------- | ------------------------------------- |
| MP-01 | Infrastructure assessment          | Verified deployment environment       |
| MP-02 | Application inventory              | Application and version register      |
| MP-03 | EAR package inspection             | Package validation report             |
| MP-04 | Pre-deployment readiness           | Approved deployment checklist         |
| MP-05 | Application target preparation     | Correct server/cluster mapping        |
| MP-06 | JDBC and JNDI configuration        | Working database connectivity         |
| MP-07 | Security and session configuration | Application security readiness        |
| MP-08 | Authentication deployment          | Working customer login                |
| MP-09 | Web and CBS deployment             | Banking UI and CBS integration        |
| MP-10 | Payment deployment                 | Validated fund transfer               |
| MP-11 | Admin application deployment       | Working bank operations UI            |
| MP-12 | IHS and plug-in integration        | Working customer URLs                 |
| MP-13 | wsadmin and Ansible automation     | Repeatable deployment                 |
| MP-14 | Production release simulation      | Upgrade, monitoring and rollback      |
| MP-15 | Final acceptance                   | Deployment documentation and sign-off |

## Required failure simulations

1. Invalid EAR package.
2. Wrong server or cluster mapping.
3. Node synchronization failure.
4. Application startup failure.
5. JDBC connection failure.
6. Incorrect JNDI binding.
7. Classloader conflict.
8. Incorrect context root.
9. Virtual host mismatch.
10. IHS plug-in routing problem.
11. HTTP 500 after deployment.
12. Failed application update.
13. Cluster member unavailable.
14. Session disruption during rollout.
15. Application rollback and recovery.

---

# 4. Required Final Deliverables

- Application Inventory Document.
- Application Deployment Architecture.
- Application Dependency Matrix.
- EAR Package Inspection Report.
- Deployment Readiness Checklist.
- Application Configuration and Mapping Document.
- Production Deployment Plan.
- Deployment Validation Report.
- Application Rollback Plan.
- Troubleshooting and Incident Report.
- wsadmin Deployment Scripts.
- Ansible Deployment Playbook.
- CI/CD Workflow Documentation.
- Application Backup and Recovery Procedure.
- Production Deployment Runbook.
- Final Project Completion Report.

---

# 5. Teaching Method – Every Training Day

Every day will follow this sequence:

1. **WHY:** Why does this feature exist?
2. **WHAT:** What is it?
3. **HOW:** How does WebSphere implement it?
4. **INTERNAL WORKING:** What happens behind the scenes?
5. **ADMIN CONSOLE:** Exact step-by-step configuration.
6. **LINUX COMMANDS:** Explain every command and its output.
7. **WSADMIN:** Where applicable, demonstrate equivalent scripting.
8. **BANKING SCENARIO:** DigiStack Bank production example.
9. **PRACTICAL LAB:** Perform the activity.
10. **TROUBLESHOOTING:** Common errors and recovery.
11. **INTERVIEW:** Senior-level questions and answers.

No Java developer knowledge will be assumed. Where application internals are involved, the administrator's responsibilities will be clearly separated from the developer's responsibilities.

# 6. Course Completion Rules

- Theory and practical completion must be tracked separately.
- Do not mark a lab completed until it has actually been performed and verified.
- Each module ends with a revision and interview assessment.
- Confidence must reach at least 4/5 before moving to the next module.
- Failure simulations must be performed only in the lab.
- Never assume that an application update or rollout guarantees zero downtime.
- Production changes must follow an approved change and rollback plan.
- Avoid repeating completed topics unless revision or troubleshooting requires them.

# 7. Final Course Target

By the end of 84 days, the learner should be able to independently:

- Receive and inspect an application package.
- Identify deployment dependencies.
- Install applications using Admin Console.
- Configure application targets and resources.
- Troubleshoot classloading and startup failures.
- Perform application updates and rollbacks.
- Manage cluster deployment and controlled releases.
- Automate deployment using wsadmin and Ansible.
- Investigate production incidents.
- Prepare deployment runbooks and change documentation.
- Take ownership of enterprise application deployment activities.