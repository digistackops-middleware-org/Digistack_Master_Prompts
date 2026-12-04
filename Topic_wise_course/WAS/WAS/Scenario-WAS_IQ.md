

# IBM WEBSPHERE MIDDLEWARE ADMINISTRATOR – MASTER COURSE

## Zero to Senior-Level Production Administrator | 10-Year Experience Interview Preparation

**Duration:** 60 Days  
**Modules:** 12  
**Environment:** Enterprise Banking  
**Level:** Beginner to Senior / 10-Year Experienced-Level  
**Training:** Theory + Practical Labs + Production Troubleshooting + Interview Preparation

---

# 1. COURSE OBJECTIVE

This course is designed to prepare you for:

- Senior IBM WebSphere Middleware Administrator.
- Senior WebSphere Application Server Administrator.
- Middleware Production Support Engineer.
- WebSphere Performance and Troubleshooting Administrator.
- Middleware Technical Lead.
- Middleware Infrastructure Engineer.

By the end of this course, you should be able to:

1. Explain WebSphere ND architecture confidently.
2. Independently administer WebSphere production environments.
3. Deploy and troubleshoot enterprise applications.
4. Administer IHS and WebSphere Plug-in.
5. Manage clusters, high availability and session replication.
6. Configure JDBC, JMS, SIBus and IBM MQ integration.
7. Administer WebSphere security and SSL/TLS.
8. Investigate JVM memory, CPU, GC and thread problems.
9. Troubleshoot complex production incidents.
10. Automate middleware operations using wsadmin, Jython and Ansible.
11. Perform WebSphere maintenance, upgrades, backup and recovery.
12. Design enterprise middleware infrastructure.
13. Prepare and explain production RCAs.
14. Answer senior-level technical and scenario-based interview questions.
15. Develop the decision-making skills expected from an experienced middleware administrator.

**The objective is not to memorize interview answers. It is to develop the technical knowledge, practical skills and production judgment expected of a senior administrator.**

---

# 2. FIXED TRAINING ENVIRONMENT

All lessons and practical exercises will use this environment.

## Software and Infrastructure

| Component | Version / Environment |
|---|---|
| WebSphere ND | 9.0.5.28 |
| Java | Java 8 |
| Operating System | RHEL 8.x / Rocky Linux 8.x |
| IBM HTTP Server | IHS |
| WebSphere Plug-in | Compatible IBM WebSphere Plug-in |
| Database | PostgreSQL 13 |
| Messaging | IBM MQ 9.x |
| Virtualization | VMware Workstation |
| Physical RAM | 16 GB |
| CPU | AMD Ryzen 5, 6 cores |

## VMware Lab Topology

| VM | Purpose |
|---|---|
| VM-01 | WebSphere Deployment Manager |
| VM-02 | WebSphere Custom Profile / Application Node |
| VM-03 | IBM HTTP Server |
| VM-04 | PostgreSQL Database |
| VM-05 | IBM MQ |

### Lab Restrictions

- Do not assume all five VMs can run simultaneously.
- Start with one application JVM.
- Practise vertical clustering with two JVMs on one application VM when resources permit.
- Understand that two JVMs on one host do not provide genuine horizontal host-level availability.
- Use staged startup and shutdown.
- Keep RAM allocation within the practical capacity of the host.

## DigiStack Bank – Continuous Enterprise Project

All lessons will use one fictional banking company named **DigiStack Bank**.

### Applications

- Customer Login
- Account Balance
- Fund Transfer
- Payment Processing
- Salary Processing
- Transaction Notifications

### Infrastructure

```text
                  BANK CUSTOMERS
                         |
                      Browser
                         |
                   Load Balancer
                         |
                    IBM IHS
                         |
                  WAS Web Plug-in
                         |
                  WebSphere Cluster
                    /          \
                JVM-1          JVM-2
                    \          /
                     PostgreSQL
                         |
                      IBM MQ
```

DMGR and Node Agent provide WebSphere administration and configuration management.

This same banking environment will be used throughout the entire course.

---

# 3. COMPLETE MASTER SYLLABUS – 60 DAYS

# MODULE 1 – WAS FUNDAMENTALS AND ENTERPRISE ARCHITECTURE

**Days 1–5**

**Objective:** Understand how enterprise banking applications work and how WebSphere ND is architected, installed, configured and managed.

## Day 1 – Enterprise Banking Architecture and JVM Fundamentals

1. What is middleware?
2. What is an application server?
3. IBM WebSphere and its role in enterprise banking.
4. Traditional WebSphere vs WebSphere Liberty.
5. Web Server vs Application Server.
6. Three-tier and multi-tier architecture.
7. Synchronous vs asynchronous processing.
8. Complete banking application request flow.
9. Browser → Load Balancer → IHS → Plug-in → WAS → PostgreSQL / IBM MQ.
10. JVM, JDK and JRE.
11. Heap vs Stack.
12. Garbage Collection fundamentals.
13. What happens internally when a Java application starts?

## Day 2 – WebSphere ND Architecture

1. WebSphere Network Deployment architecture.
2. Cell architecture.
3. Node architecture.
4. Deployment Manager (DMGR).
5. Node Agent.
6. Application Server.
7. JVM relationship with application servers.
8. WebSphere Cluster.
9. Managed vs Unmanaged Nodes.
10. Standalone vs Federated topology.
11. Administrative architecture vs Application Request architecture.
12. Master configuration repository.
13. Node configuration repository.
14. Configuration synchronization.
15. Communication between DMGR, Node Agent and application servers.

## Day 3 – Profiles and Directory Structure

1. What is a WebSphere profile?
2. DMGR Profile.
3. Custom Profile.
4. Standalone Profile.
5. Installation directory vs Profile directory.
6. Profile creation and deletion.
7. `manageprofiles.sh`.
8. Profile configuration directory.
9. `config`, `logs`, `tranlog`, `temp`, `wstemp` and `installedApps`.
10. WebSphere application deployment directories.
11. `server.xml`.
12. `serverindex.xml`.
13. `resources.xml`.
14. `security.xml`.
15. `variables.xml`.
16. Important WebSphere log locations.

## Day 4 – DMGR, Node Agent and Federation

1. DMGR internal working.
2. Node Agent internal working.
3. Node federation architecture.
4. `addNode.sh`.
5. Node defederation.
6. `removeNode.sh`.
7. Node synchronization process.
8. `syncNode.sh`.
9. SOAP communication.
10. DMGR-down impact.
11. Node-Agent-down impact.
12. Federation failures.
13. Configuration synchronization failures.
14. Node communication troubleshooting.

## Day 5 – WebSphere Ports and Communication

1. WebSphere application ports.
2. Administrative console ports.
3. SOAP connector ports.
4. Bootstrap ports.
5. ORB ports.
6. IPC communication.
7. DMGR and Node Agent communication.
8. DNS and hostname resolution.
9. Firewall and port connectivity.
10. Port conflicts.
11. `serverindex.xml` port identification.
12. Linux networking commands: `ss`, `netstat`, `nc`, `hostname`, `getent`.

### Practical Labs

- Explore WebSphere installation and profile directories.
- Identify Java and WebSphere processes.
- Inspect `serverindex.xml`.
- Identify configured ports.
- Start and stop DMGR.
- Start and stop Node Agent.
- Check application server status.
- Perform node synchronization.
- Investigate controlled SOAP communication failure.

### Production Scenarios

- DMGR unavailable while applications continue running.
- Node Agent unavailable.
- Node synchronization failure.
- SOAP connection refused.
- Firewall blocking DMGR communication.
- Incorrect hostname resolution.

### Senior Interview Preparation

Minimum 30 detailed questions.

Focus on:

- Explain complete WebSphere ND architecture.
- Explain DMGR and Node Agent responsibilities.
- What happens when DMGR goes down?
- What happens when Node Agent goes down?
- Explain master repository and node synchronization.
- Difference between installation and profile directories.
- How do you troubleshoot SOAP communication failure?
- How do you identify WebSphere ports?

---

# MODULE 2 – APPLICATION DEPLOYMENT AND CLASSLOADER ADMINISTRATION

**Days 6–11**

**Objective:** Become capable of receiving enterprise application packages from developers, inspecting them, deploying them, validating them and performing rollback.

## Day 6 – EAR, WAR and JAR Architecture

1. What is EAR?
2. What is WAR?
3. What is JAR?
4. Enterprise application structure.
5. Java EE modules from an administrator's perspective.
6. Application modules and dependencies.
7. EJB modules.
8. `application.xml`.
9. `web.xml`.
10. `ibm-application-bnd.xml`.
11. `ibm-web-bnd.xml`.
12. Application bindings.
13. Package inspection.
14. Developer-to-middleware application handover.

## Day 7 – Application Deployment Through Admin Console

1. WebSphere application installation wizard.
2. Application installation options.
3. Deployment targets.
4. Server vs Cluster deployment.
5. Module-to-server mapping.
6. Application startup.
7. Application status verification.
8. Save and synchronize configuration.
9. Application deployment validation.
10. Deployment installation logs.

## Day 8 – Application Mapping and Bindings

1. Module-to-server mapping.
2. Module-to-cluster mapping.
3. Virtual host mapping.
4. Context root.
5. Host aliases.
6. Resource references.
7. Resource bindings.
8. JNDI names.
9. Resource mapping.
10. Common deployment mapping errors.

## Day 9 – WebSphere Classloader Architecture

1. Java classloader fundamentals.
2. Parent and Child Classloaders.
3. Application classloaders.
4. Module classloaders.
5. Classloader hierarchy.
6. Parent First.
7. Parent Last.
8. Classloader isolation.
9. ClassNotFoundException.
10. NoClassDefFoundError.
11. NoSuchMethodError.
12. Duplicate JAR conflicts.

## Day 10 – Shared Libraries and Application Dependencies

1. WebSphere shared libraries.
2. Application-level libraries.
3. Server-level libraries.
4. Cell-level and Node-level library scope.
5. Shared library configuration.
6. Library association with applications.
7. Native libraries.
8. Classpath conflicts.
9. Dependency management.
10. Enterprise application compatibility.

## Day 11 – Application Update, Rollback and Release

1. Full application installation vs Update.
2. `AdminApp.install`.
3. `AdminApp.update`.
4. Application version management.
5. Cluster application deployment.
6. Rolling application release.
7. Pre-deployment checks.
8. Post-deployment validation.
9. Deployment rollback.
10. Release change management.

### Practical Labs

- Inspect a DigiStack Bank EAR.
- Identify WAR, EJB JAR and common JAR.
- Inspect application deployment descriptors.
- Deploy an application through Admin Console.
- Map application modules to a cluster.
- Configure virtual host and context root.
- Inspect classloader settings.
- Create and associate a shared library.
- Update an application.
- Simulate failed deployment and perform rollback.

### Production Scenarios

- Application deployed but does not start.
- Application starts on one JVM but fails on another.
- ClassNotFoundException.
- NoSuchMethodError caused by JAR conflicts.
- Wrong context root.
- Wrong virtual host.
- Application works directly on WAS but not through the expected URL.
- Failed release and rollback.

### Senior Interview Preparation

Minimum 35 detailed questions.

Practise explaining:

- End-to-end EAR deployment.
- Deployment to a cluster.
- Application update and rollback.
- Classloader troubleshooting.
- Shared library selection.
- Deployment failure investigation.
- Application packaging and deployment descriptor analysis.

---

# MODULE 3 – WEBSPHERE CLUSTERING AND HIGH AVAILABILITY

**Days 12–16**

**Objective:** Understand cluster architecture and independently investigate availability, workload distribution and failover problems.

## Day 12 – Cluster Fundamentals

1. What is a WebSphere Cluster?
2. Why enterprises use clustering.
3. Cluster architecture.
4. Cluster members.
5. Application deployment to a cluster.
6. Cluster lifecycle.
7. Cluster health.
8. Cluster member availability.
9. Cluster configuration.
10. Cluster administration.

## Day 13 – Vertical and Horizontal Clustering

1. Vertical clustering.
2. Horizontal clustering.
3. Multiple JVMs on one host.
4. Multiple JVMs on separate hosts.
5. JVM-level availability.
6. Host-level availability.
7. Failure domains.
8. CPU and memory considerations.
9. Cluster resource sizing.
10. Enterprise cluster design.

## Day 14 – WebSphere Workload Management

1. Workload Management (WLM).
2. Request distribution.
3. Member weights.
4. Load distribution.
5. Cluster member health.
6. Uneven request distribution.
7. Workload management monitoring.
8. Performance impact of workload imbalance.

## Day 15 – Cluster Failover and Rolling Restart

1. JVM failure.
2. Cluster member failure.
3. Node failure.
4. Failure detection.
5. Graceful shutdown.
6. Cluster failover.
7. Rolling restart.
8. Maintenance without unnecessary downtime.
9. Recovery validation.
10. Production failover strategy.

## Day 16 – HA Manager and Core Groups

1. High Availability Manager.
2. Core Groups.
3. Core Group members.
4. Core Group coordinator.
5. Core Group bridges.
6. Failure detection.
7. High availability policies.
8. Core Group communication.
9. HA troubleshooting.
10. HA architecture in enterprise environments.

### Practical Labs

- Create a WebSphere cluster.
- Add cluster members.
- Deploy a sample application.
- Configure two JVMs on one application VM if resources permit.
- Observe cluster member health.
- Configure member weights.
- Stop one JVM and test remaining-member availability.
- Inspect HA Manager.
- Inspect Core Groups.

### Production Scenarios

- One JVM crashes.
- Cluster member becomes unavailable.
- Uneven traffic distribution.
- All cluster members unavailable.
- Core Group communication failure.
- Rolling restart unexpectedly causes downtime.

### Senior Interview Preparation

Minimum 35 detailed questions.

Focus on:

- Design a highly available WAS cluster.
- Explain vertical vs horizontal clustering.
- Explain WLM and member weights.
- Explain HA Manager and Core Groups.
- Explain rolling restart.
- Explain failure domains.
- Explain why two JVMs on one machine are not equivalent to two independent hosts.

---

# MODULE 4 – IBM HTTP SERVER AND WEBSPHERE PLUG-IN ADMINISTRATION

**Days 17–21**

**Objective:** Independently administer IHS, understand plug-in routing and troubleshoot communication between users, IHS and WebSphere.

## Day 17 – IHS Architecture and Administration

1. What is IBM HTTP Server?
2. IHS relationship with Apache HTTP Server.
3. Why banks use IHS.
4. DMZ architecture.
5. Web-tier architecture.
6. IHS installation overview.
7. IHS directory structure.
8. `httpd.conf`.
9. HTTP and HTTPS ports.
10. DocumentRoot.
11. IHS processes.
12. IHS start, stop and restart.
13. IHS access and error logs.
14. Managed vs Unmanaged IHS.
15. Web Server Definition.
16. IHS administration and configuration.
17. IHS OS users and groups.
18. IHS and Plug-in directory ownership and permissions.
19. Production permission practices using `ihsadmin` and `ihsgrp`.

## Day 18 – WebSphere Plug-in Architecture

1. Why the WebSphere Plug-in is required.
2. Plug-in request flow.
3. Plug-in architecture.
4. `mod_was_ap24_http.so`.
5. `plugin-cfg.xml`.
6. WebSphere backend connection.
7. `ServerCluster`.
8. `Server`.
9. `UriGroup`.
10. `Route`.
11. Cluster routing.
12. Plug-in logs.
13. Session affinity introduction.

## Day 19 – Web Server Definition and Plug-in Management

1. Web Server Definition.
2. Web Server Node Association.
3. Plug-in generation.
4. Plug-in propagation.
5. Configuration refresh.
6. Managed propagation.
7. Manual propagation.
8. Stale plug-in configuration.
9. Plug-in refresh interval.
10. Plug-in configuration validation.
11. Plug-in configuration backup.

## Day 20 – Virtual Hosts and Request Mapping Through IHS

1. Virtual hosts.
2. Host aliases.
3. HTTP and HTTPS aliases.
4. Context-root integration.
5. Plug-in URI matching.
6. Application mapping.
7. Hostname mismatch.
8. Port mismatch.
9. IHS routing and WebSphere application mapping.
10. Direct WAS URL vs IHS URL comparison.

## Day 21 – IHS and Plug-in Troubleshooting

1. HTTP 404 troubleshooting.
2. HTTP 500 troubleshooting.
3. HTTP 502 troubleshooting.
4. HTTP 503 troubleshooting.
5. HTTP 504 troubleshooting.
6. Backend WAS server unreachable.
7. Plug-in configuration errors.
8. IHS process unavailable.
9. IHS access log analysis.
10. IHS error log analysis.
11. Plug-in log analysis.
12. Basic SSL concepts in IHS-to-WAS communication.

### Practical Labs

- Explore the IHS installation directory.
- Inspect IHS processes.
- Read `httpd.conf`.
- Identify IHS ports.
- Inspect `plugin-cfg.xml`.
- Create a Web Server Definition.
- Generate and propagate plug-in configuration.
- Route DigiStack Bank through IHS.
- Inspect IHS and Plug-in permissions.
- Investigate stale plug-in configuration.
- Troubleshoot an application that works directly on WAS but fails through IHS.

### Production Scenarios

- HTTP 503.
- HTTP 404.
- Backend WAS server unreachable.
- Old `plugin-cfg.xml`.
- Wrong virtual host.
- Incorrect URI mapping.
- IHS process unavailable.
- IHS-to-WAS SSL connection failure.
- Incorrect file and directory permissions.

### Senior Interview Preparation

Minimum 40 detailed questions.

Focus on:

- Explain IHS-to-WAS request flow.
- How is `plugin-cfg.xml` generated?
- How do you propagate the Plug-in?
- How do you troubleshoot HTTP 503?
- Why does direct WAS access work but IHS access fail?
- What is the difference between virtual host and context root?
- How do you verify backend connectivity?
- How do you troubleshoot IHS permission issues?

---

# MODULE 5 – WEBSPHERE SESSION MANAGEMENT

**Days 22–25**

**Objective:** Understand HTTP sessions, session affinity, replication and session-loss troubleshooting.

## Day 22 – HTTP Session Fundamentals

1. HTTP statelessness.
2. What is an HTTP session?
3. Session creation and lifecycle.
4. `JSESSIONID`.
5. Cookies.
6. URL rewriting.
7. Session timeout.
8. Session invalidation.
9. Session security.
10. Session fixation.

## Day 23 – Session Affinity and Sticky Sessions

1. Why session affinity is required.
2. Sticky sessions.
3. Plug-in routing for session affinity.
4. Clone IDs.
5. Cookie behaviour.
6. JVM-local session storage.
7. Affinity configuration.
8. What happens when a JVM fails?
9. Affinity vs replication.

## Day 24 – Memory-to-Memory Replication

1. Why session replication is needed.
2. Primary session copies.
3. Backup session copies.
4. Replication domains.
5. Replication granularity.
6. Session serialization.
7. Cluster integration.
8. Replication overhead.
9. Replication failure investigation.
10. Session availability after JVM failure.

## Day 25 – Database Session Persistence

1. Database-backed session persistence.
2. Memory-to-memory vs Database persistence.
3. Session timeout tuning.
4. Session size.
5. Serialization failures.
6. Performance impact.
7. Session security.
8. Failover limitations.
9. HTTP session recovery vs transaction recovery.

### Practical Labs

- Deploy a session-enabled application.
- Inspect `JSESSIONID`.
- Change and validate session timeout.
- Test session affinity through IHS.
- Configure memory-to-memory replication if resources permit.
- Stop one JVM and test session continuity.
- Study database-backed session persistence.

### Production Scenarios

- Customer unexpectedly logged out.
- Session lost after JVM failure.
- Session replication failure.
- Session serialization error.
- Very large HTTP sessions.
- Session timeout problems.
- Login works on one JVM but not another.

### Senior Interview Preparation

Minimum 40 detailed questions.

Focus on:

- Explain `JSESSIONID`.
- Explain session affinity.
- Explain memory-to-memory replication.
- Explain database persistence.
- What happens when the primary JVM fails?
- How do you investigate unexpected customer logout?
- How do you reduce session replication overhead?
- Difference between session recovery and business transaction recovery.

---

# MODULE 6 – JVM, PERFORMANCE AND THREAD MANAGEMENT

**Days 26–31**

**Objective:** Develop the ability to investigate JVM memory, CPU, GC, thread pools and application performance issues independently.

## Day 26 – JVM Memory Architecture

1. JVM memory architecture.
2. Heap memory.
3. Non-heap memory.
4. `-Xms`.
5. `-Xmx`.
6. Young Generation.
7. Old Generation.
8. Java 8 Metaspace.
9. Thread stacks.
10. Native memory.
11. JVM memory sizing.
12. Heap vs operating-system memory.

## Day 27 – Garbage Collection

1. Garbage Collection architecture.
2. Minor GC.
3. Full GC.
4. Java 8 GC behaviour.
5. Gencon policy.
6. GC pauses.
7. Verbose GC.
8. GC log structure.
9. GC log interpretation.
10. Frequent GC troubleshooting.
11. Full GC troubleshooting.
12. GC performance impact.

## Day 28 – OutOfMemoryError and Heap Dumps

1. Types of OutOfMemoryError.
2. Java heap space error.
3. Native memory exhaustion.
4. Heap dump generation.
5. Heap dump collection.
6. Memory leaks.
7. Undersized heap.
8. Object retention.
9. Path to GC Roots.
10. Eclipse Memory Analyzer (MAT).
11. IBM HeapAnalyzer.
12. Evidence collection and heap analysis.

## Day 29 – Thread Dumps and Hung Threads

1. JVM threads.
2. Thread states.
3. Runnable threads.
4. Blocked threads.
5. Waiting threads.
6. Thread dumps.
7. Javacores.
8. Deadlocks.
9. Hung threads.
10. `WSVR0605W`.
11. Multiple thread dump comparison.
12. High CPU thread analysis.
13. IBM TMDA.
14. Thread and monitor analysis.

## Day 30 – WebSphere Thread Pools

1. WebContainer thread pool.
2. ORB thread pool.
3. Default thread pools.
4. Custom thread pools.
5. Minimum and maximum threads.
6. Thread pool exhaustion.
7. Hung thread detection.
8. Thread pool sizing.
9. Workload behaviour.
10. Thread pool vs JDBC connection pool.
11. Thread waiting on database connections.
12. Thread pool monitoring.

## Day 31 – PMI and Performance Monitoring

1. Performance Monitoring Infrastructure (PMI).
2. Performance counters.
3. Tivoli Performance Viewer.
4. CPU monitoring.
5. Heap monitoring.
6. Thread pool monitoring.
7. Connection pool monitoring.
8. Response time.
9. Throughput.
10. Application bottleneck identification.
11. Dynatrace and APM integration.
12. Monitoring WebSphere through Prometheus and Grafana concepts.
13. WebSphere log integration with ELK concepts.
14. Performance reporting and baseline comparison.

### Practical Labs

- Inspect JVM configuration.
- Configure JVM heap settings safely.
- Enable verbose GC.
- Read GC logs.
- Generate and inspect heap dumps.
- Capture multiple thread dumps.
- Identify blocked and waiting threads.
- Inspect WebContainer and ORB pools.
- Enable PMI.
- Monitor JVM and datasource counters.
- Prepare a performance report.

### Production Scenarios

- Heap reaches 95%.
- Frequent Full GC.
- OutOfMemoryError.
- JVM CPU reaches 100%.
- Application response becomes slow.
- Thread pool exhaustion.
- Hung threads.
- Deadlock.
- Native memory pressure.
- Long-running requests during peak banking traffic.

### Senior Interview Preparation

Minimum 50 detailed questions.

Include live troubleshooting:

- OOM investigation.
- High CPU investigation.
- Hung thread investigation.
- Slow response investigation.
- GC tuning.
- Thread pool exhaustion.
- PMI monitoring.
- GC and thread dump correlation.

---

# MODULE 7 – JDBC AND DATABASE CONNECTIVITY

**Days 32–36**

**Objective:** Become capable of configuring WebSphere database connectivity and troubleshooting JDBC-related production incidents.

## Day 32 – JDBC Architecture and Drivers

1. JDBC fundamentals.
2. JDBC driver types.
3. JDBC Provider.
4. PostgreSQL JDBC driver.
5. Oracle driver concepts.
6. JDBC driver classpath.
7. Driver compatibility.
8. JDBC Provider scope.
9. Driver loading.
10. WebSphere and database connectivity.

## Day 33 – DataSource, JNDI and J2C Alias

1. JDBC Provider vs DataSource.
2. JNDI architecture.
3. JNDI lookup.
4. Resource references.
5. J2C authentication alias.
6. Container-managed authentication.
7. Component-managed authentication.
8. DataSource scope.
9. Database credentials.
10. Test Connection.

## Day 34 – Connection Pool Architecture

1. Physical connections.
2. Logical connections.
3. Connection pooling.
4. Minimum connections.
5. Maximum connections.
6. Connection timeout.
7. Reap time.
8. Unused timeout.
9. Aged timeout.
10. Purge policy.
11. Statement cache.
12. Connection pool sizing.
13. Connection pool monitoring.

## Day 35 – JDBC Troubleshooting

1. ConnectionWaitTimeoutException.
2. JDBC pool exhaustion.
3. Connection leaks.
4. Stale connections.
5. Database outage.
6. Slow SQL.
7. Database connection limits.
8. Authentication failures.
9. JDBC driver errors.
10. JNDI lookup failures.
11. Pool monitoring.
12. `J2CA0045E`.
13. JDBC-related thread waiting.

## Day 36 – XA and Non-XA Database Connectivity

1. What is XA?
2. What is Non-XA?
3. Local transactions.
4. Global transactions.
5. XA datasource configuration.
6. Two-phase commit fundamentals.
7. Transaction coordinator interaction.
8. Resource recovery configuration.
9. In-doubt transaction fundamentals.
10. Database and driver compatibility.

### Practical Labs

- Install the PostgreSQL JDBC driver.
- Configure a JDBC Provider.
- Create a DataSource.
- Configure a J2C alias.
- Test the DataSource.
- Inspect connection pool settings.
- Monitor connection usage.
- Simulate controlled connection pool exhaustion.
- Simulate database connectivity failure.
- Study XA configuration.

### Production Scenarios

- ConnectionWaitTimeoutException.
- No pooled connection available.
- Connection leak.
- Stale connection.
- PostgreSQL unavailable.
- Incorrect password or expired credentials.
- JDBC driver mismatch.
- JNDI lookup failure.
- Database connection limit reached.

### Senior Interview Preparation

Minimum 50 detailed questions.

Focus on:

- JDBC Provider vs DataSource.
- JNDI lookup.
- J2C authentication alias.
- Connection pool exhaustion.
- Connection timeout.
- Purge policy.
- XA vs Non-XA.
- XA recovery.
- PostgreSQL JDBC driver troubleshooting.
- Safe connection pool sizing.

---

# MODULE 8 – TRANSACTIONS, JMS, SIBUS AND IBM MQ

**Days 37–40**

**Objective:** Understand enterprise transaction processing, messaging architecture and WebSphere-to-MQ connectivity from a middleware administrator's perspective.

## Day 37 – WebSphere Transaction Management

1. Transaction fundamentals.
2. ACID properties.
3. Transaction begin.
4. Transaction commit.
5. Transaction rollback.
6. Container-managed transactions.
7. Bean-managed transaction concepts.
8. WebSphere Transaction Service.
9. Transaction timeout.
10. Transaction logs.
11. Transaction boundaries.
12. Application and database transaction flow.

## Day 38 – Transaction Recovery

1. Transaction recovery architecture.
2. In-doubt transactions.
3. Transaction logs.
4. XA resource recovery.
5. JVM failure during a transaction.
6. Database failure during commit.
7. Recovery after restart.
8. Transaction consistency.
9. Transaction recovery troubleshooting.
10. Banking fund transfer consistency.

## Day 39 – IBM MQ Architecture

1. What is IBM MQ?
2. Queue Manager.
3. Local queues.
4. Remote queues.
5. Transmission queues.
6. Dead Letter Queue.
7. MQ channels.
8. MQ listeners.
9. Persistent messages.
10. Non-persistent messages.
11. MQ message flow.
12. Queue depth.
13. Queue manager connectivity.
14. WebSphere-to-MQ communication.

## Day 40 – JMS, SIBus and WebSphere Messaging Administration

### JMS

1. JMS Provider.
2. Connection Factory.
3. Queue and Topic.
4. Activation Specification.
5. Message-Driven Bean (MDB).
6. JMS resource configuration.
7. JMS troubleshooting.

### SIBus

8. Service Integration Bus.
9. Bus Members.
10. Destinations.
11. Messaging Engines.
12. Queue and Topic Destinations.
13. SIBus monitoring.
14. SIBus troubleshooting.

### IBM MQ Integration

15. WAS-to-MQ connectivity.
16. MQ client connection concepts.
17. MQ channels.
18. JMS resources using IBM MQ.
19. Stuck messages.
20. Dead Letter Queue investigation.

### Other WebSphere Resources

21. WebSphere Work Managers.
22. Dynamic Cache.
23. Cache invalidation.
24. Stale cached application data.

### Practical Labs

- Inspect Transaction Service configuration.
- Examine transaction logs.
- Inspect transaction timeout settings.
- Explore MQ Queue Managers.
- Inspect queues, channels and listeners.
- Inspect JMS resources.
- Inspect SIBus configuration.
- Monitor queue depth.
- Investigate a controlled messaging failure.
- Study Dynamic Cache configuration.

### Production Scenarios

- Fund transfer times out.
- Transaction becomes in-doubt.
- MQ unavailable.
- Queue depth increases continuously.
- MQ channel stops.
- JMS resource fails.
- Message consumer stops processing.
- Message goes to DLQ.
- Work Manager saturation.
- Stale cached banking information.

### Senior Interview Preparation

Minimum 45 detailed questions.

Focus on:

- Explain XA recovery.
- Explain in-doubt transactions.
- Explain IBM MQ message flow.
- Explain SIBus architecture.
- Explain JMS Connection Factories and Activation Specifications.
- Troubleshoot stuck MQ messages.
- Explain persistent vs non-persistent messages.
- Difference between SIBus and IBM MQ.
- Difference between message delivery and business transaction completion.
- Difference between session replication and transaction recovery.

---

# MODULE 9 – SECURITY, LDAP, LTPA AND SSL/TLS

**Days 41–45**

**Objective:** Independently understand and administer enterprise WebSphere security, LDAP integration, SSO and certificate management.

## Day 41 – WebSphere Security Fundamentals

1. Global security.
2. Administrative security.
3. Application security.
4. Authentication.
5. Authorization.
6. User registry.
7. Security roles.
8. Least privilege.
9. Administrative access.
10. WebSphere security architecture.

## Day 42 – LDAP and Federated Repositories

1. LDAP fundamentals.
2. Active Directory concepts.
3. Federated repositories.
4. Bind DN.
5. Base DN.
6. User and group mappings.
7. LDAP filters.
8. LDAP connectivity.
9. LDAP authentication.
10. LDAP authentication failure troubleshooting.

## Day 43 – LTPA and Single Sign-On

1. LTPA token.
2. LTPA keys.
3. Key exchange.
4. Single Sign-On.
5. Token expiry.
6. SSO across cells.
7. LTPA troubleshooting.
8. Clock synchronization.
9. Hostname considerations.
10. LTPA security.

## Day 44 – SSL/TLS and Certificate Architecture

1. SSL fundamentals.
2. TLS architecture.
3. SSL/TLS handshake.
4. WebSphere SSL architecture.
5. Keystore.
6. Truststore.
7. Personal certificate.
8. Signer certificate.
9. Root certificate.
10. Intermediate certificate.
11. Certificate chains.
12. IHS and WAS SSL.
13. Keyring concepts.
14. Certificate expiry.
15. WebSphere SSL configuration.

## Day 45 – Certificate Renewal and SSL Troubleshooting

1. Certificate replacement.
2. Certificate renewal.
3. Signer import.
4. Certificate-chain validation.
5. Subject Alternative Name (SAN).
6. TLS protocol versions.
7. Cipher suites.
8. SSLHandshakeException.
9. IHS-to-WAS trust.
10. Plug-in SSL configuration.
11. Java SSL debugging.
12. IBM GSKit.
13. `gsk8capicmd_64`.
14. WebSphere certificate administration.
15. Certificate renewal without unexpected service interruption.

### Compliance Coverage

- PCI-DSS concepts.
- SOX concepts.
- Least privilege.
- Access reviews.
- Patch SLAs.
- Audit evidence.
- Change records.
- Secure administrative practices.

### Practical Labs

- Inspect WebSphere global security.
- Inspect application security roles.
- Study LDAP configuration.
- Inspect federated repositories.
- Inspect LTPA settings.
- Examine LTPA keys and exchange.
- Create or inspect lab certificates.
- Inspect keystores and truststores.
- Import a signer certificate.
- Validate certificate chains.
- Troubleshoot controlled SSL trust failures.
- Examine IHS Plug-in key database files.

### Production Scenarios

- Administrative console login failure.
- LDAP unavailable.
- Incorrect LDAP Bind DN.
- SSO failure.
- LTPA token expiry.
- Certificate expired.
- Missing intermediate certificate.
- SSLHandshakeException.
- IHS-to-WAS trust failure.
- Node-to-DMGR certificate communication failure.

### Senior Interview Preparation

Minimum 45 detailed questions.

Focus on:

- Keystore vs Truststore.
- Personal vs Signer Certificate.
- LDAP Bind DN and Base DN.
- Federated repositories.
- LTPA key exchange.
- SSL handshake troubleshooting.
- Certificate renewal.
- PCI-DSS and SOX operational responsibilities.

---

# MODULE 10 – LINUX, NETWORKING AND PRODUCTION OPERATIONS

**Days 46–49**

**Objective:** Develop the Linux and networking knowledge required to investigate middleware production problems independently.

## Day 46 – Linux Process and Service Management

1. Linux process fundamentals.
2. PID and Parent PID.
3. WebSphere processes.
4. IHS processes.
5. IBM MQ processes.
6. CPU utilisation.
7. Memory utilisation.
8. Linux users and groups.
9. Process ownership.
10. Service management.
11. Process lifecycle.
12. JVM process identification.

## Day 47 – Linux Filesystem and Permissions

1. Linux filesystem fundamentals.
2. Mount points.
3. Disk utilisation.
4. Inodes.
5. File ownership.
6. File permissions.
7. Linux groups.
8. Log directory permissions.
9. IHS and Plug-in permissions.
10. Service account permissions.
11. Safe log cleanup.
12. File descriptors.
13. Disk-full troubleshooting.
14. Permission-related WebSphere startup failures.

## Day 48 – Networking and Connectivity

1. IP addresses.
2. DNS.
3. Routing.
4. TCP and UDP.
5. Listening ports.
6. Firewall.
7. SELinux.
8. Network latency.
9. Connection refused.
10. Connection timeout.
11. Hostname resolution.
12. WAS-to-database connectivity.
13. IHS-to-WAS connectivity.
14. Port availability investigation.
15. Network connectivity testing.

## Day 49 – WebSphere Logs and Production Diagnostics

1. `SystemOut.log`.
2. `SystemErr.log`.
3. `native_stdout.log`.
4. `native_stderr.log`.
5. FFDC.
6. `trace.log`.
7. IHS access log.
8. IHS error log.
9. Plug-in log.
10. Node Agent logs.
11. SyncNode logs.
12. Log rotation.
13. Trace enablement.
14. Trace disablement.
15. Health checks.
16. Monitoring evidence.
17. IBM MustGather concepts.
18. Diagnostic evidence collection.
19. IBM support case preparation.
20. Incident report preparation.

### Important Linux Tools and Commands

- `top`
- `ps`
- `free`
- `vmstat`
- `iostat`
- `df`
- `du`
- `find`
- `grep`
- `tail`
- `less`
- `journalctl`
- `dmesg`
- `ss`
- `netstat`
- `lsof`
- `nc`
- `curl`
- `ping`
- `getent`

### Practical Labs

- Identify WebSphere processes.
- Investigate a stopped service.
- Check CPU and memory.
- Check disk space and inodes.
- Investigate ownership and permissions.
- Test DNS and port connectivity.
- Investigate a controlled network failure.
- Locate SystemOut, SystemErr and FFDC.
- Correlate IHS and Plug-in logs.
- Prepare a production incident report.

### Production Scenarios

- Filesystem full.
- Inodes exhausted.
- Incorrect log permissions.
- SOAP port blocked.
- DNS resolution failure.
- Database unreachable.
- IHS cannot reach WAS.
- Log directory growing rapidly.
- Trace left enabled and causing excessive logging.
- Incorrect service user permissions.

### Senior Interview Preparation

Minimum 35 detailed questions.

Focus on:

- How do you investigate disk full?
- How do you identify a JVM process?
- Difference between connection refused and connection timeout.
- How do you troubleshoot DNS?
- How do you correlate IHS and WebSphere logs?
- When should trace be enabled?
- How do you collect diagnostic evidence?
- How do you prepare a MustGather?

---

# MODULE 11 – AUTOMATION, BACKUP, RECOVERY, MAINTENANCE AND MIGRATION

**Days 50–55**

**Objective:** Develop the skills needed to automate, maintain, recover and upgrade enterprise middleware environments.

## Day 50 – wsadmin and Jython Fundamentals

1. What is wsadmin?
2. SOAP connection.
3. RMI connection concepts.
4. Interactive mode.
5. Script mode.
6. Jython fundamentals.
7. AdminControl.
8. AdminConfig.
9. AdminApp.
10. AdminTask.
11. Query server status.
12. Start and stop servers.
13. Application deployment.
14. Configuration changes.

## Day 51 – Advanced wsadmin and Ansible Automation

1. Advanced Jython scripting.
2. Script error handling.
3. Script validation.
4. Bulk configuration.
5. Server restart automation.
6. EAR deployment automation.
7. Heap configuration automation.
8. Ansible architecture.
9. Ansible inventory.
10. Playbooks.
11. Variables.
12. Tasks and handlers.
13. Roles.
14. Health checks.
15. Log collection.
16. Deployment validation.
17. Jenkins pipeline concepts.
18. Automation safety and change control.

## Day 52 – Backup and Recovery

1. `backupConfig.sh`.
2. `restoreConfig.sh`.
3. DMGR backup.
4. Profile backup.
5. Configuration repository.
6. Application backup.
7. JDBC and JMS configuration considerations.
8. Node recovery.
9. DMGR recovery.
10. Backup validation.
11. RPO and RTO.
12. Recovery testing.
13. Configuration permissions after restore.

## Day 53 – Installation Manager and Fixpack Maintenance

1. IBM Installation Manager.
2. Repository configuration.
3. WebSphere Fixpacks.
4. Interim fixes.
5. Java updates.
6. Prerequisite checks.
7. Maintenance planning.
8. Backup before maintenance.
9. Fixpack application.
10. Post-fixpack verification.
11. Rollback.
12. Downtime and change windows.
13. Production maintenance validation.

## Day 54 – WebSphere Migration and Compatibility

1. WAS 8.5.5 to WAS 9.x migration concepts.
2. In-place migration.
3. Side-by-side migration.
4. Profile migration.
5. Application compatibility.
6. Java compatibility.
7. JDBC driver compatibility.
8. IHS and Plug-in compatibility.
9. Configuration differences.
10. Migration testing.
11. Cutover.
12. Rollback planning.

## Day 55 – Capacity Planning, High Availability and DR Architecture

1. CPU sizing.
2. Memory sizing.
3. Heap sizing.
4. Thread pool sizing.
5. JDBC connection pool sizing.
6. Storage capacity.
7. Application throughput.
8. Transactions per second (TPS).
9. Active-Passive DR.
10. HA vs DR.
11. RTO and RPO.
12. DR topology.
13. Configuration synchronization.
14. DR testing.
15. Business continuity.

### Practical Labs

- Query server status through wsadmin.
- Start and stop a lab server through wsadmin.
- Inspect and modify configuration safely.
- Write a Jython script.
- Create an Ansible inventory.
- Create an Ansible health-check playbook.
- Collect logs using automation.
- Back up a disposable lab profile.
- Validate a backup and recovery procedure.
- Prepare a fixpack maintenance checklist.
- Prepare a migration compatibility checklist.
- Prepare a DigiStack Bank capacity and DR design.

### Production Scenarios

- wsadmin connection failure.
- Jython script failure.
- Bulk deployment failure.
- DMGR configuration corruption.
- Node recovery failure.
- Fixpack installation failure.
- Java compatibility issue.
- Migration configuration mismatch.
- Infrastructure capacity shortage.
- DR recovery exceeds RTO.

### Senior Interview Preparation

Minimum 50 detailed questions.

Include live scripting:

- Query server status.
- Start and stop a server.
- Deploy an EAR.
- Update a JVM setting.
- Explain AdminApp, AdminTask, AdminConfig and AdminControl.
- Explain Ansible automation.
- Explain backup and restore.
- Explain fixpack rollback.
- Explain side-by-side migration.
- Explain enterprise DR design.

---

# MODULE 12 – SENIOR INTERVIEW AND PRODUCTION SIMULATION

**Days 56–60**

**Objective:** Move from learning individual WebSphere topics to demonstrating the technical judgment and communication expected from a 10-year experienced administrator.

This is an assessment module. It will test your ability to investigate, make decisions, explain root causes and defend your technical answers.

## Day 56 – Daily, Weekly and Monthly Production Operations

1. Daily WebSphere health checks.
2. Cluster health.
3. JVM health.
4. Thread pool health.
5. JDBC pool health.
6. Database connectivity.
7. IBM MQ queue health.
8. IHS and Plug-in health.
9. Disk and filesystem checks.
10. Certificate expiry checks.
11. Log monitoring.
12. Weekly middleware reports.
13. Monthly middleware reports.
14. Capacity and trend review.
15. Production operational handover.
16. Application availability reporting.

**Practical:** Prepare a DigiStack Bank daily, weekly and monthly operations checklist.

## Day 57 – Production Deployment and Change Management

1. Change Request (CR).
2. Change impact assessment.
3. Risk assessment.
4. Pre-deployment checklist.
5. Deployment planning.
6. Production deployment window.
7. Application release.
8. Post-deployment validation.
9. Rollback criteria.
10. Emergency changes.
11. Stakeholder communication.
12. Change evidence.
13. Change closure.
14. Production handover.

**Practical:** Conduct a complete simulated DigiStack Bank application release, including validation and rollback decision-making.

## Day 58 – P1/P2 Troubleshooting and RCA Simulation

Investigate these 15 production incidents:

1. Complete application outage.
2. JVM OutOfMemoryError.
3. High CPU.
4. Hung threads.
5. JDBC connection pool exhaustion.
6. Database unavailable.
7. HTTP 503 through IHS.
8. Session loss after JVM failure.
9. IBM MQ queue buildup.
10. SSL certificate expiry.
11. DMGR unavailable.
12. Node synchronization failure.
13. Disk full.
14. Application deployment failure.
15. Slow month-end banking batch.

For every incident, explain:

1. Business impact.
2. Severity and priority.
3. Initial symptoms.
4. Scope of failure.
5. First investigation steps.
6. Logs and evidence.
7. Linux commands.
8. Admin Console checks.
9. Technical isolation.
10. Root cause.
11. Corrective action.
12. Service restoration.
13. Validation.
14. Preventive action.
15. RCA communication.

**Training rule:** You must attempt the diagnosis before receiving the complete model answer.

## Day 59 – Senior Technical and Architect Interview

### Architecture

1. Explain complete WAS ND architecture.
2. Design a highly available banking application.
3. Explain horizontal and vertical clustering.
4. Explain IHS and Plug-in request flow.
5. Explain session failover.
6. Explain JDBC and MQ integration.
7. Design a DR environment.
8. Explain multi-cell architecture.
9. Explain Load Balancer and IHS redundancy.

### Troubleshooting

10. Investigate a slow application.
11. Investigate OutOfMemoryError.
12. Investigate hung threads.
13. Investigate connection pool exhaustion.
14. Investigate SSL failure.
15. Investigate HTTP 503.
16. Investigate cluster member failure.
17. Explain IBM MustGather and support case preparation.

### Architect Questions

18. Design infrastructure for a payment application expecting 500 TPS.
19. Select node and cluster topology.
20. Estimate JVM and heap requirements.
21. Plan load balancing and DMZ layout.
22. Explain HA and DR.
23. Discuss Liberty and container modernization.
24. Explain infrastructure capacity planning.

### Practical Interview

25. Write wsadmin commands.
26. Explain Jython scripts.
27. Explain Ansible automation.
28. Explain application deployment and rollback.

## Day 60 – Complete Senior-Level Mock Interview

Conduct three interview rounds.

### Round 1 – Technical Interview

- 30 architecture and configuration questions.
- 20 troubleshooting questions.
- 10 advanced WebSphere questions.

### Round 2 – Production Incident Interview

- 10 complex banking production incidents.
- Diagnose each issue.
- Explain investigation steps.
- Explain recovery decisions.
- Defend the root cause.
- Explain the prevention plan.

### Round 3 – Managerial and Experience Interview

- Daily production responsibilities.
- Release management.
- Incident ownership.
- RCA preparation.
- Capacity planning.
- Disaster recovery.
- Critical outage communication.
- Guiding junior administrators.
- Cross-team coordination.
- Production change ownership.

### Strict Interview Assessment Rules

1. Ask one question at a time.
2. Wait for my answer.
3. Evaluate technical correctness.
4. Evaluate completeness.
5. Evaluate communication.
6. Identify missing points.
7. Provide the senior-level model answer after evaluating my attempt.
8. Ask deeper follow-up questions.
9. Do not accept vague answers such as "I will check logs and restart."
10. Test evidence-based troubleshooting.
11. Distinguish real production experience from lab experience.
12. Never encourage fabricated production experience.

### Final Evaluation Report

Evaluate these competencies:

- WAS Architecture
- Application Deployment
- Clustering and HA
- IHS and Plug-in
- Session Management
- JVM and Performance
- JDBC and Database
- Transactions and MQ
- Security and SSL
- Linux and Networking
- Automation and Recovery
- Production Troubleshooting
- Architecture and Capacity Design
- Leadership and Communication

Provide:

- Strong areas.
- Weak areas.
- Topics requiring revision.
- Labs requiring repetition.
- Interview answers requiring improvement.
- Evidence-based interview readiness assessment.
- Focused improvement plan.

---

# 4. MASTER PRODUCTION TROUBLESHOOTING SCENARIO BANK

These scenarios are the practical assessment library for the whole course. They are not separate repeated theory lessons. Each scenario must be investigated using the relevant module knowledge.

| No. | Production Issue | Main Diagnostic Focus |
|---:|---|---|
| 1 | HTTP 500 | Application exceptions and backend failures |
| 2 | HTTP 502 | IHS-to-WAS backend communication |
| 3 | HTTP 503 | Backend server availability and plug-in routing |
| 4 | HTTP 504 | Timeout and slow backend response |
| 5 | Hung threads | Javacores and thread state analysis |
| 6 | OutOfMemoryError | Heap dump and GC analysis |
| 7 | High CPU | Per-thread CPU and javacore correlation |
| 8 | JDBC pool exhaustion | PMI and datasource analysis |
| 9 | SSL handshake failure | Certificate chain and trust validation |
| 10 | Deployment failure | Package, mapping, resource and classloader checks |
| 11 | Node synchronization failure | DMGR, SOAP and node configuration |
| 12 | Port conflict | Linux process and listening-port analysis |
| 13 | Plug-in generation failure | Configuration generation and propagation |
| 14 | Cluster member failure | WLM and failover |
| 15 | Session loss | Affinity and replication |
| 16 | Slow application | GC, threads, JDBC and database correlation |
| 17 | Old application code visible | Deployment and cache investigation |
| 18 | Unexpected JVM crash | Native logs, core dump and OS investigation |
| 19 | Certificate renewal failure | Certificate chain and SSL configuration |
| 20 | Master configuration corruption | Backup and recovery |
| 21 | Node Agent unavailable | Process, SOAP and certificate communication |
| 22 | LDAP authentication failure | Federated repository and authentication |
| 23 | Database unavailable | JDBC connectivity and backend diagnosis |
| 24 | MQ unavailable | Queue manager, channels and connectivity |
| 25 | MQ queue buildup | Consumer processing and queue monitoring |
| 26 | In-doubt transaction | XA and transaction recovery |
| 27 | Work Manager saturation | Asynchronous workload capacity |
| 28 | Dynamic Cache stale data | Cache invalidation |
| 29 | Filesystem full | Disk, logs and inode investigation |
| 30 | Excessive log growth | Trace settings, log rotation and storage |

For each incident, the training must cover business impact, symptoms, initial investigation, logs, commands, configuration, root cause, recovery, validation, RCA and prevention.

---

# 5. REQUIRED INTERVIEW PREPARATION FRAMEWORK

For every module, prepare questions at four levels.

| Level | Expected Capability |
|---|---|
| Basic | Explain the concept in simple English |
| Intermediate | Explain configuration and internal working |
| Senior | Explain real production implementation and decision-making |
| Scenario-Based | Investigate an incident, find root cause and explain recovery |

## Expected Question Bank

| Module | Minimum Questions |
|---|---:|
| Module 1 – Fundamentals and Architecture | 30 |
| Module 2 – Application Deployment | 35 |
| Module 3 – Clustering and HA | 35 |
| Module 4 – IHS and Plug-in | 40 |
| Module 5 – Session Management | 40 |
| Module 6 – JVM and Performance | 50 |
| Module 7 – JDBC | 50 |
| Module 8 – Transactions and MQ | 45 |
| Module 9 – Security and SSL | 45 |
| Module 10 – Linux and Networking | 35 |
| Module 11 – Automation and Maintenance | 50 |
| Module 12 – Interview Simulation | Full mock interviews |

**Minimum dedicated question-bank target: 455 questions across Modules 1–11, plus the final mock interviews.**

Questions must be unique. If a concept appears in two different scenarios, the later question should test a different skill rather than repeat the same definition.

---

# 6. MANDATORY TEACHING FORMAT FOR EVERY LESSON

Every lesson must follow this teaching structure.

## Theory

1. Lesson objective.
2. What is the topic?
3. Why does a bank need it?
4. Explain from absolute basics.
5. Explain internal architecture.
6. Explain how it works.
7. Explain each important component.
8. Give a real DigiStack Bank story.
9. Explain the complete request or processing flow.
10. Provide architecture diagrams where useful.

## Administration

11. Admin Console configuration step by step.
12. Explain all important settings.
13. Explain relevant Linux commands.
14. Explain every command and its parameters.
15. Explain configuration files and locations.
16. Explain validation procedures.

## Practical Training

17. Explain why the lab is required.
18. List prerequisites.
19. Identify the VM for each command.
20. Mention the correct OS user.
21. Provide step-by-step instructions.
22. Explain expected output.
23. Verify success.
24. Explain common mistakes.
25. Include rollback or cleanup.
26. Explain production relevance.

## Production Knowledge

27. Explain realistic production incidents.
28. Explain business impact and priority.
29. Explain investigation step by step.
30. Identify root cause.
31. Explain corrective and preventive actions.
32. Explain recovery and validation.
33. Explain RCA preparation.

## Interview Preparation

34. Basic questions and answers.
35. Intermediate questions and answers.
36. Advanced 10-year-experience questions.
37. Scenario-based questions.
38. Explain what interviewers expect.
39. Provide a detailed senior-level answer.
40. Explain common wrong answers.
41. Provide deeper follow-up questions.
42. Teach how to explain the answer confidently.

**Teaching style:** Simple English, short sentences, one concept at a time, WHY before HOW, no unexplained jargon and no unnecessary repetition of previous lessons.

---

# 7. COURSE COMPLETION AND PROGRESS TRACKING

Each module must be tracked separately.

| Progress Category | Completion Requirement |
|---|---|
| Theory | All assigned topics explained |
| Admin Console | Configuration understood and demonstrated |
| Linux Commands | Commands executed and understood |
| Practical Labs | Successfully executed and verified |
| Production Incidents | Diagnosis and recovery explained |
| Troubleshooting | Evidence-based investigation demonstrated |
| Interview Preparation | Questions answered confidently |
| Module Assessment | Final module test completed |

A topic must not be marked completed just because it was mentioned.

A lab must not be marked completed until practical validation is performed.

Every module must finish with:

- Module summary.
- Important commands.
- Configuration file reference.
- Production lessons learned.
- Revision questions.
- Senior interview questions.
- Pending practical exercises.
- Module completion audit.
- Handover to the next module.

---

# 8. FINAL COURSE SUCCESS CRITERIA

At the end of the 60 days, you should be able to demonstrate the following.

## Technical Administration

- Explain WebSphere ND architecture without referring to notes.
- Administer DMGR, Node Agents and application servers.
- Deploy and roll back enterprise applications.
- Administer IHS and Plug-in.
- Administer JDBC and MQ integration.
- Manage WebSphere security and SSL.
- Understand clustering, WLM and failover.
- Perform backup, maintenance and recovery.

## Production Troubleshooting

- Investigate application outages.
- Diagnose JVM memory and CPU problems.
- Analyse javacores and heap dumps.
- Investigate thread and connection pool exhaustion.
- Troubleshoot SSL certificate failures.
- Troubleshoot application deployment.
- Investigate cluster and session failures.
- Correlate Linux, IHS, Plug-in, WAS and database evidence.
- Prepare a professional RCA.

## Senior-Level Responsibilities

- Conduct production changes safely.
- Plan application releases.
- Prepare capacity assessments.
- Design high-availability architecture.
- Understand DR requirements.
- Automate administration tasks.
- Handle P1/P2 incidents.
- Communicate with application, database, Linux, network and security teams.
- Guide junior middleware administrators.
- Defend technical decisions during senior interviews.

---

# END OF MASTER COURSE

**60 DAYS | 12 MODULES | 455+ DEDICATED INTERVIEW QUESTIONS | PRACTICAL LABS | PRODUCTION TROUBLESHOOTING | ENTERPRISE BANKING CAPSTONE**

