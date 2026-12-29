# Ansible for WebSphere Middleware Administrators

## Zero-to-Pro Master Course --- 90 Days

**Target role:** Senior WebSphere Middleware Administrator\
**Training perspective:** Senior Middleware Automation Architect with
extensive enterprise and banking production experience\
**Duration:** 90 days\
**Daily commitment:** Approximately 2 hours\
**Primary objective:** Learn Ansible from a WebSphere middleware
administrator's point of view, become capable of independently
automating routine and complex middleware operations, prepare for
senior-level interviews, and integrate Ansible with Jenkins.

------------------------------------------------------------------------

## 1. Course Objectives

By the end of this course, you should be able to:

-   Explain Ansible architecture and how it works.
-   Configure a secure Ansible control node and managed nodes.
-   Build inventories for multiple middleware environments.
-   Write, execute, troubleshoot and maintain Ansible playbooks.
-   Build reusable roles and enterprise automation projects.
-   Secure automation credentials using Ansible Vault.
-   Automate WebSphere ND operations through supported command-line
    tools and `wsadmin`.
-   Automate application deployment, validation and controlled rollback.
-   Automate IBM HTTP Server (IHS) and WebSphere plug-in file
    distribution and validation.
-   Collect middleware health and diagnostic evidence.
-   Design safe production automation with approvals, prechecks, serial
    execution and postchecks.
-   Execute Ansible playbooks through Jenkins pipelines.
-   Explain real banking middleware automation use cases in senior-level
    interviews.

> **Important:** Ansible orchestrates tasks and invokes the appropriate
> tools. It does not replace WebSphere, `wsadmin`, the WebSphere
> administrative console, IHS or the WebSphere plug-in. Exact commands,
> paths, permissions and supported procedures must be validated against
> the installed WebSphere/IHS version and the bank's standards.

------------------------------------------------------------------------

## 2. DigiStack Bank Training Environment

The entire course uses one continuous fictional banking production
story: **DigiStack Bank**.

### WebSphere lab topology

  Machine                Components
  ---------------------- -----------------------------------
  VM1                    IBM HTTP Server (IHS)
  VM2                    Deployment Manager (DMGR) + Node1
  VM3                    Node2
  Separate VM            Ansible Control Node
  Jenkins server/agent   Introduced in Module 18

### Software and platform

-   IBM WebSphere Application Server Network Deployment: 9.0.5.28
-   IBM HTTP Server: 9.0.5.28
-   IBM Java: Java 8
-   Operating system: RHEL 8 / Rocky Linux 8
-   WebSphere cluster: two application-server members
-   Database: PostgreSQL (lab version as installed)
-   Messaging: IBM MQ 9.x
-   Monitoring concepts: PMI, TPV, Prometheus, Grafana and ELK
-   Automation: Ansible
-   CI/CD orchestration: Jenkins

### Banking workloads

1.  **Payment services:** UPI, card and money-transfer transactions with
    latency-sensitive processing.
2.  **Customer portal:** Internet banking and customer dashboards with
    high traffic during salary days.

### Lab safety

-   Use lab systems for hands-on exercises unless an approved production
    change exists.
-   Never place real passwords, private keys or customer information in
    Git.
-   Do not blindly restart all production JVMs.
-   Use backups, prechecks, approvals, controlled execution, health
    checks and rollback plans.
-   Validate commands and paths before running them; WebSphere profiles
    and installation layouts can differ.
-   Treat heap dumps and thread dumps as potentially sensitive and large
    files. Check authorization, disk capacity and secure storage before
    collecting them.

------------------------------------------------------------------------

# 3. Day-by-Day Syllabus

## Module 1 --- Ansible Fundamentals (Days 1--4)

**Goal:** Understand Ansible from absolute zero.

  -----------------------------------------------------------------------
  Day                                 Lesson
  ----------------------------------- -----------------------------------
  1                                   What Is Ansible? Why Does a
                                      WebSphere Administrator Need It?

  2                                   Ansible Architecture --- Control
                                      Node, Managed Nodes and How Ansible
                                      Works

  3                                   Agentless Architecture, SSH, Python
                                      and Ansible Internal Execution

  4                                   Installing Ansible on RHEL/Rocky
                                      Linux 8 --- First-Time Setup
  -----------------------------------------------------------------------

**Module outcome:** Explain Ansible's purpose and architecture, and
prepare the initial control node.

## Module 2 --- Linux and SSH for Ansible (Days 5--8)

**Goal:** Understand secure communication between the Ansible control
node and middleware servers.

  -----------------------------------------------------------------------
  Day                                 Lesson
  ----------------------------------- -----------------------------------
  5                                   Linux Users, Groups, Permissions
                                      and Sudo for Middleware Automation

  6                                   SSH Fundamentals --- Password
                                      Authentication vs SSH Key
                                      Authentication

  7                                   Configure Passwordless SSH Between
                                      Ansible Control Node and WebSphere
                                      VMs

  8                                   Configure Ansible Service Account
                                      and Secure Remote Execution
  -----------------------------------------------------------------------

**Module outcome:** Establish controlled SSH connectivity to VM1, VM2
and VM3 using an appropriately privileged automation account.

## Module 3 --- Inventory and Configuration (Days 9--12)

**Goal:** Manage middleware servers and environments centrally.

  Day   Lesson
  ----- -------------------------------------------------------------
  9     Understanding Ansible Configuration --- `ansible.cfg`
  10    Understanding Inventory --- Static Inventory and INI Format
  11    YAML Inventory, Groups, Child Groups and Host Variables
  12    Production Inventory Design --- DEV, SIT, UAT, PROD and DR

**Module outcome:** Build a clear inventory structure that separates
environments, middleware tiers and host-specific settings.

## Module 4 --- Ansible Ad-hoc Commands (Days 13--16)

**Goal:** Execute remote Linux and middleware administration checks.

  -----------------------------------------------------------------------
  Day                                 Lesson
  ----------------------------------- -----------------------------------
  13                                  Understanding Ad-hoc Commands and
                                      Ansible Command Structure

  14                                  `ping`, `command`, `shell` and
                                      `raw` Modules

  15                                  `file`, `copy`, `fetch`, `service`
                                      and `package` Modules

  16                                  Production Lab --- Execute Health
                                      Checks Across All WebSphere Servers
  -----------------------------------------------------------------------

**Module outcome:** Run controlled remote checks and understand when
each common module is appropriate.

## Module 5 --- Ansible Playbooks (Days 17--21)

**Goal:** Write repeatable automation playbooks.

  Day   Lesson
  ----- ---------------------------------------------------------
  17    What Is a Playbook? YAML Fundamentals
  18    Understanding Plays, Tasks, Modules and Execution Flow
  19    Write Your First Ansible Playbook
  20    Become, Remote User, Execution Order and Error Handling
  21    Production Lab --- Automate Middleware Server Prechecks

**Module outcome:** Create and execute readable playbooks for routine
middleware prechecks.

## Module 6 --- Variables, Facts and Conditionals (Days 22--26)

**Goal:** Build automation that adapts to host and environment
information.

  -----------------------------------------------------------------------
  Day                                 Lesson
  ----------------------------------- -----------------------------------
  22                                  Ansible Variables --- Define and
                                      Use Variables

  23                                  Variable Precedence and Variable
                                      Scope

  24                                  Ansible Facts --- Discover CPU,
                                      Memory, OS and Disk Information

  25                                  Conditionals --- `when`,
                                      `failed_when` and `changed_when`

  26                                  Production Lab --- Automatically
                                      Identify Unhealthy WebSphere
                                      Servers
  -----------------------------------------------------------------------

**Module outcome:** Use variables, facts and conditions to make
playbooks reusable and responsive to server state.

## Module 7 --- Loops, Handlers and Templates (Days 27--31)

**Goal:** Automate repeated tasks and controlled configuration changes.

  -----------------------------------------------------------------------
  Day                                 Lesson
  ----------------------------------- -----------------------------------
  27                                  Ansible Loops --- Automate Tasks
                                      Across Multiple Items

  28                                  Handlers --- Restart Services Only
                                      When Required

  29                                  Jinja2 Templates --- Generate
                                      Configuration Files

  30                                  Register, Blocks, Rescue and Always

  31                                  Production Lab --- Automate Linux
                                      Configuration and Service
                                      Management
  -----------------------------------------------------------------------

**Module outcome:** Build automation that handles repeated work,
templates and failures while avoiding unnecessary changes.

## Module 8 --- Ansible Roles and Enterprise Project Structure (Days 32--36)

**Goal:** Organize automation into reusable components.

  -----------------------------------------------------------------------
  Day                                 Lesson
  ----------------------------------- -----------------------------------
  32                                  What Are Ansible Roles and Why Are
                                      They Required?

  33                                  Role Directory Structure ---
                                      `tasks`, `handlers`, `defaults`,
                                      `vars` and `templates`

  34                                  Create Your First Reusable Ansible
                                      Role

  35                                  Role Dependencies, Tags and Role
                                      Execution

  36                                  Production Lab --- Build a Reusable
                                      Middleware Administration
                                      Automation Project
  -----------------------------------------------------------------------

**Module outcome:** Create a maintainable Ansible project with reusable
roles for middleware administration.

## Module 9 --- Ansible Vault and Security (Days 37--40)

**Goal:** Protect credentials and sensitive automation data.

  -----------------------------------------------------------------------
  Day                                 Lesson
  ----------------------------------- -----------------------------------
  37                                  Production Automation Security ---
                                      Users, Permissions and Credentials

  38                                  Ansible Vault --- Encrypt and
                                      Decrypt Sensitive Information

  39                                  Vault Password Files, Variables and
                                      Secure Execution

  40                                  Production Lab --- Securely
                                      Automate WebSphere Administrative
                                      Operations
  -----------------------------------------------------------------------

**Module outcome:** Protect secrets and execute automation without
exposing passwords in source control or logs.

## Module 10 --- WebSphere Automation Fundamentals (Days 41--46)

**Goal:** Apply Ansible to everyday WebSphere administration.

  Day   Lesson
  ----- --------------------------------------------------------------
  41    How Ansible Is Used in Real WebSphere Banking Production
  42    WebSphere Directory Structure, Profiles and Server Locations
  43    Execute `wsadmin` Scripts Through Ansible
  44    Automate WebSphere Configuration File Backup and Validation
  45    Automate WebSphere Process, Port and Filesystem Checks
  46    Production Lab --- Build a WebSphere Health-Check Playbook

**Module outcome:** Use Ansible to orchestrate WebSphere administration
tools and build a repeatable health-check workflow.

## Module 11 --- WebSphere ND Automation (Days 47--52)

**Goal:** Automate controlled WebSphere Network Deployment operations.

  -----------------------------------------------------------------------
  Day                                 Lesson
  ----------------------------------- -----------------------------------
  47                                  Automate DMGR Start, Stop and
                                      Status Verification

  48                                  Automate Node Agent Start, Stop and
                                      Status Verification

  49                                  Automate Application Server JVM
                                      Start and Stop

  50                                  Automate WebSphere Cluster Member
                                      Operations

  51                                  Automate Node Synchronization and
                                      Configuration Validation

  52                                  Production Lab --- Troubleshoot
                                      WebSphere Cluster Member Failure
                                      Using Ansible
  -----------------------------------------------------------------------

**Module outcome:** Build controlled automation for DMGR, node agents,
JVMs, cluster members and synchronization.

## Module 12 --- WebSphere Application Deployment Automation (Days 53--57)

**Goal:** Automate application deployment, validation and recovery.

  -----------------------------------------------------------------------
  Day                                 Lesson
  ----------------------------------- -----------------------------------
  53                                  WebSphere Application Deployment
                                      Architecture and `wsadmin`
                                      Automation

  54                                  Automate EAR File Deployment Using
                                      Ansible

  55                                  Automate Application Update and
                                      Deployment Properties

  56                                  Automate Application Verification
                                      and Rollback

  57                                  Production Lab --- Automate
                                      DigiStack Bank Internet Banking
                                      Deployment
  -----------------------------------------------------------------------

**Module outcome:** Create a controlled application deployment workflow,
including prechecks, deployment, verification and a tested rollback
approach.

## Module 13 --- IHS and WebSphere Plugin Automation (Days 58--62)

**Goal:** Automate the frontend-to-backend WebSphere request path.

  -----------------------------------------------------------------------
  Day                                 Lesson
  ----------------------------------- -----------------------------------
  58                                  Automating IBM HTTP Server
                                      Administration Using Ansible

  59                                  Automate `plugin-cfg.xml` Backup
                                      and Distribution

  60                                  Automate Plugin Configuration and
                                      Permission Validation

  61                                  Automate IHS Restart and Backend
                                      Connectivity Verification

  62                                  Production Lab --- Troubleshoot
                                      IHS-to-WebSphere Connectivity
                                      Failure
  -----------------------------------------------------------------------

**Module outcome:** Automate safe plugin file backup, distribution and
validation, and verify IHS-to-WebSphere connectivity. Distinguish plugin
generation, propagation and manual distribution.

## Module 14 --- WebSphere Performance Automation (Days 63--67)

**Goal:** Automate performance evidence collection and prepare it for
analysis.

  -----------------------------------------------------------------------
  Day                                 Lesson
  ----------------------------------- -----------------------------------
  63                                  Automate CPU, Memory, Disk and JVM
                                      Monitoring

  64                                  Automate WebSphere GC Log
                                      Collection and Analysis Preparation

  65                                  Automate Thread Dump Collection and
                                      Investigation Preparation

  66                                  Automate Heap Dump Collection and
                                      Diagnostic Evidence Gathering

  67                                  Production Lab --- Automate
                                      Evidence Collection During a JVM
                                      Performance Incident
  -----------------------------------------------------------------------

**Module outcome:** Collect relevant diagnostic evidence safely and
prepare it for analysis with tools such as IBM Thread and Monitor Dump
Analyzer, MAT and GCMV.

## Module 15 --- Production Incident Automation (Days 68--72)

**Goal:** Use automation to support structured production incident
response.

  -----------------------------------------------------------------------
  Day                                 Lesson
  ----------------------------------- -----------------------------------
  68                                  Production Incident Automation ---
                                      Design and Troubleshooting Approach

  69                                  Disk Full Incident --- Automated
                                      Detection and Evidence Collection

  70                                  JVM Down or Hung Incident ---
                                      Detection and Controlled Recovery

  71                                  Application Slow Response ---
                                      Automated Middleware Health Checks

  72                                  Production Lab --- Troubleshoot a
                                      Complete DigiStack Bank Middleware
                                      Incident
  -----------------------------------------------------------------------

**Module outcome:** Design incident workflows that detect problems,
gather evidence, support approved recovery and verify service
restoration.

## Module 16 --- Enterprise Middleware Automation (Days 73--77)

**Goal:** Design safe, reusable automation for multiple environments.

  -----------------------------------------------------------------------
  Day                                 Lesson
  ----------------------------------- -----------------------------------
  73                                  Enterprise Ansible Project
                                      Architecture and Best Practices

  74                                  Multi-Environment Automation ---
                                      DEV, SIT, UAT, PROD and DR

  75                                  Idempotency, Check Mode, Diff Mode
                                      and Safe Execution

  76                                  Serial Execution, Rolling
                                      Operations and Failure Handling

  77                                  Production Lab --- Design a Safe
                                      WebSphere Cluster Maintenance
                                      Workflow
  -----------------------------------------------------------------------

**Module outcome:** Build production-conscious workflows using
environment separation, idempotency, controlled concurrency, approvals
and failure handling.

## Module 17 --- Advanced Ansible Concepts (Days 78--81)

**Goal:** Troubleshoot and optimize enterprise Ansible automation.

  -----------------------------------------------------------------------
  Day                                 Lesson
  ----------------------------------- -----------------------------------
  78                                  Ansible Collections, Modules and
                                      Plugins

  79                                  Ansible Debugging, Verbosity, Logs
                                      and Failed Playbook Troubleshooting

  80                                  Ansible Performance, Parallelism,
                                      Forks and Execution Optimization

  81                                  Production Lab --- Troubleshoot and
                                      Optimize a Complex Middleware
                                      Automation Project
  -----------------------------------------------------------------------

**Module outcome:** Diagnose automation failures, use collections
appropriately and improve execution efficiency.

## Module 18 --- Jenkins + Ansible + WebSphere CI/CD Integration (Days 82--90)

**Goal:** Execute Ansible playbooks through Jenkins and build an
end-to-end middleware automation pipeline.

  -----------------------------------------------------------------------
  Day                                 Lesson
  ----------------------------------- -----------------------------------
  82                                  Jenkins Fundamentals ---
                                      Architecture, Controller, Agents,
                                      Jobs and Pipelines

  83                                  Install and Configure Jenkins for
                                      Middleware Automation

  84                                  Integrate Jenkins with Ansible ---
                                      Execute Playbooks from Jenkins

  85                                  Jenkins Credentials, SSH Keys and
                                      Ansible Vault Integration

  86                                  Build Jenkins Pipelines for
                                      WebSphere Health Checks and Server
                                      Operations

  87                                  Automate WebSphere EAR Deployment
                                      and IHS Plugin Distribution Through
                                      Jenkins

  88                                  Production Approval, Rolling
                                      Deployment, Health Verification and
                                      Rollback

  89                                  Jenkins-Ansible Troubleshooting ---
                                      Failed Pipelines, Logs and Recovery

  90                                  Final Project --- Complete
                                      DigiStack Bank Jenkins + Ansible +
                                      WebSphere Production Automation
  -----------------------------------------------------------------------

**Module outcome:** Build and explain an end-to-end
Jenkins-to-Ansible-to-WebSphere workflow with secure credentials,
approval gates, deployment validation and controlled rollback.

------------------------------------------------------------------------

# 4. Final Capstone Project --- DigiStack Bank

At the end of Day 90, build a practical automation project that
demonstrates the skills from the entire course.

## Business scenario

DigiStack Bank is preparing a new Internet Banking application release.
The middleware team must perform prechecks, obtain approval, deploy the
application, validate the WebSphere cluster and confirm that IHS can
route requests to the application.

## Required workflow

1.  Jenkins receives or starts a deployment request.
2.  Jenkins checks out the Ansible project from source control.
3.  Jenkins runs Ansible prechecks.
4.  Ansible checks target availability, disk space, required processes,
    ports and application health.
5.  Jenkins waits for authorized production approval.
6.  Jenkins executes the deployment playbook.
7.  Ansible invokes the appropriate `wsadmin` automation to deploy the
    EAR.
8.  The deployment is performed using a controlled cluster-member
    strategy.
9.  Ansible validates application state and node synchronization as
    applicable.
10. Ansible backs up, distributes and validates the required
    `plugin-cfg.xml` file using the lab's IHS management model.
11. IHS-to-WebSphere connectivity and application health are verified.
12. If validation fails, the approved rollback procedure is executed.
13. Jenkins publishes execution results and a deployment report.

## Capstone deliverables

-   Ansible project directory structure.
-   Environment-specific inventory.
-   Reusable Ansible roles.
-   Secure variables and Vault configuration.
-   WebSphere health-check playbook.
-   WebSphere start/stop and cluster-operation playbooks.
-   EAR deployment and validation playbooks.
-   IHS plugin backup and distribution playbooks.
-   Diagnostic evidence-collection playbooks.
-   Jenkinsfile and pipeline stages.
-   Approval and credential-handling design.
-   Rollback workflow.
-   Execution documentation and troubleshooting guide.

------------------------------------------------------------------------

# 5. Mandatory Teaching Rules

Use these rules throughout all 18 modules and 90 days.

1.  Follow this syllabus exactly.
2.  Preserve module numbers, day numbers and lesson titles.
3.  Teach one lesson at a time.
4.  Never skip, reorder, merge or automatically advance lessons.
5.  Wait for the learner to say **Next Lesson**.
6.  Use very simple English and explain new technical terms.
7.  Teach from a WebSphere Middleware Administrator's point of view.
8.  Continue one connected DigiStack Bank production story across all
    modules.
9.  Explain why a command, module, variable, task or playbook is needed.
10. Show complete practical commands and YAML examples.
11. Explain important playbook lines one by one.
12. Show directory structures, configuration files and expected outputs.
13. Explain what happens internally when Ansible executes a task.
14. Include real-world production incidents and troubleshooting.
15. Include practical labs using the three-VM WebSphere topology.
16. Include safe execution, approvals, backups, validation and rollback.
17. Distinguish lab exercises from production change procedures.
18. Include senior-level interview questions and answers.
19. End each lesson with a knowledge check.
20. At the end of every module, prepare a detailed handover for the next
    module.

## Required lesson teaching format

Every lesson should follow this structure:

1.  DigiStack Bank story continuation.
2.  Production situation and business impact.
3.  Problem explained in simple English.
4.  Technical concept from zero.
5.  Why a WebSphere administrator needs this concept.
6.  Architecture or execution flow.
7.  Directory structure and configuration files.
8.  Complete commands or playbook.
9.  Important lines explained step by step.
10. Execution procedure and expected output.
11. Common errors and troubleshooting.
12. Production best practices and safety.
13. Hands-on lab.
14. Senior-level interview questions and answers.
15. Short knowledge check.
16. Production handover summary.

------------------------------------------------------------------------

# 6. Module-to-Module Story Continuity

Each module will be taught in a separate ChatGPT conversation.

At the end of every module, generate a handover document containing:

-   DigiStack Bank story so far.
-   Production events and incidents.
-   Concepts completed.
-   Commands and playbooks created.
-   Files and directory structures created.
-   Lab environment changes.
-   Problems encountered and solutions.
-   Current infrastructure status.
-   Pending work.
-   Technical decisions that must remain unchanged.
-   Exact point where the next module must continue.

In the next module's new chat, provide:

1.  The Master Instructions.
2.  The next module prompt.
3.  The previous module's handover document.

Do not restart the story or repeat completed lessons.

------------------------------------------------------------------------

# 7. Final Learning Objective

The objective of this 90-day course is to develop the practical
knowledge and confidence to work as a senior-level WebSphere Middleware
Administrator who can independently:

-   Handle daily WebSphere administration.
-   Design and troubleshoot Ansible automation.
-   Automate WebSphere ND, IHS and plugin operations.
-   Automate application deployments and controlled rollback.
-   Collect and organize performance diagnostic evidence.
-   Respond to middleware production incidents.
-   Design reusable enterprise automation.
-   Integrate Jenkins with Ansible.
-   Build and operate controlled middleware CI/CD pipelines.
-   Explain the architecture, decisions, risks and troubleshooting
    approach during senior-level interviews.

**Training principle:** Do not learn only to memorize commands. Learn to
understand the production problem, investigate it, choose the correct
tool, automate safely, verify the result and explain the outcome
independently.

**Start with Module 1, Day 1 only. Continue to the next lesson only when
the learner says "Next Lesson".**
