
# WebSphere ND Clustering – Master Syllabus
## Beginner to Expert | WebSphere ND 9.0.5.28

**Project:** DigiStack Bank  
**Course:** WebSphere Application Server Network Deployment – Clustering  
**Target:** Senior WebSphere Administrator Level  
**Learning Method:** Theory + Practical Labs + Production Scenarios + Interview Preparation

---

# 1. Course Objective

The objective of this course is to master IBM WebSphere ND clustering from beginner to expert level.

By the end of this course, I should be able to:

- Understand WebSphere clustering architecture.
- Create and manage clusters independently.
- Configure cluster members across multiple nodes.
- Configure load balancing and failover.
- Configure session affinity and session replication.
- Deploy enterprise applications to clusters.
- Configure JDBC and connection pools.
- Troubleshoot production cluster issues.
- Perform rolling restarts and maintenance.
- Monitor and tune JVM performance.
- Automate WebSphere administration using wsadmin and Ansible.
- Prepare backup, recovery and disaster recovery procedures.
- Independently manage WebSphere ND clusters in a banking production environment.

---

# 2. Learning Environment

## WebSphere Environment

| Component | Configuration |
|---|---|
| WebSphere Version | ND 9.0.5.28 |
| Java | Java 8 |
| Operating System | RHEL / Rocky Linux 8.x |
| Installation Path | /apps/IBM/WebSphere/AppServer |
| Application | DigiStack Bank |
| Database | PostgreSQL |
| Messaging | IBM MQ |
| Virtualization | VMware Workstation |
| Automation | Ansible |
| Administration | WebSphere Admin Console and wsadmin |

## Lab Infrastructure

| VM | Role | Components |
|---|---|---|
| VM-1 | DMGR | Deployment Manager |
| VM-2 | Application Node 1 | Node Agent + Server01 + Server02 |
| VM-3 | Application Node 2 | Node Agent + Server03 + Server04 |

## Target Cluster

**Cluster Name:** DigiBankCluster01

| Node | Cluster Members |
|---|---|
| DigiNode01 | Server01, Server02 |
| DigiNode02 | Server03, Server04 |

**Total Cluster Members:** 4

Note: The exact profile and node names will be aligned with the existing lab environment before execution.

---

# 3. Course Progress Overview

| Level | Lessons | Labs | Theory Progress |
|---|---:|---:|---|
| Beginner | 6 | 7 | 6/6 Completed |
| Advanced | 10 | 10 | 0/10 Completed |
| Expert | 8 | 8 | 0/8 Completed |
| **Total** | **24** | **25** | **6/24 Completed** |

Important:

- Theory completion and practical lab completion are tracked separately.
- A lab is complete only after execution and validation.
- The final capstone project combines all lessons and labs.

---

# LEVEL 1 – BEGINNER
## WebSphere Clustering Foundation

**Lessons:** 6  
**Practical Labs:** 7  
**Objective:** Understand WebSphere clustering and learn to create and operate a basic cluster.

## Lesson 1 – WebSphere Clustering Fundamentals

### Topics

- What is WebSphere clustering?
- Why do we need clustering?
- What is a JVM?
- What is an Application Server?
- What is a Cluster Member?
- What is horizontal clustering?
- What is vertical clustering?
- What is hybrid clustering?
- Why do banking applications need clustering?

### Lab B01 – Explore WebSphere Architecture

Tasks:

- Log in to WebSphere Admin Console.
- Identify the Cell.
- Identify DMGR.
- Identify Nodes.
- Identify Node Agents.
- Identify Application Servers.
- Identify JVM names.
- Explore profile directories.
- Explore configuration repositories.

Commands:

```bash
./serverStatus.sh -all
ps -ef | grep java
hostname
df -h
free -h
```

Expected Result:

Understand the existing WebSphere environment and explain the role of every major component.

Status: [ ] Not Started

---

## Lesson 2 – WebSphere Cluster Architecture

### Topics

- What is a Cell?
- What is a Node?
- What is DMGR?
- What is a Node Agent?
- What is a Managed Server?
- What is a Cluster Member?
- What is Node Federation?
- What is Configuration Synchronization?
- Difference between Save, Synchronize and Restart.
- What happens when DMGR or Node Agent goes down?

### Lab B02 – Node Federation and Communication

Tasks:

- Check whether VM-2 is federated.
- Check whether VM-3 is federated.
- Check Node Agent status.
- Test DMGR SOAP connectivity.
- Check required network ports.
- Perform node synchronization.
- Verify nodes in DMGR console.

Commands:

```bash
./addNode.sh dmgr01.example.com 8879
./startNode.sh
./stopNode.sh
```

Important:

Run `addNode.sh` only when the node is not already federated.

Expected Result:

Both application nodes communicate with DMGR and synchronize successfully.

Status: [ ] Not Started

---

## Lesson 3 – Cluster Creation

### Topics

- Cluster prerequisites.
- Node Groups.
- Cluster Templates.
- Cluster Member creation.
- Server ports.
- Cluster configuration.
- Cluster synchronization.

### Lab B03 – Create DigiBankCluster01

Tasks:

1. Log in to Admin Console.
2. Navigate to Servers.
3. Open Clusters.
4. Select WebSphere application server clusters.
5. Create DigiBankCluster01.
6. Select the appropriate node group.
7. Create the first cluster member.
8. Save configuration.
9. Synchronize nodes.

Expected Result:

DigiBankCluster01 is created successfully.

Status: [ ] Not Started

---

## Lesson 4 – Cluster Management

### Topics

- Starting cluster members.
- Stopping cluster members.
- Restarting cluster members.
- Starting the complete cluster.
- Stopping the complete cluster.
- Server lifecycle.
- Cluster status monitoring.

### Lab B04 – Add Cluster Members

Tasks:

- Add Server02 on VM-2.
- Add Server03 on VM-3.
- Add Server04 on VM-3.
- Verify unique ports.
- Synchronize nodes.
- Verify all four members.

Expected Result:

Four cluster members are configured.

Status: [ ] Not Started

### Lab B05 – Cluster Lifecycle Management

Tasks:

- Start individual JVMs.
- Stop individual JVMs.
- Restart individual JVMs.
- Start the complete cluster.
- Stop the complete cluster.
- Check server status.

Commands:

```bash
./startServer.sh server01
./stopServer.sh server01
./serverStatus.sh -all
```

Expected Result:

Manage individual cluster members and the complete cluster safely.

Status: [ ] Not Started

---

## Lesson 5 – Cluster Load Balancing

### Topics

- What is Load Balancing?
- What is IHS?
- What is WebSphere Plug-in?
- What is plugin-cfg.xml?
- How does request routing work?
- What is Round Robin?
- What is Weighted Round Robin?
- What is Session Affinity?
- Difference between Load Balancer and WebSphere Plug-in.
- How does WebSphere detect unavailable members?

### Lab B06 – Basic Load Balancing and Failover

Tasks:

- Deploy a simple test application.
- Configure or verify IHS and WebSphere Plug-in.
- Generate plugin-cfg.xml.
- Propagate plug-in configuration.
- Access application through IHS.
- Identify which JVM receives requests.
- Stop one cluster member.
- Test requests against remaining members.

Expected Result:

Understand how requests are routed to healthy cluster members.

Status: [ ] Not Started

---

## Lesson 6 – High Availability and Failover

### Topics

- What is High Availability?
- What is Failover?
- Difference between Load Balancing and Failover.
- JVM failure.
- Node Agent failure.
- DMGR failure.
- VM failure.
- IHS failure.
- Database failure.
- Session loss.
- RTO and RPO.

### Lab B07 – Basic HA and Recovery Testing

Tasks:

- Stop Server01.
- Verify remaining cluster members.
- Stop Node Agent.
- Check application server behavior.
- Stop DMGR.
- Check existing application server behavior.
- Restart components.
- Verify application availability.

Expected Result:

Understand how the WebSphere environment behaves during component failures.

Status: [ ] Not Started

---

# LEVEL 2 – ADVANCED
## Production Cluster Administration

**Lessons:** 10  
**Practical Labs:** 10  
**Objective:** Configure and troubleshoot production cluster features.

---

## Lesson 7 – Session Management

### Topics

- What is an HTTP Session?
- Why do banking applications need sessions?
- What is JSESSIONID?
- How does WebSphere maintain a session?
- Session timeout.
- Session invalidation.
- Session configuration.

### Lab A01 – Configure HTTP Session Management

Tasks:

- Understand session configuration.
- Configure session timeout.
- Test login and logout.
- Test browser inactivity.
- Check session behavior.
- Verify application session handling.

Expected Result:

Understand how WebSphere maintains a customer login session.

Status: [ ] Not Started

---

## Lesson 8 – Session Affinity

### Topics

- What is Sticky Session?
- What is Session Affinity?
- How does JSESSIONID work?
- How does the plug-in maintain affinity?
- What happens when the preferred JVM fails?
- Session Affinity versus Session Replication.

### Lab A02 – Configure Session Affinity

Tasks:

- Configure session affinity through the appropriate plug-in settings.
- Generate plug-in configuration.
- Propagate configuration.
- Test customer login.
- Observe routing behavior.
- Stop the preferred JVM.
- Verify subsequent requests.

Expected Result:

Understand how customers are routed to their preferred cluster member.

Status: [ ] Not Started

---

## Lesson 9 – Memory-to-Memory Session Replication

### Topics

- What is Session Replication?
- Why is replication needed?
- What is Primary and Backup?
- What is a Replication Domain?
- How does replication work?
- What happens when one JVM crashes?
- Replication limitations.

### Lab A03 – Configure Memory-to-Memory Replication

Tasks:

- Configure replication settings.
- Understand replication domains.
- Configure eligible session replication.
- Verify replication configuration.
- Log in to DigiStack Bank.
- Stop one JVM.
- Test session recovery on another member.

Expected Result:

Verify whether eligible replicated session data can be recovered after member failure.

Status: [ ] Not Started

---

## Lesson 10 – Database Session Persistence

### Topics

- What is Database Session Persistence?
- Why is it required?
- How does database-backed session storage work?
- Memory-to-Memory versus Database Persistence.
- Session database requirements.
- Session recovery.

### Lab A04 – Configure Database Session Persistence

Tasks:

- Understand session persistence requirements.
- Prepare the required database resources.
- Configure persistence settings.
- Test session storage.
- Test recovery behavior.
- Compare performance and recovery characteristics.

Expected Result:

Understand database-backed session persistence and its use cases.

Status: [ ] Not Started

---

## Lesson 11 – JVM Configuration and Tuning

### Topics

- JVM Heap.
- Initial Heap.
- Maximum Heap.
- Generic JVM Arguments.
- Environment Variables.
- Garbage Collection.
- GC Logging.
- JVM Restart Requirements.

### Lab A05 – JVM Configuration

Tasks:

- Configure initial heap.
- Configure maximum heap.
- Configure JVM arguments.
- Enable and inspect GC logs.
- Compare JVM resource usage.
- Check CPU and memory.
- Understand restart requirements.

Commands:

```bash
ps -ef | grep java
top
free -h
```

Expected Result:

Perform basic JVM configuration and resource analysis.

Status: [ ] Not Started

---

## Lesson 12 – Workload Management

### Topics

- What is WebSphere WLM?
- Why is WLM needed?
- WLM versus HTTP Plug-in Routing.
- Workload distribution.
- Cluster weights.
- EJB workload management.
- Workload monitoring.

### Lab A06 – Workload Management

Tasks:

- Explore WLM settings.
- Understand cluster member weights.
- Examine supported EJB invocation routing.
- Test workload distribution where applicable.
- Analyze behavior when a member is unavailable.

Expected Result:

Understand how WebSphere distributes work across eligible resources.

Status: [ ] Not Started

---

## Lesson 13 – Cluster Application Deployment

### Topics

- What is EAR?
- What is WAR?
- Application Deployment.
- Cluster Targeting.
- Module Mapping.
- Application Synchronization.
- Application Update.
- Application Startup.

### Lab A07 – Deploy DigiStackBank EAR

Tasks:

- Deploy DigiStackBank EAR.
- Target the application to DigiBankCluster01.
- Map application modules.
- Save configuration.
- Synchronize nodes.
- Start application.
- Verify application on multiple members.
- Perform application update.

Expected Result:

Successfully deploy and update an enterprise application on a cluster.

Status: [ ] Not Started

---

## Lesson 14 – Rolling Restart and Maintenance

### Topics

- What is Rolling Restart?
- Why do banks use Rolling Restart?
- Maintenance windows.
- Traffic draining.
- Member-by-member restart.
- Health verification.
- Rollback.

### Lab A08 – Perform Rolling Restart

Tasks:

- Check all cluster members.
- Confirm remaining capacity.
- Drain traffic from one member.
- Stop the member.
- Apply an approved change.
- Start the member.
- Verify health.
- Restore traffic.
- Repeat for other members.

Expected Result:

Perform controlled maintenance while keeping remaining members available.

Status: [ ] Not Started

---

## Lesson 15 – Cluster Monitoring and Troubleshooting

### Topics

- SystemOut.log.
- SystemErr.log.
- Native logs.
- JVM health.
- Thread pool.
- Connection pool.
- CPU and memory.
- Application startup failure.
- Hung JVM.
- Port connectivity.

### Lab A09 – Cluster Troubleshooting

Tasks:

- Monitor server logs.
- Check JVM status.
- Check CPU and memory.
- Check listening ports.
- Investigate application startup failure.
- Investigate a non-responsive JVM.
- Identify thread pool issues.
- Prepare troubleshooting evidence.

Commands:

```bash
./serverStatus.sh -all
ps -ef | grep java
ss -lntp
df -h
free -h
```

Expected Result:

Diagnose common application server and cluster problems.

Status: [ ] Not Started

---

## Lesson 16 – JDBC and Connection Pool Management

### Topics

- What is JDBC?
- What is a JDBC Provider?
- What is a DataSource?
- What is JNDI?
- What is an Authentication Alias?
- What is a Connection Pool?
- Minimum and Maximum Connections.
- Connection Timeout.
- Connection Leak.
- Cluster-wide DataSource Configuration.

### Lab A10 – Configure PostgreSQL JDBC

Tasks:

- Configure PostgreSQL JDBC driver.
- Create JDBC Provider.
- Create DataSource.
- Configure JNDI name.
- Configure authentication alias.
- Configure connection pool.
- Test database connection.
- Verify connectivity from cluster members.

Expected Result:

Configure database connectivity for the DigiStack Bank cluster.

Status: [ ] Not Started

---

# LEVEL 3 – EXPERT
## Senior Production WebSphere Administration

**Lessons:** 8  
**Practical Labs:** 8  
**Objective:** Handle complex production issues, architecture, performance, automation and DR.

---

## Lesson 17 – HAManager and Core Groups

### Topics

- What is HAManager?
- What is a Core Group?
- What is DefaultCoreGroup?
- What is Core Group Coordinator?
- Heartbeat.
- Membership Detection.
- Split Brain.
- HA Coordination.

### Lab E01 – Explore HAManager and Core Groups

Tasks:

- Explore DefaultCoreGroup.
- Check core group membership.
- Identify HA-related processes.
- Examine HA logs.
- Understand coordinator behavior.
- Observe membership changes.

Expected Result:

Understand WebSphere HA coordination.

Status: [ ] Not Started

---

## Lesson 18 – Advanced Failover

### Topics

- Advanced JVM Failures.
- Node Agent Failures.
- DMGR Failures.
- VM Failures.
- Network Failures.
- IHS Failures.
- Database Failures.
- Failure Detection and Recovery.

### Lab E02 – Advanced Failure Scenarios

Tasks:

1. Stop one JVM.
2. Stop one Node Agent.
3. Stop DMGR.
4. Shut down one application VM.
5. Stop IHS.
6. Stop PostgreSQL.
7. Simulate network communication failure.
8. Collect logs and analyze recovery.

Expected Result:

Diagnose failures across the complete banking platform.

Status: [ ] Not Started

---

## Lesson 19 – JVM Performance Tuning

### Topics

- Heap Analysis.
- Garbage Collection Analysis.
- Thread Dump.
- Heap Dump.
- CPU Analysis.
- Memory Pressure.
- Thread Pool Exhaustion.
- Connection Pool Exhaustion.
- Performance Bottlenecks.

### Lab E03 – JVM Performance Analysis

Tasks:

- Enable GC logging.
- Capture thread dumps.
- Capture heap dumps when appropriate.
- Analyze CPU usage.
- Analyze memory usage.
- Investigate slow application response.
- Identify resource bottlenecks.

Expected Result:

Identify common JVM and application server performance issues.

Status: [ ] Not Started

---

## Lesson 20 – Real Production Troubleshooting

### Topics

- Application Not Loading.
- Application Startup Failure.
- JVM Crash.
- High CPU.
- High Memory.
- JDBC Connection Exhaustion.
- Session Loss.
- Plug-in Routing Failure.
- Hung Requests.
- Cluster Member Unavailability.

### Lab E04 – DigiStack Bank Production Incidents

Simulate:

1. Login page not loading.
2. Application running but requests failing.
3. Only one JVM receiving requests.
4. Customer sessions being lost.
5. JDBC connection pool exhausted.
6. JVM CPU reaching 100%.
7. JVM becoming unresponsive.
8. Application deployment failing on one node.

For each incident:

- Identify symptoms.
- Collect logs.
- Investigate the root cause.
- Implement recovery.
- Validate application functionality.
- Prepare incident report.

Expected Result:

Troubleshoot production-like banking incidents systematically.

Status: [ ] Not Started

---

## Lesson 21 – Multi-Node and Multi-Cluster Architecture

### Topics

- Horizontal Scaling.
- Vertical Scaling.
- Multiple Clusters.
- Multiple Nodes.
- Cell Architecture.
- Node Groups.
- Web Tier Redundancy.
- Single Points of Failure.
- Production and DR Topology.

### Lab E05 – Design Enterprise Banking Topology

Tasks:

- Design DigiStack Bank topology.
- Identify all WebSphere components.
- Design cluster member placement.
- Identify single points of failure.
- Design web-tier redundancy.
- Plan database and messaging dependencies.
- Prepare architecture diagram.

Expected Result:

Design and explain a WebSphere enterprise topology.

Status: [ ] Not Started

---

## Lesson 22 – wsadmin and Ansible Automation

### Topics

- What is wsadmin?
- Jython Scripting.
- Server Lifecycle Automation.
- Cluster Automation.
- Application Deployment Automation.
- Ansible Inventory.
- Ansible Playbooks.
- Remote Execution.
- Configuration Automation.

### Lab E06 – Automate Cluster Administration

Tasks:

- Configure Ansible connectivity.
- Create inventory.
- Check server status using scripts.
- Start and stop cluster members.
- Synchronize nodes.
- Automate selected JVM configuration.
- Automate application deployment.
- Create health-check playbooks.

Expected Result:

Automate repeatable WebSphere administration tasks.

Status: [ ] Not Started

---

## Lesson 23 – Disaster Recovery

### Topics

- What is Disaster Recovery?
- What is RTO?
- What is RPO?
- Configuration Backup.
- Profile Backup.
- Application Backup.
- Database Backup.
- Restore Procedures.
- DR Validation.

### Lab E07 – Backup and Recovery

Tasks:

- Back up DMGR configuration.
- Understand profile backup requirements.
- Back up applications and required resources.
- Prepare recovery checklist.
- Perform controlled restore exercise.
- Validate restored configuration.
- Test application connectivity.

Expected Result:

Understand how to recover the WebSphere environment after a major failure.

Status: [ ] Not Started

---

## Lesson 24 – Production Operations and Interview Preparation

### Topics

- Change Management.
- Implementation Plan.
- Rollback Plan.
- Maintenance Window.
- Pre-checks.
- Post-checks.
- Incident Management.
- Production Runbook.
- Senior WebSphere Interview Scenarios.
- Independent Administration.

### Lab E08 – Production Readiness Simulation

Tasks:

- Prepare a change implementation plan.
- Prepare rollback steps.
- Perform pre-checks.
- Execute a controlled maintenance activity.
- Perform post-checks.
- Prepare incident report.
- Prepare production runbook.
- Explain architecture and recovery decisions.

Expected Result:

Demonstrate independent WebSphere production administration skills.

Status: [ ] Not Started

---

# 4. FINAL CAPSTONE PROJECT
## DigiStack Bank Enterprise Clustering Project

**Project Type:** Enterprise Banking Simulation  
**Platform:** WebSphere ND 9.0.5.28  
**Cluster:** DigiBankCluster01  
**Cluster Members:** Server01, Server02, Server03, Server04

## Project Objective

Build and operate a realistic banking application platform using WebSphere ND clustering.

The project combines all 24 lessons and 25 practical labs.

The project focuses on WebSphere Administration, infrastructure and operations. It does not require adding new banking functionality to the frozen DigiStack Bank application baseline.

## Target Architecture

```text
                 Banking Customers
                         |
                         v
                   Load Balancer
                         |
                         v
                  IBM HTTP Server
                         |
                  WebSphere Plug-in
                         |
               DigiBankCluster01
                         |
          +--------------+--------------+
          |                             |
          v                             v
       VM-2                           VM-3
     DigiNode01                     DigiNode02
          |                             |
     +----+----+                   +----+----+
     |         |                   |         |
   Server01  Server02           Server03  Server04
     |         |                   |         |
     +---------+-------------------+---------+
                         |
             +-----------+-----------+
             |                       |
             v                       v
         PostgreSQL               IBM MQ
        Banking DB              Notifications

                VM-1 – DMGR
           Central Administration
```

Note: The diagram represents logical roles. Actual component placement and high availability will depend on the available lab VMs.

---

## Capstone Project Phases

### P01 – Infrastructure Preparation

Tasks:

- Prepare VMs.
- Verify operating system.
- Verify hostnames.
- Verify DNS/hosts entries.
- Verify network connectivity.
- Verify WebSphere installation.
- Verify ports.
- Verify time synchronization.
- Prepare firewall rules.

Deliverable:

Infrastructure Readiness Checklist.

Status: [ ] Not Started

### P02 – WebSphere Topology and Cluster Creation

Tasks:

- Verify DMGR.
- Verify node federation.
- Verify Node Agents.
- Create DigiBankCluster01.
- Add four cluster members.
- Synchronize nodes.
- Start all members.
- Verify cluster health.

Deliverable:

WebSphere Topology Document.

Status: [ ] Not Started

### P03 – IHS and Plug-in Configuration

Tasks:

- Install/configure IHS.
- Configure WebSphere web server definition.
- Generate plugin-cfg.xml.
- Propagate plug-in configuration.
- Verify connectivity.
- Test request routing.
- Test member failure.

Deliverable:

Web-Tier Configuration Document.

Status: [ ] Not Started

### P04 – DigiStack Bank Application Deployment

Tasks:

- Deploy DigiStackBank EAR.
- Target application to cluster.
- Map application modules.
- Save and synchronize.
- Start application.
- Test login.
- Test dashboard.
- Verify application on cluster members.

Deliverable:

Application Deployment Document.

Status: [ ] Not Started

### P05 – Session Management

Tasks:

- Configure session timeout.
- Test session affinity.
- Configure session replication.
- Test customer login.
- Stop one JVM.
- Verify session recovery.
- Document session-loss conditions.

Deliverable:

Session Management Test Report.

Status: [ ] Not Started

### P06 – Database and Messaging Integration

Tasks:

- Configure PostgreSQL JDBC Provider.
- Configure DataSource.
- Configure JNDI.
- Configure authentication alias.
- Test connections.
- Configure IBM MQ resources if included.
- Test notification messaging.
- Test dependency failures.

Deliverable:

Database and Messaging Integration Document.

Status: [ ] Not Started

### P07 – High Availability and Failure Testing

Tasks:

- Stop Server01.
- Stop Server02.
- Shut down VM-2.
- Stop Node Agent.
- Stop DMGR.
- Stop IHS.
- Stop PostgreSQL.
- Verify recovery behavior.
- Record application impact.

Deliverable:

HA and Failover Test Report.

Status: [ ] Not Started

### P08 – Monitoring and Performance

Tasks:

- Monitor CPU.
- Monitor memory.
- Monitor JVM heap.
- Analyze GC logs.
- Capture thread dumps.
- Check thread pools.
- Check connection pools.
- Investigate response time.

Deliverable:

Performance and Monitoring Report.

Status: [ ] Not Started

### P09 – Automation

Tasks:

- Configure Ansible inventory.
- Configure remote connectivity.
- Automate server status checks.
- Automate controlled restarts.
- Automate node synchronization.
- Create wsadmin scripts.
- Create health-check playbooks.

Deliverable:

Automation Scripts and Playbooks.

Status: [ ] Not Started

### P10 – Production Readiness and DR

Tasks:

- Prepare backup procedure.
- Prepare rollback procedure.
- Prepare maintenance procedure.
- Prepare DR checklist.
- Prepare monitoring checklist.
- Prepare incident response runbook.
- Create architecture document.
- Perform final acceptance testing.

Deliverable:

DigiStack Bank WebSphere Production Operations Runbook.

Status: [ ] Not Started

---

# 5. FINAL PROJECT ACCEPTANCE CHECKLIST

The following tasks must be demonstrated before declaring the project complete.

- [ ] Explain Cell, Node, DMGR, Node Agent, JVM and Cluster Member.
- [ ] Create a cluster with four members.
- [ ] Deploy DigiStackBank EAR to the cluster.
- [ ] Configure IHS and WebSphere Plug-in.
- [ ] Verify requests reach multiple healthy members.
- [ ] Configure session affinity.
- [ ] Configure and validate session replication.
- [ ] Configure PostgreSQL DataSource.
- [ ] Validate IBM MQ notification flow, if included.
- [ ] Perform rolling restart.
- [ ] Test one JVM failure.
- [ ] Test one application VM failure.
- [ ] Test DMGR failure behavior.
- [ ] Analyze JVM performance.
- [ ] Automate selected tasks using Ansible.
- [ ] Automate selected tasks using wsadmin.
- [ ] Prepare backup and recovery procedures.
- [ ] Prepare incident reports.
- [ ] Prepare production operations runbook.

---

# 6. LEARNING AND COMPLETION RULES

| Activity | Completion Criteria |
|---|---|
| Theory Lesson | Understand and explain the concept |
| Practical Lab | Execute the lab successfully |
| Validation | Verify configuration and results |
| Production Scenario | Diagnose and recover from the issue |
| Interview Preparation | Explain the answer in your own words |
| Capstone | Demonstrate the complete working environment |

## Important Training Rules

1. Teach from absolute beginner level.
2. Use simple English.
3. Explain one concept at a time.
4. Explain WHY before HOW.
5. Use DigiStack Bank examples.
6. Explain behind-the-scenes behavior.
7. Give Admin Console steps.
8. Give Linux commands.
9. Explain production checks.
10. Explain common mistakes.
11. Include troubleshooting scenarios.
12. Include interview questions.
13. Do not skip practical labs.
14. Do not mark labs complete until they are validated.
15. Keep the course aligned with WebSphere ND 9.0.5.28.

---

# 7. CURRENT COURSE STATUS

| Item | Status |
|---|---|
| Beginner Theory | Completed – 6/6 |
| Beginner Labs | Pending |
| Advanced Theory | Pending – 0/10 |
| Advanced Labs | Pending |
| Expert Theory | Pending – 0/8 |
| Expert Labs | Pending |
| Capstone Project | Not Started |

**Current Lesson:** Lesson 7 – Session Management and Session Replication.

**Next Practical Lab:** A01 – Configure HTTP Session Management.

---

# 8. FINAL LEARNING TARGET

At the end of this course, I should be able to confidently say:

"I can independently create, configure, deploy, monitor, troubleshoot, tune, automate and manage IBM WebSphere ND clusters in a banking production environment."

**Master Project:** DigiStack Bank Enterprise Clustering Project.

**Course Goal:** Beginner to Expert WebSphere ND Cluster Administrator.
