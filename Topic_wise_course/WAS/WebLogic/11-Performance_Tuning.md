
# IBM WebSphere Performance Tuning – Zero to Master

## Updated Master Syllabus with Module-wise Practical Labs and Enterprise Capstone

**Course:** IBM WebSphere Performance Tuning – Zero to Master  
**Total Lessons:** 66  
**Total Modules:** 10  
**Module Practical Labs:** 10  
**Final Project:** DigiStack Bank – Enterprise WebSphere Performance Engineering  
**Target Role:** Senior IBM WebSphere Performance Tuning / Middleware Administrator

---

# 1. Course Objective

The objective of this course is to develop practical skills required to work as a Senior IBM WebSphere Performance Tuning Administrator.

This course covers the complete performance engineering lifecycle:

- Performance fundamentals
- Linux server performance
- JVM memory management
- Garbage collection
- Java thread management
- JDBC and database performance
- WebSphere communication and application performance
- Cluster and load balancing
- Performance testing
- Advanced diagnostics
- PMI and Tivoli Performance Viewer (TPV)
- Prometheus and Grafana
- ELK Stack
- Production incident management
- Capacity planning
- Enterprise performance engineering

The training will use a simulated enterprise banking application called **DigiStack Bank**.

# 2. Course Structure

| Level | Modules | Lessons |
|---|---|---|
| Level 1 – Beginner | Modules 1–4 | 1–23 |
| Level 2 – Advanced | Modules 5–7 | 24–47 |
| Level 3 – Expert | Modules 8–9 | 48–60 |
| Level 4 – Master | Module 10 | 61–66 |
| **Total** | **10 Modules** | **66 Lessons** |

---

# LEVEL 1 – BEGINNER

# Module 1 – Performance Tuning Fundamentals

**Lessons 1–6**

| Lesson | Topic |
|---|---|
| 1 | Performance Tuning Basics |
| 2 | Performance Fundamentals – CPU, RAM, Disk and Network |
| 3 | Response Time, Throughput, Latency and Concurrency |
| 4 | WebSphere Architecture for Performance |
| 5 | Performance Bottleneck Identification |
| 6 | Linux Performance Practical Lab |

## Module Practical Lab 1 – Linux Server Performance Investigation

### Scenario

DigiStack Bank customers complain that the banking dashboard takes 10 seconds to load.

Investigate whether the problem is related to CPU, memory, disk or network resources.

### Lab Tasks

1. Monitor CPU utilization.
2. Monitor memory and swap utilization.
3. Investigate disk I/O performance.
4. Check filesystem utilization.
5. Monitor network connectivity.
6. Identify WebSphere Java processes.
7. Investigate high CPU and memory usage.
8. Identify whether the slow application is affected by server resources.
9. Prepare a performance investigation report.

### Tools

- `top`
- `free`
- `vmstat`
- `iostat`
- `df`
- `du`
- `ps`
- `sar`
- `ping`
- `ss`

### Expected Deliverable

Linux Server Performance Investigation Report.

---

# Module 2 – JVM Memory Management

**Lessons 7–12**

| Lesson | Topic |
|---|---|
| 7 | JVM Architecture and Memory Fundamentals |
| 8 | JVM Heap Sizing and Configuration |
| 9 | JVM Memory Monitoring and Troubleshooting |
| 10 | JVM Memory Leak Troubleshooting |
| 11 | JVM Memory Practical Lab |
| 12 | JVM Memory Assessment |

## Module Practical Lab 2 – WebSphere JVM Memory Management

### Scenario

After thousands of banking transactions, WebSphere JVM memory utilization gradually increases.

Investigate whether the problem is caused by insufficient heap sizing or a possible memory leak.

### Lab Tasks

1. Understand WebSphere JVM memory settings.
2. Check initial and maximum heap sizes.
3. Configure initial heap size.
4. Configure maximum heap size.
5. Restart the application server.
6. Monitor JVM memory utilization.
7. Generate application load.
8. Observe heap utilization under load.
9. Collect heap dumps.
10. Investigate simulated memory leaks.
11. Compare heap utilization before and after tuning.
12. Prepare a JVM memory tuning report.

### Tools

- WebSphere Admin Console
- Linux commands
- JVM diagnostic tools
- `jcmd` where supported
- Heap dump analysis tools

### Expected Deliverable

JVM Memory Analysis and Tuning Report.

---

# Module 3 – Garbage Collection Management

**Lessons 13–17**

| Lesson | Topic |
|---|---|
| 13 | Garbage Collection Basics |
| 14 | GC Policies and Collectors |
| 15 | Verbose GC Configuration |
| 16 | GC Log Analysis |
| 17 | GC Troubleshooting |

## Module Practical Lab 3 – WebSphere Garbage Collection Analysis

### Scenario

DigiStack Bank money transfer requests occasionally freeze for several seconds.

Investigate whether long garbage collection pauses are affecting application response time.

### Lab Tasks

1. Enable verbose GC.
2. Locate GC log files.
3. Generate application load.
4. Collect GC logs.
5. Identify garbage collection frequency.
6. Analyze minor and major collections.
7. Analyze GC pause duration.
8. Identify memory pressure.
9. Compare GC behaviour under different heap configurations.
10. Prepare GC tuning recommendations.

### Tools

- WebSphere Admin Console
- Verbose GC logs
- IBM-supported GC analysis tools

### Expected Deliverable

Garbage Collection Analysis Report.

---

# Module 4 – Java Threads and WebSphere Thread Management

**Lessons 18–23**

| Lesson | Topic |
|---|---|
| 18 | Java Thread Fundamentals |
| 19 | WebContainer Thread Pool Configuration |
| 20 | Thread Dump Analysis – Fundamentals |
| 21 | Hung Threads, Stuck Threads and Deadlocks |
| 22 | WebContainer Thread Pool Exhaustion |
| 23 | Thread Management Practical Lab and Assessment |

## Module Practical Lab 4 – WebContainer Thread Pool Troubleshooting

### Scenario

During salary-credit processing, thousands of DigiStack Bank customers access the application.

Requests start waiting, and customers experience timeouts.

### Lab Tasks

1. Understand Java threads.
2. Locate WebContainer thread pool settings.
3. Configure minimum and maximum threads.
4. Generate concurrent HTTP requests.
5. Monitor active and available threads.
6. Simulate thread pool exhaustion safely.
7. Collect multiple thread dumps.
8. Identify blocked and waiting threads.
9. Investigate stuck and hung threads.
10. Understand deadlock scenarios.
11. Recommend corrective actions.

### Tools

- WebSphere Admin Console
- wsadmin
- Linux commands
- Apache JMeter
- Thread dumps

### Expected Deliverable

WebSphere Thread Pool Troubleshooting Report.

---

# LEVEL 2 – ADVANCED

# Module 5 – Database Performance Tuning

**Lessons 24–31**

| Lesson | Topic |
|---|---|
| 24 | JDBC Fundamentals |
| 25 | JDBC Provider and Datasource |
| 26 | JDBC Connection Pool Fundamentals |
| 27 | JDBC Connection Pool Sizing |
| 28 | JDBC Performance Troubleshooting |
| 29 | Connection Leaks and Detection |
| 30 | Prepared Statement Cache |
| 31 | Database Performance – PostgreSQL and Oracle |

## Module Practical Lab 5 – DigiStack Bank JDBC and PostgreSQL Performance

### Scenario

Money transfer requests take 15 seconds because of database delays and JDBC connection exhaustion.

### Lab Tasks

1. Configure PostgreSQL JDBC driver.
2. Create WebSphere JDBC Provider.
3. Create DigiStack datasource.
4. Configure connection pool properties.
5. Test datasource connectivity.
6. Monitor connection pool usage.
7. Generate concurrent database requests.
8. Simulate JDBC connection exhaustion.
9. Investigate connection leaks.
10. Investigate slow SQL queries.
11. Analyze PostgreSQL execution plans.
12. Configure prepared statement caching.
13. Compare performance before and after tuning.

### Tools

- WebSphere ND
- PostgreSQL 16
- SQL
- wsadmin
- Apache JMeter

### Expected Deliverable

JDBC Connection Pool and PostgreSQL Performance Tuning Report.

---

# Module 6 – WebSphere Communication and Application Performance Tuning

**Lessons 32–40**

| Lesson | Topic |
|---|---|
| 32 | ORB Thread Pool |
| 33 | HTTP Transport Tuning |
| 34 | IBM HTTP Server Performance Tuning |
| 35 | WebSphere Plugin Performance Tuning |
| 36 | Session Management |
| 37 | Dynamic Cache |
| 38 | Application Performance |
| 39 | JMS and IBM MQ Performance |
| 40 | WebSphere Transaction Performance |

## Module Practical Lab 6 – End-to-End WebSphere Application Performance

### Scenario

Some DigiStack Bank requests are fast while others are slow.

Investigate whether the problem is caused by IHS, WebSphere Plugin, WebSphere, application processing, JMS or transaction management.

### Lab Tasks

1. Investigate ORB thread pool configuration.
2. Investigate HTTP transport settings.
3. Monitor IHS performance.
4. Analyze IHS access and error logs.
5. Analyze `plugin-cfg.xml`.
6. Investigate plugin routing and connection behaviour.
7. Test session management.
8. Test session persistence.
9. Configure and test Dynamic Cache.
10. Measure application response time.
11. Investigate JMS and IBM MQ performance.
12. Analyze transaction response times.
13. Simulate slow application requests.

### Tools

- WebSphere ND
- IHS 9.0.5.28
- WebSphere Plugin
- PostgreSQL
- IBM MQ
- Apache JMeter

### Expected Deliverable

End-to-End Application Performance Report.

---

# Module 7 – Cluster, Load Balancing and Performance Testing

**Lessons 41–47**

| Lesson | Topic |
|---|---|
| 41 | Cluster Performance |
| 42 | Load Balancing |
| 43 | Network Performance |
| 44 | Performance Testing |
| 45 | JMeter Practical |
| 46 | Performance Baselines |
| 47 | WebSphere Workload Management (WLM) |

## Module Practical Lab 7 – WebSphere Cluster Load and Performance Testing

### Scenario

DigiStack Bank experiences heavy traffic during salary-credit processing.

One JVM receives more requests than another, causing uneven workload distribution.

### Lab Tasks

1. Create or use a WebSphere cluster.
2. Configure multiple cluster members.
3. Deploy the application to the cluster.
4. Configure IHS plugin-based load balancing.
5. Generate requests through IHS.
6. Monitor traffic distribution.
7. Configure JMeter test scenarios.
8. Perform load testing.
9. Perform stress testing.
10. Compare standalone and cluster performance.
11. Stop one cluster member.
12. Observe failover and traffic distribution.
13. Establish performance baselines.
14. Understand and test WLM behaviour.

### Tools

- WebSphere ND
- IHS
- Apache JMeter
- Linux
- PostgreSQL

### Expected Deliverable

Cluster Load Testing and Performance Baseline Report.

---

# LEVEL 3 – EXPERT

# Module 8 – Advanced Performance Diagnostics

**Lessons 48–54**

| Lesson | Topic |
|---|---|
| 48 | Advanced Thread Dump Analysis |
| 49 | Heap Dump Analysis |
| 50 | Native Memory |
| 51 | CPU Troubleshooting |
| 52 | GC Expert Analysis |
| 53 | Advanced PMI Analysis and WebSphere Built-in Performance Tools |
| 54 | JVM Classloader and JIT Performance |

## Special Coverage – Lesson 53: PMI and TPV

Topics included:

1. PMI architecture and working principles.
2. PMI configuration in WebSphere Admin Console.
3. PMI monitoring levels.
4. PMI counters and performance metrics.
5. Tivoli Performance Viewer architecture.
6. Tivoli Performance Viewer implementation.
7. Monitoring WebSphere JVM performance.
8. TPV graphs, reports and data analysis.
9. WebSphere Performance Advisor.
10. Performance recommendations and tuning suggestions.
11. Practical PMI and TPV lab.

## Module Practical Lab 8 – Advanced Diagnostics and PMI/TPV

### Scenario

DigiStack Bank is slow even though CPU and memory utilization appear normal.

Investigate internal WebSphere performance using advanced diagnostic and monitoring tools.

### Lab Tasks

1. Collect multiple thread dumps.
2. Analyze blocked and waiting threads.
3. Collect heap dumps.
4. Investigate heap dump contents.
5. Investigate native memory.
6. Troubleshoot high CPU.
7. Perform advanced GC analysis.
8. Configure PMI.
9. Understand PMI monitoring levels.
10. Monitor JVM performance counters.
11. Monitor WebContainer thread pool counters.
12. Monitor JDBC connection pool counters.
13. Configure and use TPV.
14. Analyze TPV graphs and reports.
15. Review Performance Advisor recommendations.
16. Configure and investigate Request Metrics.
17. Correlate application response time with JVM and database metrics.

### Tools

- WebSphere Admin Console
- PMI
- TPV
- Performance Advisor
- Request Metrics
- IBM diagnostic tools

### Expected Deliverable

Advanced WebSphere Diagnostics and PMI/TPV Report.

---

# Module 9 – Enterprise Monitoring and Automation

**Lessons 55–60**

| Lesson | Topic |
|---|---|
| 55 | wsadmin Performance Automation |
| 56 | Prometheus and Grafana |
| 57 | ELK Stack |
| 58 | Production Incident Handling and WebSphere Troubleshooting Tools |
| 59 | Capacity Planning |
| 60 | End-to-End Performance Correlation |

## Module Practical Lab 9 – Enterprise Monitoring and Production Incident Management

### Scenario

DigiStack Bank wants centralized monitoring for WebSphere, IHS, PostgreSQL, IBM MQ and Linux infrastructure.

### Lab Tasks

1. Write wsadmin performance monitoring scripts.
2. Automate JVM monitoring.
3. Automate thread pool monitoring.
4. Collect performance metrics.
5. Install and configure Prometheus.
6. Configure appropriate exporters or metric collectors.
7. Integrate metrics with Prometheus.
8. Build Grafana dashboards.
9. Configure Filebeat.
10. Configure Logstash.
11. Configure Elasticsearch.
12. Configure Kibana dashboards.
13. Collect WebSphere SystemOut and SystemErr logs.
14. Analyze FFDC files.
15. Investigate JDBC pool exhaustion.
16. Investigate high CPU incidents.
17. Collect thread and heap dumps.
18. Investigate Request Metrics and diagnostic traces.
19. Prepare capacity planning reports.
20. Correlate IHS, WebSphere, PostgreSQL and IBM MQ performance.

### Tools

- wsadmin
- Prometheus
- Grafana
- Filebeat
- Logstash
- Elasticsearch
- Kibana
- Linux

### Expected Deliverable

Enterprise Monitoring Dashboard and Production Incident Report.

---

# LEVEL 4 – MASTER

# Module 10 – Enterprise Performance Engineering

**Lessons 61–66**

| Lesson | Topic |
|---|---|
| 61 | Advanced Performance Tuning Methodology |
| 62 | Performance Tuning Automation and Optimization |
| 63 | Enterprise Capacity and Scalability Engineering |
| 64 | Production Performance RCA and Prevention |
| 65 | End-to-End Banking Performance Engineering |
| 66 | Enterprise Performance Tuning Capstone Project |

## Module Practical Lab 10 – Enterprise Performance Engineering

### Scenario

DigiStack Bank expects a fivefold increase in customer traffic during festival season.

You must identify bottlenecks, optimize the environment, establish capacity and demonstrate performance improvements.

### Lab Tasks

1. Establish performance tuning methodology.
2. Review existing performance baselines.
3. Identify performance bottlenecks.
4. Automate performance data collection.
5. Tune JVM memory and GC.
6. Optimize WebContainer and ORB thread pools.
7. Optimize JDBC connection pools.
8. Review database performance.
9. Tune IHS and WebSphere plugin.
10. Analyze cluster scalability.
11. Perform capacity planning.
12. Conduct load and stress testing.
13. Investigate production incidents.
14. Perform root cause analysis.
15. Validate all tuning changes.
16. Prepare the enterprise performance engineering report.

### Tools

Entire DigiStack environment.

### Expected Deliverable

DigiStack Enterprise Performance Engineering Report.

---

# PART 2 – FINAL BIG LAB

# DigiStack Bank – Enterprise WebSphere Performance Engineering Project

**Project Type:** Enterprise Banking Application Performance Engineering  
**Role:** Senior WebSphere Performance Tuning Administrator  
**Application:** DigiStack Bank Core Banking System  
**Environment:** VMware-based multi-VM enterprise lab

## 1. Project Objective

Combine all 10 modules and 66 lessons into one enterprise-level performance engineering project.

You will build, baseline, load-test, monitor, troubleshoot, tune, validate and document the complete DigiStack Bank environment.

## 2. Target Enterprise Architecture

```text
                 BANK CUSTOMERS
                       |
                       |
              Web Browser / Channels
                       |
                       |
             VM3 - IBM HTTP Server
                IHS 9.0.5.28
                       |
                 WAS Plugin
                       |
                       |
              WEBSHERE ND CLUSTER
                       |
              -------------------
              |                 |
          JVM MEMBER 1      JVM MEMBER 2
              |                 |
              -------------------
                       |
          -----------------------------
          |                           |
          |                           |
      VM2 - PostgreSQL 16         IBM MQ VM
          |                           |
          |                           |
      Banking DB                 JMS Queues
          |                           |
          -----------------------------
                       |
                BANKING SERVICES
                       |
              MONITORING PLATFORM
                       |
          -----------------------------
          |             |             |
        PMI/TPV      Prometheus      ELK
                         |
                      Grafana
```

Additional application nodes and monitoring VMs will be introduced when required.

## 3. Infrastructure Planning

| VM | Component | Responsibility |
|---|---|---|
| VM1 | WebSphere ND 9.0.5.28 | DMGR and initial application node |
| VM2 | PostgreSQL 16 | Banking database |
| VM3 | IHS 9.0.5.28 | HTTP Server and WebSphere Plugin |
| VM4 | Additional WAS node | Cluster expansion |
| VM5 | IBM MQ | Messaging and JMS |
| Monitoring VM | Prometheus, Grafana, ELK | Centralized monitoring |

## 4. Final Project – 14 Implementation Phases

| Phase | Project Activity | Related Modules |
|---|---|---|
| 1 | Establish DigiStack infrastructure and application architecture | 1, 6, 7 |
| 2 | Establish initial performance baselines | 1, 7, 8 |
| 3 | Configure JVM heap and GC | 2, 3 |
| 4 | Tune WebContainer and ORB thread pools | 4, 6 |
| 5 | Tune JDBC connection pools and PostgreSQL | 5 |
| 6 | Tune IHS and WebSphere plugin | 6 |
| 7 | Configure PMI, TPV and Request Metrics | 8 |
| 8 | Build Prometheus and Grafana monitoring | 9 |
| 9 | Integrate ELK log monitoring | 9 |
| 10 | Perform JMeter load and stress testing | 7, 10 |
| 11 | Simulate production performance incidents | All |
| 12 | Perform root cause analysis and tuning | All |
| 13 | Repeat performance tests and compare results | All |
| 14 | Prepare final performance engineering report | 10 |

## 5. Production Incidents to Troubleshoot

| No. | Incident | Investigation |
|---|---|---|
| 1 | WebSphere high CPU | Identify CPU-consuming processes and threads |
| 2 | JVM heap exhaustion | Investigate heap usage and dumps |
| 3 | Frequent and long GC pauses | Analyze verbose GC logs |
| 4 | WebContainer thread pool exhaustion | Investigate active and waiting threads |
| 5 | Hung and blocked threads | Analyze thread dumps |
| 6 | JDBC connection pool exhaustion | Investigate connection usage and leaks |
| 7 | PostgreSQL slow queries | Analyze SQL and execution plans |
| 8 | IBM MQ queue buildup | Investigate consumers and message processing |
| 9 | IHS and plugin performance problems | Investigate routing and connections |
| 10 | Slow banking transactions | Trace the complete request flow |
| 11 | Uneven cluster load distribution | Investigate workload distribution |
| 12 | Application response-time degradation | Correlate application and infrastructure metrics |
| 13 | Memory leak | Compare heap dumps and retained objects |
| 14 | Cluster member crash | Investigate logs, JVM and cluster recovery |

## 6. Performance Testing Methodology

Follow this process for every major tuning exercise.

1. **Establish Baseline:** Record existing CPU, memory, heap, GC, thread, JDBC, response-time and throughput metrics.
2. **Generate Load:** Execute repeatable workload scenarios using JMeter.
3. **Identify Bottleneck:** Analyze metrics, logs, thread dumps, heap dumps and database performance.
4. **Make Controlled Changes:** Modify the relevant configuration.
5. **Repeat Testing:** Run the same workload again under comparable conditions.
6. **Compare Results:** Compare response time, throughput, errors and resource utilization.
7. **Document RCA:** Record the problem, evidence, root cause, corrective action and validation.

## 7. Example Before-and-After Performance Measurements

These are illustrative training targets, not guaranteed improvements.

| Metric | Before Tuning | After Tuning |
|---|---:|---:|
| Average response time | 5 seconds | 1.5 seconds |
| 95th percentile response time | 12 seconds | 3 seconds |
| Throughput | 50 TPS | 150 TPS |
| CPU utilization | 95% | 65% |
| Maximum heap utilization | 90% | 70% |
| GC pause duration | 2 seconds | 300 ms |
| JDBC wait time | 5 seconds | 500 ms |
| Application errors | 8% | 0.5% |

Actual results depend on VM resources, application behaviour, workload, database and configuration.

Performance validation must include p95/p99 latency, throughput, error rates, resource headroom and transaction correctness.

## 8. Final Project Deliverables

- [ ] Enterprise infrastructure and application architecture diagram.
- [ ] Linux Server Performance Investigation Report.
- [ ] JVM Memory Tuning Report.
- [ ] Garbage Collection Analysis Report.
- [ ] Thread Pool Tuning Report.
- [ ] JDBC and PostgreSQL Performance Report.
- [ ] IHS and WebSphere Plugin Tuning Report.
- [ ] PMI and TPV Monitoring Report.
- [ ] Grafana Performance Dashboard.
- [ ] ELK Log Monitoring Dashboard.
- [ ] JMeter Load and Stress Testing Report.
- [ ] Production Incident RCA Documents.
- [ ] Before-and-After Performance Comparison.
- [ ] Final Enterprise Performance Engineering Document.

---

# PART 3 – COMPLETE COURSE SUMMARY

| Module | Lessons | Practical Lab |
|---|---|---|
| 1. Performance Fundamentals | 1–6 | Linux Server Performance |
| 2. JVM Memory | 7–12 | JVM Memory Management |
| 3. Garbage Collection | 13–17 | GC Analysis |
| 4. Threads | 18–23 | Thread Pool Troubleshooting |
| 5. Database | 24–31 | JDBC and PostgreSQL |
| 6. Communication and Application | 32–40 | End-to-End Application Performance |
| 7. Cluster and Testing | 41–47 | Cluster Load Testing |
| 8. Advanced Diagnostics | 48–54 | Diagnostics and PMI/TPV |
| 9. Monitoring and Automation | 55–60 | Enterprise Monitoring |
| 10. Performance Engineering | 61–66 | Enterprise Performance Engineering |
| Final Capstone | After Lesson 66 | DigiStack Enterprise Project |

---

# PART 4 – TRAINING RULES

1. Preserve all 66 lessons and their original numbering.
2. Do not change, remove, reorder or skip lessons.
3. Teach one lesson at a time.
4. Explain everything in simple beginner-friendly English.
5. Explain concepts from absolute zero.
6. Use DigiStack Bank examples throughout the course.
7. Include practical WebSphere Admin Console instructions.
8. Include Linux commands and wsadmin scripts wherever applicable.
9. Include real-world troubleshooting scenarios.
10. Include interview questions and answers.
11. Complete the module practical lab after its lessons.
12. Complete the final enterprise capstone after Lesson 66.
13. Never blindly increase JVM heap, thread pools or JDBC connections.
14. Always collect evidence before making performance tuning changes.
15. Compare performance before and after every major tuning exercise.

---

# FINAL LEARNING TARGET

**Senior IBM WebSphere Performance Tuning and Middleware Administrator**

By completing this course, you should be able to:

- Investigate Linux server performance problems.
- Understand and tune JVM memory.
- Analyze and troubleshoot garbage collection.
- Troubleshoot Java threads and thread pools.
- Investigate JDBC and PostgreSQL performance.
- Tune WebSphere communication and application performance.
- Configure and troubleshoot WebSphere clusters.
- Perform load and stress testing.
- Analyze thread dumps, heap dumps and GC logs.
- Configure PMI, TPV and Request Metrics.
- Build Prometheus and Grafana monitoring dashboards.
- Implement ELK centralized logging.
- Perform production incident RCA.
- Perform capacity planning and scalability engineering.
- Lead end-to-end WebSphere performance engineering activities.

**Complete Learning Lifecycle:**

BUILD → BASELINE → MONITOR → TEST → DIAGNOSE → TUNE → VALIDATE → DOCUMENT

**Official Course Starting Point:**

Module 1 – Lesson 1: Performance Tuning Basics.

**Final Course Completion:**

66 Lessons + 10 Module Practical Labs + 1 Enterprise Capstone Project.
