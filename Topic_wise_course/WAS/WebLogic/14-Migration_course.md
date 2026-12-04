# IBM WebSphere Application Server Migration -- Zero to Pro Master Syllabus

**Project:** DigiStack Bank Enterprise Migration\
**Platform:** IBM WebSphere Application Server Network Deployment
(Traditional)\
**Target Version:** WAS ND 9.0.5.28\
**Java:** Java 8 (subject to product/application compatibility
validation)\
**Operating System:** RHEL / Rocky Linux 8.x\
**Training Level:** Beginner to Senior WebSphere Migration
Administrator\
**Learning Method:** Theory + Practical Labs + Banking Scenarios +
Troubleshooting + Final Mega Project

------------------------------------------------------------------------

## 1. Course Objectives

By completing this course, the learner should be able to:

-   Explain WebSphere migration concepts and architecture.
-   Distinguish version migration, server migration, operating-system
    migration, application migration and modernization.
-   Inventory an existing WebSphere environment.
-   Perform source/target compatibility and dependency assessments.
-   Plan migration activities, downtime, risks and rollback.
-   Understand and use applicable IBM migration utilities.
-   Migrate profiles, cells, nodes, clusters and applications using a
    supported migration path.
-   Reconfigure and validate JDBC, JMS, IBM MQ, SSL, security and
    external integrations.
-   Configure IBM HTTP Server (IHS), WebSphere Plugin and traffic
    routing.
-   Automate repeatable tasks using wsadmin and Ansible where
    appropriate.
-   Perform cutover, rollback, post-migration monitoring and operational
    handover.
-   Troubleshoot common migration failures.
-   Explain migration decisions in senior-level interviews.

> **Important:** Migration procedures depend on the exact source
> release, target release, operating system, profile type, topology and
> application dependencies. Always verify the supported path in IBM
> documentation before executing a real migration. Do not assume that
> every source release can be migrated directly to every target release.

------------------------------------------------------------------------

## 2. Course Overview

  Item                                           Planned scope
  ------------------------ -----------------------------------
  Theory lessons                                            30
  Core practical labs                                       45
  Training phases                                            6
  Advanced optional labs                                    14
  Final project              1 enterprise migration simulation
  Failure scenarios                                         12

The lab count is a course plan. Some labs may be split into smaller
exercises as needed.

------------------------------------------------------------------------

# PHASE 1 -- WEBSPHERE MIGRATION FUNDAMENTALS

**Lessons 1--5 \| Labs 01--06**

**Objective:** Understand migration from the beginning. Learn the
language, reasons, types and basic source/target concepts before running
migration commands.

  -----------------------------------------------------------------------
  Lesson            Theory topic      Practical lab     Expected result
  ----------------- ----------------- ----------------- -----------------
  01                What is WebSphere LAB-01: Identify  Explain source,
                    Migration?        source and target target and
                                      environments      migration scope

  02                Why companies     LAB-02: Identify  Business
                    perform migration business          requirement list
                                      migration         
                                      requirements      

  03                Migration vs      LAB-03: Compare   Correctly
                    Upgrade vs        migration         classify
                    Installation      scenarios         scenarios

  04                Types of          LAB-04: Identify  Migration type
                    WebSphere         migration type    assessment
                    Migration         for sample cases  

  05                Source and Target LAB-05: Explore   Understand
                    Environment       installation and  product and
                                      profile           profile locations
                                      directories       

  05                Source and Target LAB-06: Prepare   Initial inventory
                    Environment       source            
                                      environment       
                                      inventory         
  -----------------------------------------------------------------------

### Banking scenario

DigiStack Bank wants to move its Internet Banking middleware from an
older infrastructure to a new environment. The administrator must first
identify what exists, why the move is required and what is in scope.

### Phase 1 deliverables

-   Migration fundamentals notes.
-   Business requirement summary.
-   Source and target environment inventory.
-   Migration scope document.

------------------------------------------------------------------------

# PHASE 2 -- WEBSPHERE MIGRATION ARCHITECTURE

**Lessons 6--10 \| Labs 07--12**

**Objective:** Understand how WebSphere components relate to each other
and what must be considered when moving them.

  -------------------------------------------------------------------------
  Lesson            Theory topic      Practical lab      Expected result
  ----------------- ----------------- ------------------ ------------------
  06                Migration         LAB-07: Draw       Before-and-after
                    architecture and  source and target  architecture
                    data flow         architecture       

  07                Deployment        LAB-08: Explore    DMGR configuration
                    Manager (DMGR)    DMGR configuration inventory
                    migration                            
                    concepts                             

  08                Node Agent        LAB-09: Explore    Node Agent and
                    migration         Node Agent         federation
                    concepts          configuration      inventory

  09                Application       LAB-10: Explore    JVM configuration
                    Server and JVM    JVM and server     inventory
                    migration         configuration      

  10                Cell, node and    LAB-11: Explore    Topology
                    cluster migration cell, node and     understanding
                    concepts          cluster            
                                      relationships      

  10                Cell, node and    LAB-12: Create     Migration topology
                    cluster migration complete           diagram
                    concepts          before-and-after   
                                      topology           
  -------------------------------------------------------------------------

### Banking scenario

DigiStack Bank has one cell, one DMGR, two application nodes and four
JVMs. The administrator must understand the relationship between the
cell, nodes, Node Agents, cluster members and applications before
planning the move.

### Phase 2 deliverables

-   Source topology diagram.
-   Target topology diagram.
-   DMGR, node and JVM inventory.
-   Cluster configuration report.

------------------------------------------------------------------------

# PHASE 3 -- MIGRATION PLANNING AND ASSESSMENT

**Lessons 11--15 \| Labs 13--20**

**Objective:** Learn how a senior administrator assesses risk and
prepares a migration plan before making changes.

  -----------------------------------------------------------------------
  Lesson            Theory topic      Practical lab     Expected result
  ----------------- ----------------- ----------------- -----------------
  11                Pre-migration     LAB-13: Collect   Baseline report
                    assessment        source            
                                      environment       
                                      details           

  12                Source            LAB-14: Inventory Application
                    environment       applications and  inventory
                    inventory         deployments       

  13                Application       LAB-15: Analyze   Dependency matrix
                    compatibility     application       
                    assessment        dependencies      

  14                Java, OS and      LAB-16: Check     Compatibility
                    WebSphere         product and OS    report
                    compatibility     compatibility     

  14                Java, OS and      LAB-17: Assess    Runtime and
                    WebSphere         Java and JDBC     driver assessment
                    compatibility     driver            
                                      compatibility     

  15                Migration         LAB-18: Identify  Integration
                    planning          JDBC, JMS, SSL    inventory
                                      and external      
                                      dependencies      

  15                Migration         LAB-19: Prepare   Migration
                    planning          downtime and      schedule
                                      execution plan    

  15                Migration         LAB-20: Prepare   Risk and rollback
                    planning          risk assessment   documents
                                      and rollback plan 
  -----------------------------------------------------------------------

### Banking scenario

The bank provides a four-hour migration window. The administrator must
identify application dependencies, external systems, business validation
steps, outage requirements and recovery options.

### Phase 3 deliverables

-   Compatibility assessment.
-   Application dependency matrix.
-   JDBC/JMS/SSL/external dependency inventory.
-   Risk assessment.
-   Downtime and execution plan.
-   Rollback plan.

------------------------------------------------------------------------

# PHASE 4 -- WEBSPHERE MIGRATION TOOLS

**Lessons 16--20 \| Labs 21--29**

**Objective:** Understand IBM migration utilities, their purpose,
parameters, logs and limitations.

  ---------------------------------------------------------------------------
  Lesson            Theory topic      Practical lab         Expected result
  ----------------- ----------------- --------------------- -----------------
  16                WASPreUpgrade     LAB-21: Locate and    Understand
                    introduction      understand            utility and
                                      WASPreUpgrade         prerequisites

  16                WASPreUpgrade     LAB-22: Execute       Source migration
                    execution         WASPreUpgrade in an   backup
                                      isolated test         
                                      environment           

  16                WASPreUpgrade     LAB-23: Analyze       Understand
                    troubleshooting   backup files and      warnings and
                                      migration logs        errors

  17                WASPostUpgrade    LAB-24: Understand    Understand
                    introduction      WASPostUpgrade        target-side
                                      parameters            utility

  17                WASPostUpgrade    LAB-25: Execute       Target profile
                    execution         WASPostUpgrade in a   migration
                                      test profile          exercise

  17                Configuration     LAB-26: Compare       Configuration
                    comparison        source and target     comparison report
                                      configurations        

  18                Migration Wizard  LAB-27: Explore GUI   Understand
                                      migration workflow    wizard-based
                                                            workflow

  19                Remote migration  LAB-28: Understand    Remote migration
                                      and execute           preparation
                                      createRemoteMigrJar   
                                      where applicable      

  20                Migration Toolkit LAB-29: Use the       Application
                                      Migration             compatibility
                                      Toolkit/Binary        findings
                                      Scanner               
  ---------------------------------------------------------------------------

### Banking scenario

DigiStack Bank plans a migration from WebSphere 8.5.5 to 9.0.5. The
administrator must identify the supported migration route, prepare the
source configuration and use the correct tools supplied with the
applicable target release.

### Phase 4 deliverables

-   Migration utility notes.
-   Source migration backup.
-   Migration logs and findings.
-   Target migration results.
-   Application compatibility report.

> **Safety note:** Do not run migration utilities against an important
> environment until the exact source/target support matrix, profile
> type, prerequisites, backup strategy and rollback method have been
> verified. Practice first in an isolated lab.

------------------------------------------------------------------------

# PHASE 5 -- PRACTICAL WEBSPHERE MIGRATION EXECUTION

**Lessons 21--25 \| Labs 30--37**

**Objective:** Perform a controlled migration exercise from preparation
through application validation.

  -----------------------------------------------------------------------
  Lesson            Theory topic      Practical lab     Expected result
  ----------------- ----------------- ----------------- -----------------
  21                Preparing target  LAB-30: Install   Target software
                    environment       target WebSphere  installed
                                      ND                

  21                Target profile    LAB-31: Create    Target DMGR
                    creation          target DMGR       profile ready
                                      profile           

  22                Standalone        LAB-32: Migrate a Standalone
                    profile migration standalone        migration
                                      profile using a   exercise
                                      supported path    

  23                DMGR migration    LAB-33: Migrate   DMGR migration
                                      DMGR profile      exercise
                                      using a supported 
                                      path              

  24                Managed node      LAB-34: Migrate   Node migration
                    migration         application node  exercise
                                      profiles          

  24                Node federation   LAB-35: Federate  Target nodes
                                      and synchronize   federated
                                      target nodes      

  25                Cluster           LAB-36: Configure Target cluster
                    preparation       and validate      operational
                                      target cluster    

  25                Application       LAB-37: Deploy    Applications
                    migration         and validate      deployed and
                                      migrated EAR      tested
  -----------------------------------------------------------------------

### Banking scenario

Move the DigiStack Bank middleware to the target environment. The target
contains a DMGR, two application nodes and four JVMs. Validate node
federation, synchronization, cluster membership and application
deployment.

### Phase 5 deliverables

-   Target installation record.
-   Target profile inventory.
-   Migration execution logs.
-   Node federation evidence.
-   Cluster validation report.
-   Application deployment report.

> **Important:** A migrated profile, a newly created profile and a newly
> federated node are not interchangeable procedures. The exact sequence
> depends on the selected migration method. We will choose the supported
> procedure for each exercise rather than blindly combining commands.

------------------------------------------------------------------------

# PHASE 6 -- BANKING INTEGRATIONS AND PRODUCTION MIGRATION

**Lessons 26--30 \| Labs 38--45**

**Objective:** Validate the integrations and business flows that make
the migrated environment production-ready.

  -----------------------------------------------------------------------
  Lesson            Theory topic      Practical lab     Expected result
  ----------------- ----------------- ----------------- -----------------
  26                JDBC and database LAB-38: Configure Database resource
                    migration         JDBC Providers    configuration
                                      and DataSources   

  26                JDBC and          LAB-39: Configure Successful
                    connection pools  drivers, JNDI,    database
                                      authentication    connectivity
                                      aliases and pools 

  27                JMS and IBM MQ    LAB-40: Configure Messaging
                    migration         MQ connections    connectivity
                                      and JMS resources 

  27                SSL and security  LAB-41: Configure Secure
                    migration         keystores,        communication
                                      truststores and   validated
                                      certificates      

  28                IHS and WebSphere LAB-42: Configure Web traffic
                    Plugin migration  IHS,              routing validated
                                      plugin-cfg.xml    
                                      and routing       

  29                Application       LAB-43: Execute   Business flow
                    validation        banking           validated
                                      end-to-end        
                                      transaction tests 

  29                Production        LAB-44: Execute   Controlled
                    cutover and       cutover and       switchover and
                    rollback          rollback          recovery
                                      simulation        

  30                Monitoring and    LAB-45: Monitor,  Operations
                    post-migration    troubleshoot and  handover
                    operations        prepare handover  
  -----------------------------------------------------------------------

### Banking scenario

A DigiStack Bank customer logs in, checks an account balance, transfers
money and receives a notification. The administrator must validate the
complete request path and all required integrations.

### Phase 6 deliverables

-   JDBC validation report.
-   JMS/MQ validation report.
-   SSL and security validation report.
-   IHS and plugin validation report.
-   Application UAT report.
-   Cutover and rollback report.
-   Post-migration monitoring report.
-   Production handover document.

------------------------------------------------------------------------

# 3. ADVANCED OPTIONAL LABS -- SENIOR ADMINISTRATOR LEVEL

These labs extend the core course and introduce more complex enterprise
migration situations.

  -----------------------------------------------------------------------
  Lab ID                  Advanced practical      Expected learning
                          exercise                
  ----------------------- ----------------------- -----------------------
  ADV-01                  Same-version migration  Server-to-server
                          between different       migration planning
                          servers                 

  ADV-02                  Cross-cell migration    Cell identity and
                          assessment              configuration
                                                  differences

  ADV-03                  Source and target       Parallel environment
                          coexistence             operation

  ADV-04                  Migration using wsadmin Repeatable
                          scripting               administration

  ADV-05                  Migration automation    Infrastructure
                          using Ansible           automation

  ADV-06                  Configuration           Detect configuration
                          comparison using        drift
                          scripts                 

  ADV-07                  Custom properties and   Migrate application
                          shared libraries        dependencies

  ADV-08                  LDAP and federated      User registry migration
                          repository assessment   

  ADV-09                  Application security    Application
                          role migration          authorization
                                                  validation

  ADV-10                  Scheduled tasks and     External and
                          resource references     application resource
                                                  assessment

  ADV-11                  Migration performance   Compare source and
                          comparison              target behavior

  ADV-12                  Traditional WAS to      Runtime modernization
                          Liberty migration       
                          assessment              

  ADV-13                  Partial migration       Recovery planning and
                          recovery                execution

  ADV-14                  Full production         Enterprise change
                          migration rehearsal     execution
  -----------------------------------------------------------------------

------------------------------------------------------------------------

# 4. FINAL MEGA PROJECT -- DIGISTACK BANK ENTERPRISE MIGRATION

**Project status:** Mandatory final practical examination.

## 4.1 Project requirement

DigiStack Bank currently runs its Internet Banking applications on an
older WebSphere environment. The infrastructure team has prepared new
servers and the bank wants to migrate its middleware platform with
minimum downtime and no loss of committed banking transactions.

The learner will act as the senior WebSphere migration administrator
responsible for assessment, planning, execution, testing, cutover,
rollback and handover.

## 4.2 Source environment

  -----------------------------------------------------------------------
  Component                           Source configuration
  ----------------------------------- -----------------------------------
  Product                             WebSphere ND 8.5.5 (training
                                      scenario; exact fix pack to be
                                      selected)

  Operating System                    RHEL 7 (subject to compatibility
                                      validation)

  DMGR                                VM-SRC-01

  Cell                                DigiBankCell01

  Node 1                              VM-SRC-02 / Node01

  Node 2                              VM-SRC-03 / Node02

  JVMs                                JVM01, JVM02, JVM03, JVM04

  Database                            Oracle

  Messaging                           IBM MQ

  Web Server                          IBM HTTP Server

  Directory Service                   LDAP
  -----------------------------------------------------------------------

## 4.3 Target environment

  Component           Target configuration
  ------------------- ----------------------------
  Product             WebSphere ND 9.0.5.28
  Operating System    RHEL / Rocky Linux 8.x
  DMGR                VM-TGT-01
  Cell                DigiBankTargetCell01
  Node 1              VM-TGT-02 / Node01
  Node 2              VM-TGT-03 / Node02
  JVMs                JVM01, JVM02, JVM03, JVM04
  Database            Oracle
  Messaging           IBM MQ
  Web Server          IBM HTTP Server
  Directory Service   LDAP

> This is an illustrative training topology. Source and target versions,
> OS levels, Java levels, database drivers, MQ versions and application
> requirements must be checked against IBM and vendor compatibility
> documentation before implementation. The target cell is a separately
> identified cell; do not assume that a source cell can simply be copied
> onto the target.

## 4.4 Applications to migrate

  Application                Business function
  -------------------------- -------------------------
  DigiStackLogin.ear         Customer authentication
  DigiStackAccount.ear       Account information
  DigiStackTransfer.ear      Fund transfer
  DigiStackBeneficiary.ear   Beneficiary management
  DigiStackTransaction.ear   Transaction history

## 4.5 Mega project -- 12 execution stages

  -----------------------------------------------------------------------
  Stage                   Project activity        Main output
  ----------------------- ----------------------- -----------------------
  01                      Requirement gathering   Project plan
                          and project planning    

  02                      Source environment      Source inventory
                          discovery               

  03                      Compatibility and       Assessment report
                          dependency assessment   

  04                      Target environment      Readiness report
                          preparation             

  05                      WebSphere configuration Migration results
                          migration               

  06                      DMGR, node and cluster  Target topology
                          preparation             

  07                      Application migration   Application deployment
                                                  report

  08                      JDBC, JMS, MQ, SSL and  Integration validation
                          security configuration  

  09                      IHS and load balancer   Traffic routing
                          configuration           validation

  10                      Functional, integration Test evidence and UAT
                          and performance testing sign-off

  11                      Production cutover and  Cutover report
                          rollback                

  12                      Monitoring,             Final operations
                          documentation and       handover
                          handover                
  -----------------------------------------------------------------------

## 4.6 Mega project failure scenarios

The learner must reproduce and troubleshoot these failures in a
controlled lab:

1.  DMGR does not start.
2.  Node Agent cannot connect to DMGR.
3.  Node synchronization fails.
4.  Application fails to deploy.
5.  JDBC connection fails.
6.  IBM MQ connection fails.
7.  SSL handshake fails.
8.  IHS returns HTTP 503.
9.  Customer session disappears.
10. Application response time increases.
11. Migration is partially completed.
12. Target environment fails during cutover.

For every scenario, document:

-   Symptom.
-   Business impact.
-   Relevant logs.
-   Root cause.
-   Corrective action.
-   Validation steps.
-   Prevention measures.

## 4.7 Final project deliverables

-   Source environment architecture.
-   Target environment architecture.
-   Migration assessment.
-   Compatibility report.
-   Application dependency matrix.
-   Migration runbook.
-   Backup and recovery evidence.
-   Migration execution logs.
-   Target configuration report.
-   Application deployment evidence.
-   JDBC/JMS/SSL validation.
-   Banking UAT report.
-   Production cutover plan.
-   Rollback plan.
-   Final migration report.
-   Operations handover document.

------------------------------------------------------------------------

# 5. LAB INFRASTRUCTURE

The learner's existing lab environment can be reused for target-side
exercises.

  VM                  Proposed purpose
  ------------------- ---------------------------------------
  VM-1                Target DMGR
  VM-2                Target Application Node 01
  VM-3                Target Application Node 02
  VM-4 (additional)   Isolated source WebSphere environment
  VM-5 (optional)     Database, MQ or IHS testing

### Existing training environment

-   WebSphere ND 9.0.5.28.
-   Java 8.
-   RHEL 8.10.
-   VM-1 hosting DMGR.
-   VM-2 and VM-3 hosting application profiles.
-   DigiStack Bank sample application.

### Lab safety rules

1.  Never experiment on an important environment without a verified
    backup.
2.  Take VMware snapshots before major migration exercises.
3.  Keep source and target backups separately.
4.  Do not delete the source environment immediately after migration.
5.  Do not permanently disable firewalls or SELinux as a production
    workaround.
6.  Do not perform a real database cutover without transaction
    consistency and recovery planning.
7.  Keep an execution log for every lab.
8.  Verify the supported migration path before running IBM migration
    utilities.

If a separate source VM is unavailable, use an isolated source
installation/profile where the product and operating system support it.
Keep ports, directories and configuration separate.

------------------------------------------------------------------------

# 6. STANDARD TEACHING FORMAT FOR EVERY LESSON AND LAB

Every lesson and lab will follow this structure:

1.  **Lab objective** -- What will we achieve?
2.  **Banking scenario** -- Why does DigiStack Bank need it?
3.  **Basic theory** -- Explain the concept in simple English.
4.  **Why it is required** -- Explain the business and technical reason.
5.  **Architecture** -- Show which server and component are involved.
6.  **Pre-checks** -- Identify prerequisites and backups.
7.  **Step-by-step execution** -- Linux commands, Admin Console and
    scripts.
8.  **Expected output** -- Explain what successful execution looks like.
9.  **Behind-the-scenes explanation** -- Explain what WebSphere does.
10. **Failure scenarios** -- Explain common errors and recovery.
11. **Production best practices** -- Explain how to handle the task
    safely.
12. **Interview questions** -- Include senior-level questions and
    answers.
13. **Completion checklist** -- Verify that the lab is actually
    completed.

### Teaching principles

-   Start from absolute beginner level.
-   Use simple English and short sentences.
-   Explain one concept at a time.
-   Do not assume developer knowledge.
-   Explain technical terms before using them.
-   Use banking examples throughout.
-   Explain WHY, not only HOW.
-   Include diagrams and command examples where useful.
-   Do not skip prerequisites.
-   Do not mark a lab complete until it has been executed and verified.

------------------------------------------------------------------------

# 7. COURSE COMPLETION CHECKLIST

Use this checklist to track practical competency.

-   [ ] Explain different types of WebSphere migration.
-   [ ] Collect and document source environment inventory.
-   [ ] Perform compatibility and dependency assessment.
-   [ ] Prepare source and target environments.
-   [ ] Execute applicable WASPreUpgrade and WASPostUpgrade procedures.
-   [ ] Understand migration of DMGR and application profiles.
-   [ ] Configure target nodes and clusters.
-   [ ] Migrate applications and deployment configurations.
-   [ ] Configure JDBC and database connectivity.
-   [ ] Configure JMS and IBM MQ integrations.
-   [ ] Configure SSL and security.
-   [ ] Configure IHS and WebSphere Plugin.
-   [ ] Perform application and banking transaction validation.
-   [ ] Execute production cutover.
-   [ ] Execute rollback procedures.
-   [ ] Troubleshoot migration failures.
-   [ ] Prepare migration runbooks and handover documents.
-   [ ] Explain migration architecture in senior-level interviews.

------------------------------------------------------------------------

# 8. PROGRESS TRACKING

Track theory and practical completion separately.

  Phase                          Theory lessons   Core labs Theory status   Lab status
  ---------------------------- ---------------- ----------- --------------- -------------
  Phase 1 -- Fundamentals                     5           6 Not Started     Not Started
  Phase 2 -- Architecture                     5           6 Not Started     Not Started
  Phase 3 -- Assessment                       5           8 Not Started     Not Started
  Phase 4 -- Migration Tools                  5           9 Not Started     Not Started
  Phase 5 -- Execution                        5           8 Not Started     Not Started
  Phase 6 -- Production                       5           8 Not Started     Not Started
  Final Mega Project                        ---           1 Not Started     Not Started

**Overall target:** 30 theory lessons + 45 core labs + 14 advanced
labs + 1 final enterprise migration project.

------------------------------------------------------------------------

# 9. OFFICIAL IBM LEARNING REFERENCES

Use official IBM documentation as the primary reference for supported
migration paths and command syntax.

-   [IBM WebSphere Application Server Traditional
    Documentation](https://www.ibm.com/docs/en/was-nd)
-   [IBM WebSphere Migration
    Documentation](https://www.ibm.com/docs/en/websphere-hybrid)
-   [IBM WebSphere Migration
    Toolkit](https://www.ibm.com/support/pages/websphere-application-server-migration-toolkit)
-   [IBM WebSphere Application Server
    Support](https://www.ibm.com/support/pages/websphere-application-server)

Always select documentation matching the exact source and target
release.

------------------------------------------------------------------------

# 10. TRAINING STARTING POINT

**Current course starting point:** Phase 1 -- Lesson 1.

**Next lesson:** What is WebSphere Migration?

**Next practical lab:** LAB-01 -- Identify Source and Target
Environments.

**Expected outcome:** The learner can inspect an existing WebSphere
environment and explain what exists, what needs to move, and what must
be assessed before migration.

------------------------------------------------------------------------

## FINAL TRAINING RULE

The objective is not merely to learn WebSphere migration commands.

The objective is to become an independent senior WebSphere Migration
Administrator who can:

-   Understand an existing enterprise environment.
-   Plan a migration safely.
-   Execute the migration using supported procedures.
-   Validate every application and integration.
-   Troubleshoot failures.
-   Perform cutover and rollback.
-   Take ownership of the migration project from beginning to end.

**Project:** DigiStack Bank Enterprise Migration\
**Course:** IBM WebSphere Migration -- Zero to Pro Masterclass\
**Status:** Training roadmap baseline
