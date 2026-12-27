# IBM WebSphere ND Clustering – Unified Master Course

| Item | Detail |
|---|---|
| **Course** | WebSphere Application Server Network Deployment – Clustering |
| **Project** | DigiStack Bank |
| **Prepared for** | Venkatesh |
| **Date** | 27 December 2026 |
| **Platform** | IBM WebSphere ND 9.0.5.28 |
| **Learning Level** | Beginner to Expert |
| **Target Role** | Senior WebSphere Middleware Administrator |
| **Duration** | 60 Days |
| **Daily Commitment** | Approximately 2 Hours |
| **Learning Method** | Theory + Practical Labs + Production Scenarios + Interview Preparation |

---

## 1. Course Objective

The objective of this course is to master IBM WebSphere ND clustering from beginner to expert level.

By the end of this course, the student should be able to:

- Understand WebSphere clustering architecture.
- Design and create clusters independently.
- Configure cluster members across multiple nodes.
- Configure workload management and load balancing.
- Configure session affinity and session replication.
- Configure database session persistence.
- Understand WebSphere HAManager and Core Groups.
- Deploy enterprise applications to clusters.
- Configure JDBC and connection pools.
- Integrate IBM MQ with cluster applications.
- Troubleshoot production cluster issues.
- Perform rolling restarts and maintenance.
- Monitor and tune JVM performance.
- Automate WebSphere administration using wsadmin and Ansible.
- Prepare backup, recovery and disaster recovery procedures.
- Independently manage WebSphere ND clusters in a banking production environment.

---

## 2. Learning Environment

### 2.1 Software Environment

| Component | Configuration |
|---|---|
| WebSphere Application Server | ND 9.0.5.28 |
| Java | Java 8 |
| Operating System | RHEL / Rocky Linux 8.x |
| Installation Path | /apps/IBM/WebSphere/AppServer |
| Application | DigiStack Bank |
| Database | PostgreSQL |
| Messaging | IBM MQ |
| Virtualization | VMware Workstation |
| Automation | Ansible |
| Administration | WebSphere Admin Console and wsadmin |

### 2.2 Lab Infrastructure

| VM | Role | Components |
|---|---|---|
| VM-1 | DMGR | Deployment Manager |
| VM-2 | Application Node 1 | Node Agent + Server01 + Server02 |
| VM-3 | Application Node 2 | Node Agent + Server03 + Server04 |

### 2.3 Target Cluster

**Cluster Name:** DigiBankCluster01

| Node | Cluster Members |
|---|---|
| DigiNode01 | Server01, Server02 |
| DigiNode02 | Server03, Server04 |

**Total Cluster Members:** 4

**Cluster Type:** Horizontal + Vertical Cluster

- Horizontal clustering: Members distributed across multiple VMs.
- Vertical clustering: Multiple members running on the same node.

> **Important:** Actual profile names, cell names, node names, hostnames and ports must be verified against the existing VMware lab before execution.

---

## 3. Course Structure

| Level | Modules | Days | Lessons | Practical Labs |
|---|---|---|---|---|
| Beginner | 01–03 | 01–15 | 15 | 7 |
| Advanced | 04–08 | 16–40 | 25 | 10 |
| Expert | 09–12 | 41–60 | 20 | 8 |
| **Total** | **12** | **60** | **60** | **25** |

### Learning Levels

- **Level 1 – Beginner:** WebSphere Clustering Foundation.
- **Level 2 – Advanced:** Production Cluster Administration.
- **Level 3 – Expert:** Senior Production WebSphere Administration.

---

# Level 1 – Beginner: WebSphere Clustering Foundation

**Duration:** Days 01–15  
**Modules:** 01–03  
**Objective:** Understand WebSphere clustering and learn to create and operate a basic cluster.

---

## Module 01 – Clustering Fundamentals and Architecture

**Duration:** Days 01–05

**Objective:** Understand WebSphere ND clustering and its architecture.

| Day | Lesson |
|---|---|
| 01 | WebSphere Clustering Fundamentals – JVM, Application Server, Cluster Member, Horizontal, Vertical and Hybrid Clustering |
| 02 | WebSphere Cell Architecture – Cell, Node, DMGR, Node Agent and Managed Server |
| 03 | Node Federation, Configuration Synchronization, Save vs Synchronize vs Restart |
| 04 | Cluster Architecture – Cluster Templates, Node Groups, Cluster Members and Server Ports |
| 05 | Cluster Architecture Revision, Architecture Diagram and Senior Interview Assessment |

### Practical Lab B01 – Explore WebSphere Architecture

**Tasks:**

- Log in to WebSphere Admin Console.
- Identify the Cell.
- Identify DMGR.
- Identify Nodes.
- Identify Node Agents.
- Identify Application Servers.
- Identify JVM names.
- Explore profile directories.
- Explore configuration repositories.
- Check server processes and system resources.

**Commands:**

```bash
./serverStatus.sh -all
ps -ef | grep java
hostname
df -h
free -h
```

**Expected Result:** Understand the existing WebSphere environment and explain the role of every major component.

**Status:** ⬜ Not Started

---

## Module 02 – Node Federation and Cluster Creation

**Duration:** Days 06–10

**Objective:** Build a WebSphere cluster from the existing ND environment.

| Day | Lesson |
|---|---|
| 06 | Cluster Prerequisites – Network, Ports, Node Groups and Profile Requirements |
| 07 | Node Federation and DMGR Communication |
| 08 | Cluster Creation Using WebSphere Admin Console |
| 09 | Creating First and Additional Cluster Members Across Nodes |
| 10 | Cluster Creation Revision and Four-Member Cluster Assessment |

### Practical Lab B02 – Node Federation and Communication

**Tasks:**

- Check whether VM-2 is federated.
- Check whether VM-3 is federated.
- Check Node Agent status.
- Test DMGR SOAP connectivity.
- Check required network ports.
- Perform node synchronization.
- Verify nodes in DMGR console.

**Commands:**

```bash
./addNode.sh dmgr01.example.com 8879
./startNode.sh
./stopNode.sh
```

> **Important:** Run `addNode.sh` only when the node is not already federated.

**Expected Result:** Both application nodes communicate with DMGR and synchronize successfully.

**Status:** ⬜ Not Started

### Practical Lab B03 – Create DigiBankCluster01

**Tasks:**

- Log in to Admin Console.
- Navigate to Servers.
- Open Clusters.
- Select WebSphere application server clusters.
- Create DigiBankCluster01.
- Select the appropriate node group.
- Create the first cluster member.
- Save configuration.
- Synchronize nodes.

**Expected Result:** DigiBankCluster01 is created successfully.

**Status:** ⬜ Not Started

### Practical Lab B04 – Add Four Cluster Members

**Tasks:**

- Add Server02 on VM-2.
- Add Server03 on VM-3.
- Add Server04 on VM-3.
- Verify unique ports.
- Synchronize nodes.
- Verify all four members.

**Expected Result:** Four cluster members are configured successfully.

**Status:** ⬜ Not Started

---

## Module 03 – Cluster Lifecycle and Member Administration

**Duration:** Days 11–15

**Objective:** Independently operate cluster members and manage cluster lifecycle.

| Day | Lesson |
|---|---|
| 11 | Cluster Member Configuration – JVM Properties, Ports and Process Identity |
| 12 | Starting, Stopping and Restarting Individual Cluster Members |
| 13 | Starting and Stopping the Complete Cluster |
| 14 | Adding, Removing, Recreating and Replacing Cluster Members |
| 15 | Cluster Lifecycle Revision and Administration Assessment |

### Practical Lab B05 – Cluster Lifecycle Management

**Tasks:**

- Start individual JVMs.
- Stop individual JVMs.
- Restart individual JVMs.
- Start the complete cluster.
- Stop the complete cluster.
- Check server status.
- Investigate startup failures.

**Commands:**

```bash
./startServer.sh Server01
./stopServer.sh Server01
./serverStatus.sh -all
```

**Expected Result:** Manage individual cluster members and the complete cluster safely.

**Status:** ⬜ Not Started

---

# Level 2 – Advanced: Production Cluster Administration

**Duration:** Days 16–40  
**Modules:** 04–08  
**Objective:** Configure, operate and troubleshoot production cluster features.

---

## Module 04 – Workload Management, Load Balancing and Routing

**Duration:** Days 16–20

**Objective:** Understand how WebSphere distributes requests across cluster members.

| Day | Lesson |
|---|---|
| 16 | Load Balancing Fundamentals – Load Balancer vs WebSphere Plug-in |
| 17 | IBM HTTP Server and WebSphere Plug-in Architecture – plugin-cfg.xml |
| 18 | WebSphere Workload Management – WLM Fundamentals and Routing |
| 19 | Cluster Weights, Round Robin, Weighted Distribution, EJB WLM and Request Routing |
| 20 | Session Affinity Fundamentals, Member Unavailability and Request Redistribution |

### Practical Lab B06 – Basic Load Balancing and Failover

**Tasks:**

- Deploy a simple test application.
- Configure or verify IHS and WebSphere Plug-in.
- Generate plugin-cfg.xml.
- Propagate plug-in configuration.
- Access application through IHS.
- Identify which JVM receives requests.
- Stop one cluster member.
- Test requests against remaining members.

**Expected Result:** Understand how requests are routed to eligible cluster members.

**Status:** ⬜ Not Started

---

## Module 05 – High Availability, HAManager and Core Groups

**Duration:** Days 21–25

**Objective:** Understand WebSphere high availability architecture and coordination.

| Day | Lesson |
|---|---|
| 21 | High Availability Fundamentals – HA vs Load Balancing vs Failover |
| 22 | WebSphere HAManager Architecture and HA Groups |
| 23 | Core Groups, DefaultCoreGroup and Core Group Membership |
| 24 | Core Group Coordinator, Heartbeat, Membership Detection and Split-Brain Concepts |
| 25 | Singleton Services, HA Coordination and Core Group Troubleshooting |

### Practical Lab B07 – Basic HA and Recovery Testing

**Tasks:**

- Stop Server01.
- Verify remaining cluster members.
- Stop Node Agent.
- Check application server behaviour.
- Stop DMGR.
- Check existing application server behaviour.
- Restart components.
- Verify application availability.

**Expected Result:** Understand how the WebSphere environment behaves during component failures.

**Status:** ⬜ Not Started

### Practical Lab E01 – Explore HAManager and Core Groups

**Tasks:**

- Explore DefaultCoreGroup.
- Check core group membership.
- Identify HA-related processes.
- Examine HA logs.
- Understand coordinator behaviour.
- Observe membership changes.

**Expected Result:** Understand WebSphere HA coordination.

**Status:** ⬜ Not Started

---

## Module 06 – Session Management, Affinity and Replication

**Duration:** Days 26–30

**Objective:** Understand customer session behaviour and recovery during cluster failures.

| Day | Lesson |
|---|---|
| 26 | HTTP Session Management – JSESSIONID, Timeout, Invalidation and Session Lifecycle |
| 27 | Session Affinity – Sticky Sessions, Clone IDs and Plug-in Behaviour |
| 28 | Memory-to-Memory Session Replication – Replication Domains, Primary and Backup |
| 29 | Database Session Persistence – Configuration, Recovery and Performance |
| 30 | Session Failover, Recovery Limitations and Session Management Assessment |

### Practical Lab A01 – Configure HTTP Session Management

**Tasks:**

- Understand session configuration.
- Configure session timeout.
- Test login and logout.
- Test browser inactivity.
- Check session behaviour.
- Verify application session handling.

**Expected Result:** Understand how WebSphere maintains a customer login session.

**Status:** ⬜ Not Started

### Practical Lab A02 – Configure Session Affinity

**Tasks:**

- Configure eligible plug-in affinity settings.
- Generate plug-in configuration.
- Propagate configuration.
- Test customer login.
- Observe routing behaviour.
- Stop the preferred JVM.
- Verify subsequent requests.

**Expected Result:** Understand how customers are routed to their preferred cluster member.

**Status:** ⬜ Not Started

### Practical Lab A03 – Configure Memory-to-Memory Session Replication

**Tasks:**

- Configure replication settings.
- Understand replication domains.
- Configure eligible session replication.
- Verify replication configuration.
- Log in to DigiStack Bank.
- Stop one JVM.
- Test session recovery on another member.

**Expected Result:** Verify whether eligible replicated session data can be recovered after member failure.

**Status:** ⬜ Not Started

### Practical Lab A04 – Configure Database Session Persistence

**Tasks:**

- Understand session persistence requirements.
- Prepare the required database resources.
- Configure persistence settings.
- Test session storage.
- Test recovery behaviour.
- Compare performance and recovery characteristics.

**Expected Result:** Understand database-backed session persistence and its use cases.

**Status:** ⬜ Not Started

---

## Module 07 – Application Cluster Integration and Resource Management

**Duration:** Days 31–35

**Objective:** Configure application and backend dependencies across the cluster.

| Day | Lesson |
|---|---|
| 31 | Application Deployment to Clusters – EAR, WAR, Cluster Targets and Module Mapping |
| 32 | Cluster Application Synchronization, Startup and Update Behaviour |
| 33 | JDBC Architecture – JDBC Provider, DataSource, JNDI and Authentication Alias |
| 34 | JDBC Connection Pool Management – Minimum, Maximum, Timeout, Leak and Exhaustion |
| 35 | JMS Dependencies, IBM MQ Integration and Cluster Resource Validation |

### Practical Lab A07 – Deploy DigiStackBank EAR

**Tasks:**

- Deploy DigiStackBank EAR.
- Target the application to DigiBankCluster01.
- Map application modules.
- Save configuration.
- Synchronize nodes.
- Start application.
- Verify application on multiple members.
- Perform application update.

**Expected Result:** Successfully deploy and update an enterprise application on a cluster.

**Status:** ⬜ Not Started

### Practical Lab A08 – Configure PostgreSQL JDBC

**Tasks:**

- Configure PostgreSQL JDBC driver.
- Create JDBC Provider.
- Create DataSource.
- Configure JNDI name.
- Configure authentication alias.
- Configure connection pool.
- Test database connection.
- Verify connectivity from cluster members.

**Expected Result:** Configure database connectivity for the DigiStack Bank cluster.

**Status:** ⬜ Not Started

---

## Module 08 – JVM Configuration, Cluster Monitoring and Performance

**Duration:** Days 36–40

**Objective:** Monitor and tune cluster members to maintain stable application performance.

| Day | Lesson |
|---|---|
| 36 | JVM Configuration – Initial Heap, Maximum Heap, Generic JVM Arguments and Environment Variables |
| 37 | Garbage Collection Analysis, GC Logging and Memory Pressure |
| 38 | Thread Pools, WebContainer Threads and JDBC Connection Pool Bottlenecks |
| 39 | Cluster Monitoring – PMI, TPV, CPU, Memory, Heap, GC and Member Health |
| 40 | Cluster Performance Analysis, Capacity Planning and Performance Assessment |

### Practical Lab A05 – JVM Configuration and Monitoring

**Tasks:**

- Configure initial heap.
- Configure maximum heap.
- Configure generic JVM arguments.
- Enable and inspect GC logs.
- Compare JVM resource usage.
- Check CPU and memory.
- Understand restart requirements.

**Commands:**

```bash
ps -ef | grep java
top
free -h
```

**Expected Result:** Perform JVM configuration and resource analysis.

**Status:** ⬜ Not Started

### Practical Lab A06 – Workload Management

**Tasks:**

- Explore WLM settings.
- Understand cluster member weights.
- Examine supported EJB invocation routing.
- Test workload distribution where applicable.
- Analyze behaviour when a member is unavailable.

**Expected Result:** Understand how WebSphere distributes work across eligible resources.

**Status:** ⬜ Not Started

### Practical Lab A09 – Cluster Troubleshooting

**Tasks:**

- Monitor server logs.
- Check JVM status.
- Check CPU and memory.
- Check listening ports.
- Investigate application startup failure.
- Investigate a non-responsive JVM.
- Identify thread pool issues.
- Prepare troubleshooting evidence.

**Commands:**

```bash
./serverStatus.sh -all
ps -ef | grep java
ss -lntp
df -h
free -h
```

**Expected Result:** Diagnose common application server and cluster problems.

**Status:** ⬜ Not Started

### Monitoring Tools

- IBM Performance Monitoring Infrastructure (PMI).
- Tivoli Performance Viewer (TPV).
- IBM GCMV.
- Prometheus.
- Grafana.
- ELK Stack.

---

# Level 3 – Expert: Senior Production WebSphere Administration

**Duration:** Days 41–60  
**Modules:** 09–12  
**Objective:** Handle complex production issues, architecture, performance, automation and disaster recovery.

---

## Module 09 – Advanced Cluster Troubleshooting and Failure Engineering

**Duration:** Days 41–45

**Objective:** Diagnose complex failures across the WebSphere infrastructure.

| Day | Lesson |
|---|---|
| 41 | Cluster Member Failures – JVM Crash, Startup Failure and Unresponsive JVM |
| 42 | Node Agent, DMGR, Network and VM-Level Failure Analysis |
| 43 | IHS, Plug-in, Database and IBM MQ Failure Analysis |
| 44 | Cluster Communication, WLM, Session Loss and Advanced Failover Troubleshooting |
| 45 | Production Incident Investigation, Root Cause Analysis and Interview Assessment |

### Practical Lab E02 – Advanced Failure Scenarios

**Tasks:**

- Stop one JVM.
- Stop one Node Agent.
- Stop DMGR.
- Shut down one application VM.
- Stop IHS.
- Stop PostgreSQL.
- Simulate network communication failure.
- Collect logs and analyze recovery.

**Expected Result:** Diagnose failures across the complete banking platform.

**Status:** ⬜ Not Started

### Practical Lab E03 – DigiStack Bank Production Incidents

**Simulate:**

- Login page not loading.
- Application running but requests failing.
- Only one JVM receiving requests.
- Customer sessions being lost.
- JDBC connection pool exhausted.
- JVM CPU reaching 100%.
- JVM becoming unresponsive.
- Application unavailable on one node.

**For each incident:**

1. Identify symptoms.
2. Collect logs and evidence.
3. Investigate the root cause.
4. Implement corrective action.
5. Validate application functionality.
6. Prepare an incident report.

**Expected Result:** Troubleshoot production-like banking incidents systematically.

**Status:** ⬜ Not Started

---

## Module 10 – Enterprise Cluster Architecture and Production Maintenance

**Duration:** Days 46–50

**Objective:** Design scalable enterprise clusters and perform controlled production maintenance.

| Day | Lesson |
|---|---|
| 46 | Horizontal, Vertical and Hybrid Scaling – Cluster Capacity Planning |
| 47 | Multiple Clusters, Node Groups and Multi-Cluster Architecture |
| 48 | Production Topology – Web Tier Redundancy, Single Points of Failure and DR Architecture |
| 49 | Rolling Restart, Traffic Draining and Member-by-Member Maintenance |
| 50 | Cluster Expansion, Member Replacement and Production Maintenance Assessment |

### Practical Lab E04 – Enterprise Banking Topology Design

**Tasks:**

- Design DigiStack Bank topology.
- Identify all WebSphere components.
- Design cluster member placement.
- Identify single points of failure.
- Design web-tier redundancy.
- Plan database and messaging dependencies.
- Prepare architecture diagram.

**Expected Result:** Design and explain a WebSphere enterprise topology.

**Status:** ⬜ Not Started

### Practical Lab A10 – Perform Rolling Restart

**Tasks:**

- Check all cluster members.
- Confirm remaining capacity.
- Drain traffic from one member.
- Stop the member.
- Apply an approved change.
- Start the member.
- Verify health.
- Restore traffic.
- Repeat for other members.

**Expected Result:** Perform controlled maintenance while keeping remaining members available.

**Status:** ⬜ Not Started

---

## Module 11 – Automation, Backup, Recovery and Disaster Recovery

**Duration:** Days 51–55

**Objective:** Automate routine cluster operations and develop recovery capabilities.

| Day | Lesson |
|---|---|
| 51 | wsadmin and Jython – Cluster Administration Commands and Scripting |
| 52 | Ansible Automation – Inventory, Playbooks and Remote WebSphere Administration |
| 53 | Automated Cluster Health Checks, Member Lifecycle and Configuration Management |
| 54 | WebSphere Configuration Backup, Profile Backup and Application Recovery |
| 55 | Disaster Recovery Architecture, RTO, RPO and Recover