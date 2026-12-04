# IBM WebSphere Performance Tuning – Zero to Master

---

## 1. Course Objective

Build the skills to **tune production WebSphere alone, without help**, and to **pass a 10-year-level interview**, using one simulated enterprise banking application: **DigiStack Bank**.

The course covers the full performance engineering lifecycle:

> **BUILD → BASELINE → MONITOR → TEST → DIAGNOSE → TUNE → VALIDATE → DOCUMENT**

Topics: performance fundamentals, Linux performance, JVM memory, garbage collection, threads, JDBC and database, WebSphere communication, clusters and load balancing, load testing, advanced diagnostics, PMI/TPV, Prometheus/Grafana, ELK, production incident handling, capacity planning and enterprise performance engineering.

**Lesson format:** Theory 80% → Banking scenario 15% → Interview Q&A 5%, with Admin Console and `wsadmin` steps for every topic.

---

## 2. Course Structure

| Level | Modules | Lessons |
|---|---|---|
| Level 1 – Beginner | Modules 1–4 | 1–23 |
| Level 2 – Advanced | Modules 5–7 | 24–48 |
| Level 3 – Expert | Modules 8–9 | 49–65 |
| Level 4 – Master | Module 10 | 66–71 |
| **Total** | **10 Modules** | **71 Lessons** |

---

## 3. Running Lab Environment (DigiStack Bank)

Two workload types run on the same cell. They replace the separate "PaymentCluster / CustPortalCluster" and "DigiStack" setups from the original course outlines.

| Workload | Profile | Used for |
|---|---|---|
| **Payment services** (UPI, cards, money transfer) | Latency-sensitive, small transactions | GC pauses, thread pools, JDBC pools, p99 latency |
| **Customer portal** (internet banking, dashboards) | Traffic spikes on salary day, session-heavy | Sessions, dynacache, IHS/plugin, capacity, scaling |

```text
                 BANK CUSTOMERS
                       |
              Web Browser / Channels
                       |
             VM3 - IBM HTTP Server (IHS)
                       |
                  WAS Plugin
                       |
              WEBSPHERE ND CELL
                       |
              -------------------
              |                 |
        JVM Member 1       JVM Member 2   (+ VM4 extra node later)
              |                 |
              -------------------
                       |
          -----------------------------
          |                           |
   VM2 - PostgreSQL 16           VM5 - IBM MQ
          |                           |
      Banking DB                 JMS Queues
          |                           |
          -----------------------------
                       |
              MONITORING PLATFORM
          -----------------------------
          |             |             |
       PMI / TPV     Prometheus      ELK
                         |
                      Grafana
```

| VM | Component | Responsibility |
|---|---|---|
| VM1 | WebSphere ND 9.0.5.x | Deployment Manager + first application node |
| VM2 | PostgreSQL 16 | Banking database |
| VM3 | IHS 9.0.5.x | HTTP server and WebSphere plugin |
| VM4 | Additional WAS node | Cluster expansion |
| VM5 | IBM MQ | Messaging and JMS |
| Monitoring VM | Prometheus, Grafana, ELK | Central monitoring |

---

# LEVEL 1 – BEGINNER

## Module 1 – Performance Fundamentals and Methodology
**Lessons 1–7**

| Lesson | Topic |
|---|---|
| 1 | Performance Tuning Basics – response time vs throughput vs latency vs concurrency vs capacity (bank teller analogy) |
| 2 | The Tuning Lifecycle and Golden Rules – measure → analyze → tune → validate, "never tune blind" |
| 3 | WebSphere Architecture for Performance – latency waterfall: browser → network → IHS → plugin → WAS → DB; key components (JVM, threads, pools, caches) |
| 4 | Performance Fundamentals – CPU, RAM, disk and network |
| 5 | Performance Baselines – what "normal" looks like and why you can't fix what you haven't baselined |
| 6 | Bottleneck Identification – the 3 disease types (latency, load, memory) and how to tell them apart |
| 7 | Linux Performance Toolkit – `top`, `free`, `vmstat`, `iostat`, `sar`, `ps`, `ss`, `df`, `du`, `ping` |

### Module Lab 1 – Linux Server Performance Investigation
**Scenario:** Customers complain the banking dashboard takes 10 seconds to load.

1. Monitor CPU, memory and swap.
2. Investigate disk I/O and filesystem usage.
3. Check network connectivity.
4. Identify the WebSphere Java processes.
5. Investigate high CPU and memory usage.
6. Decide whether server resources explain the slowness.
7. Record the first baseline for the Payment services.
8. Write the report.

**Deliverable:** Linux Server Performance Investigation Report + Baseline Sheet

---

## Module 2 – JVM Memory Management
**Lessons 8–13**

| Lesson | Topic |
|---|---|
| 8 | JVM Architecture and Memory Model – heap, native memory, metaspace, the 64-bit reality |
| 9 | Heap Structure (IBM J9) – nursery (eden + survivor) vs tenured |
| 10 | Heap Sizing – `-Xms` / `-Xmx` golden rules, why `Xms = Xmx` in production |
| 11 | JVM Memory Monitoring – Admin Console, `jcmd`, Linux tools, reading heap trends |
| 12 | Heap Dumps and OutOfMemoryError – heap OOM vs native OOM, generating and analyzing dumps |
| 13 | Memory Leak Troubleshooting – how a leak looks (sawtooth that never recovers), leak vs undersized heap |

### Module Lab 2 – WebSphere JVM Memory Management
**Scenario:** After thousands of transactions, JVM memory keeps climbing. Undersized heap or leak?

1. Review initial and maximum heap settings.
2. Set heap for the Payment JVMs and restart.
3. Generate load and watch heap behavior.
4. Collect heap dumps.
5. Investigate a simulated memory leak.
6. Compare before and after tuning.

**Deliverable:** JVM Memory Analysis and Tuning Report
**Assessment:** Module 2 quiz

---

## Module 3 – Garbage Collection
**Lessons 14–18**

| Lesson | Topic |
|---|---|
| 14 | GC Basics – what GC does and why pauses hurt banking transactions |
| 15 | GC Policies – `gencon` (default), `optavgpause`, `balanced`, `optthruput`: which and why |
| 16 | Verbose GC – enabling it, locating and rotating logs |
| 17 | GC Log Analysis – free heap %, GC frequency, minor vs major collections, pause times |
| 18 | GC Troubleshooting – pauses over 2 seconds, memory pressure, `gencon` tuning walk-through |

### Module Lab 3 – GC Analysis
**Scenario:** Money transfers occasionally freeze for several seconds.

1. Enable verbose GC and locate the logs.
2. Generate load and collect logs.
3. Measure GC frequency and pause duration.
4. Identify memory pressure.
5. Compare GC behavior across heap and policy settings.
6. Write recommendations.

**Deliverable:** Garbage Collection Analysis Report
**Assessment:** Module 3 quiz

---

## Module 4 – Java Threads and WebSphere Thread Management
**Lessons 19–23**

| Lesson | Topic |
|---|---|
| 19 | Java Thread Fundamentals – thread states, what runs where |
| 20 | WebContainer Thread Pool – how requests are served, min/max, sizing math (threads × DB connections × backend calls) |
| 21 | Thread Dump Fundamentals – generating javacores, reading them, finding the culprit |
| 22 | Hung, Stuck Threads and Deadlocks – hung thread detection, `WSVR0605W`, BLOCKED/WAITING analysis |
| 23 | WebContainer Pool Exhaustion – symptoms, safe simulation, corrective action |

### Module Lab 4 – WebContainer Thread Pool Troubleshooting
**Scenario:** During salary-credit processing, requests queue and customers see timeouts.

1. Locate and set min/max WebContainer threads.
2. Generate concurrent requests with JMeter.
3. Monitor active and available threads.
4. Safely simulate pool exhaustion.
5. Collect multiple thread dumps and identify blocked/waiting threads.
6. Investigate stuck threads and a deadlock.
7. Recommend corrective action.

**Deliverable:** Thread Pool Troubleshooting Report
**Assessment:** Module 4 quiz

---

# LEVEL 2 – ADVANCED

## Module 5 – Database and Connection Pool Tuning
**Lessons 24–32**

| Lesson | Topic |
|---|---|
| 24 | JDBC Fundamentals |
| 25 | JDBC Provider and Datasource – PostgreSQL driver setup |
| 26 | Connection Pool Fundamentals – min/max, how connections are borrowed and returned |
| 27 | Pool Sizing – max connections vs database capacity (bank branch counter analogy) |
| 28 | Pool Timeouts and Stale Connections – connection timeout, reap time, unused timeout, aged timeout, wait-vs-fail behavior |
| 29 | JDBC Pool Exhaustion Troubleshooting – `J2CA0021E` / `DSRA8020E`, J2C pool monitoring (Console, TPV, `wsadmin`) |
| 30 | Connection Leaks and Detection |
| 31 | Prepared Statement Cache and JDBC Driver Tuning – the easy 10% win; driver URL properties (PostgreSQL, plus Oracle/DB2 notes) |
| 32 | Database Performance – slow queries, execution plans, how to prove it's the SQL and not WAS |

### Module Lab 5 – DigiStack JDBC and PostgreSQL Performance
**Scenario:** Money transfers take 15 seconds because of database delays and connection exhaustion.

1. Create the JDBC provider and datasource; test connectivity.
2. Tune pool properties and monitor usage.
3. Safely simulate pool exhaustion.
4. Investigate a connection leak.
5. Find a slow query and analyze its PostgreSQL execution plan.
6. Configure prepared statement caching.
7. Compare before and after.

**Deliverable:** JDBC Pool and PostgreSQL Performance Tuning Report
**Assessment:** Module 5 quiz

---

## Module 6 – WebSphere Communication and Application Performance
**Lessons 33–41**

| Lesson | Topic |
|---|---|
| 33 | ORB Thread Pool and EJB Tuning – pass-by-reference, where it is still relevant |
| 34 | HTTP Transport Tuning – keep-alive, max keep-alive requests, persistent connections |
| 35 | IBM HTTP Server Tuning – worker threads, access/error logs |
| 36 | WebSphere Plugin Tuning – `plugin-cfg.xml`, routing, load balancing weights |
| 37 | Session Management – timeout, persistence, in-memory replication overhead, session cache |
| 38 | Dynamic Cache (dynacache) – cache instances, how the portal cuts DB load |
| 39 | Application-Level Performance – stateless design for payment APIs, classloader and packaging effects, compression, static offload and CDN |
| 40 | JMS and IBM MQ Performance – MQ connection pooling, JMS tuning for payment messaging |
| 41 | WebSphere Transaction Performance |

### Module Lab 6 – End-to-End Application Performance
**Scenario:** Some requests are fast, others slow. Is it IHS, plugin, WAS, application, JMS or transactions?

1. Review ORB and HTTP transport settings.
2. Analyze IHS logs and `plugin-cfg.xml`; check routing behavior.
3. Test session management and persistence.
4. Configure and test dynamic cache.
5. Measure application response time.
6. Investigate JMS/MQ performance and transaction times.
7. Simulate slow application requests.

**Deliverable:** End-to-End Application Performance Report (includes IHS/Plugin tuning section)
**Assessment:** Module 6 quiz

---

## Module 7 – Cluster, Load Balancing and Performance Testing
**Lessons 42–48**

| Lesson | Topic |
|---|---|
| 42 | Cluster Performance |
| 43 | Load Balancing and Network Performance |
| 44 | Workload Management (WLM) and Autonomic Request Flow Manager in ND |
| 45 | Performance Testing Types – steady state, peak (salary-day spike), stress, soak |
| 46 | Apache JMeter Practical |
| 47 | Reading Test Results – TPS, p90/p95/p99 (why averages lie), error rates |
| 48 | Baselines and Before/After Comparison – repeatable tests, valid comparisons |

### Module Lab 7 – Cluster Load and Performance Testing
**Scenario:** Salary-day traffic overloads one JVM while another sits idle.

1. Build a 2-member cluster and deploy the app.
2. Configure IHS plugin load balancing.
3. Run load and stress tests through IHS.
4. Monitor traffic distribution.
5. Compare standalone vs cluster.
6. Stop one member; observe failover.
7. Establish the official baseline and test WLM behavior.

**Deliverable:** Cluster Load Testing and Performance Baseline Report
**Assessment:** Module 7 quiz

---

# LEVEL 3 – EXPERT

## Module 8 – Advanced Diagnostics, PMI and TPV
**Lessons 49–57**

| Lesson | Topic |
|---|---|
| 49 | Advanced Thread Dump Analysis – multiple dumps, finding stuck threads and DB lock discovery |
| 50 | Heap Dump Analysis – retained objects, comparing dumps |
| 51 | Native Memory and Large Pages (`-Xlp`) – when heap is fine but the server still dies |
| 52 | CPU Troubleshooting – high CPU on one member, javacore sampling |
| 53 | GC Expert Analysis |
| 54 | PMI – architecture, levels (none/basic/extended/all; never "all" in PROD), counters, overhead vs visibility |
| 55 | Tivoli Performance Viewer and Performance Advisor – live monitoring, graphs, reports, recommendations; Health Center / IBM Support Assistant overview |
| 56 | Request Metrics and Diagnostic Tracing – correlating response time with JVM and DB metrics; the metrics that matter and their thresholds |
| 57 | JVM Classloader and JIT Performance |

### Module Lab 8 – Advanced Diagnostics and PMI/TPV
**Scenario:** Everything is slow, yet CPU and memory look normal.

1. Collect and analyze multiple thread dumps.
2. Collect and investigate heap dumps and native memory.
3. Troubleshoot high CPU and run advanced GC analysis.
4. Configure PMI; monitor JVM, WebContainer and JDBC counters.
5. Use TPV and review Performance Advisor recommendations.
6. Configure Request Metrics.
7. Correlate response time with JVM and DB metrics.

**Deliverable:** Advanced Diagnostics and PMI/TPV Report
**Assessment:** Module 8 quiz

---

## Module 9 – Monitoring, Automation and Production Operations
**Lessons 58–65**

| Lesson | Topic |
|---|---|
| 58 | `wsadmin` Performance Automation – `perfServlet`, scripts to capture metrics 24×7, daily metrics capture script |
| 59 | Prometheus and Grafana |
| 60 | ELK Stack – Filebeat, Logstash, Elasticsearch, Kibana for SystemOut, SystemErr and FFDC |
| 61 | Production Incident Handling and WebSphere Troubleshooting Tools |
| 62 | Safe Tuning Change Procedure – baseline → ticket → change → measure → keep/rollback; **one change at a time** |
| 63 | Capacity Planning – "how many users can the cluster handle?" sizing method |
| 64 | End-to-End Performance Correlation – IHS, WebSphere, PostgreSQL, MQ, Linux |
| 65 | Operational Reviews – quarterly performance review report, peak-season readiness (salary/festival days), DR performance parity |

### Module Lab 9 – Enterprise Monitoring and Production Incident Management
**Scenario:** Central monitoring is needed for WebSphere, IHS, PostgreSQL, MQ and Linux.

1. Write `wsadmin` scripts for JVM and thread pool monitoring.
2. Install Prometheus with exporters; build Grafana dashboards.
3. Configure Filebeat, Logstash, Elasticsearch and Kibana; analyze FFDC.
4. Handle a JDBC exhaustion incident and a high CPU incident end to end.
5. Write a change record for one tuning change using the safe procedure.
6. Produce a capacity planning report and a quarterly review report.

**Deliverable:** Monitoring Dashboards and Production Incident Report
**Assessment:** Module 9 quiz

---

# LEVEL 4 – MASTER

## Module 10 – Enterprise Performance Engineering
**Lessons 66–71**

| Lesson | Topic |
|---|---|
| 66 | Advanced Tuning Methodology |
| 67 | Tuning Automation and Optimization |
| 68 | Enterprise Capacity and Scalability Engineering – vertical vs horizontal scaling (add heap vs add nodes) |
| 69 | Production RCA and Prevention |
| 70 | End-to-End Banking Performance Architecture – full-stack tuning map (IHS → plugin → WAS → DB), draw and defend it |
| 71 | Capstone Preparation – project plan, evidence pack, report structure |

### Module Lab 10 – Enterprise Performance Engineering
**Scenario:** A fivefold traffic increase is expected in festival season. Find bottlenecks, optimize, size capacity and prove the improvement.

1. Review baselines and identify bottlenecks.
2. Tune JVM/GC, WebContainer/ORB pools, JDBC pools and IHS/plugin.
3. Analyze cluster scalability and plan capacity.
4. Run load and stress tests; validate every change.
5. Run an RCA on an injected incident.
6. Write the enterprise report.

**Deliverable:** DigiStack Enterprise Performance Engineering Report
**Assessment:** Module 10 quiz

---

# TROUBLESHOOTING PLAYBOOK

Used from Module 9 onward and in the capstone. Every scenario follows the same format:

> **Symptom → Investigation → Tools → Logs (GC / javacore / SystemOut codes) → Fix → Validation**

| # | Incident | Key focus |
|---|---|---|
| 1 | Slow only at peak hours, CPU fine | Methodical approach: what next? |
| 2 | High CPU on one member only | Uneven load, javacore sampling |
| 3 | `OutOfMemoryError: Java heap` | Leak vs undersized heap vs one-off (decision tree) |
| 4 | Memory leak | Week-long verbose GC, compare heap dumps and retained objects |
| 5 | Native OOM | Heap has room but process dies (`WSVR0605W`, core files) |
| 6 | GC pauses over 2 seconds | `gencon` tuning walk-through |
| 7 | WebContainer thread pool exhaustion | Active vs waiting threads |
| 8 | Server hangs after days | Stuck threads → javacore → DB lock |
| 9 | Salary-day JDBC pool exhaustion | `DSRA8020E` war story, leaks |
| 10 | Slow SQL blamed on WAS | Prove it's SQL with evidence and execution plans |
| 11 | IBM MQ queue buildup | Consumers and message processing |
| 12 | IHS and plugin problems | Routing and connection behavior |
| 13 | Uneven cluster load | Workload distribution, WLM |
| 14 | Slow banking transaction | Trace the full request flow, correlate app and infra metrics |
| 15 | Slowdown after deployment | Classloader, session changes, dynacache invalidation |
| 16 | Cluster member crash | Logs, JVM state, cluster recovery |
| **G** | **Gauntlet** | 5 mock incidents: diagnose from logs and metrics alone |

---

# FINAL CAPSTONE – DigiStack Bank Enterprise Performance Engineering

**Role:** Senior WebSphere Performance Tuning Administrator
**Goal:** Build, baseline, load-test, monitor, troubleshoot, tune, validate and document the complete DigiStack environment.

## 14 Implementation Phases

| Phase | Activity | Modules |
|---|---|---|
| 1 | Establish infrastructure and application architecture | 1, 6, 7 |
| 2 | Establish initial performance baselines | 1, 7, 8 |
| 3 | Configure JVM heap and GC | 2, 3 |
| 4 | Tune WebContainer and ORB thread pools | 4, 6 |
| 5 | Tune JDBC pools and PostgreSQL | 5 |
| 6 | Tune IHS and WebSphere plugin | 6 |
| 7 | Configure PMI, TPV and Request Metrics | 8 |
| 8 | Build Prometheus and Grafana monitoring | 9 |
| 9 | Integrate ELK log monitoring | 9 |
| 10 | JMeter load and stress testing | 7, 10 |
| 11 | Simulate production incidents (Playbook) | All |
| 12 | Root cause analysis and tuning | All |
| 13 | Repeat tests and compare results | All |
| 14 | Final performance engineering report | 10 |

## Testing Methodology (applied to every tuning exercise)

1. **Establish baseline** – CPU, memory, heap, GC, threads, JDBC, response time, throughput.
2. **Generate load** – repeatable JMeter scenarios.
3. **Identify bottleneck** – metrics, logs, thread dumps, heap dumps, database.
4. **Make one controlled change.**
5. **Repeat the test** under comparable conditions.
6. **Compare results** – response time, throughput, errors, resource use.
7. **Document RCA** – problem, evidence, root cause, action, validation.

## Example Before/After Targets (illustrative, not guaranteed)

| Metric | Before | After |
|---|---:|---:|
| Average response time | 5 s | 1.5 s |
| 95th percentile response time | 12 s | 3 s |
| Throughput | 50 TPS | 150 TPS |
| CPU utilization | 95% | 65% |
| Maximum heap utilization | 90% | 70% |
| GC pause duration | 2 s | 300 ms |
| JDBC wait time | 5 s | 500 ms |
| Application errors | 8% | 0.5% |

Validation must include p95/p99 latency, throughput, error rate, resource headroom and transaction correctness.

## Final Deliverables

- [ ] Architecture diagram (infrastructure and application)
- [ ] Linux Server Performance Investigation Report
- [ ] JVM Memory Tuning Report
- [ ] Garbage Collection Analysis Report
- [ ] Thread Pool Tuning Report
- [ ] JDBC and PostgreSQL Performance Report
- [ ] IHS and Plugin Tuning Report
- [ ] PMI and TPV Monitoring Report
- [ ] Grafana Performance Dashboard
- [ ] ELK Log Monitoring Dashboard
- [ ] JMeter Load and Stress Testing Report
- [ ] Production Incident RCA documents
- [ ] Capacity Planning Report and Quarterly Review sample
- [ ] Before-and-After Performance Comparison
- [ ] Final Enterprise Performance Engineering Document

---

# INTERVIEW MASTERY PACK (After the Course)

| # | Pack | Count |
|---|---|---:|
| 1 | Real interview Q&A (10-year level) | 20 |
| 2 | "Recent performance issues you faced" answers | 5 |
| 3 | Banking scenario-based questions | 20 |
| 4 | Troubleshooting-based questions | 20 |
| 5 | Outage war stories (STAR format) | 5 |
| 6 | Behavioral / leadership questions | 5 |
| 7 | Architecture / design (lead level) | 5 |

Per-lesson interview Q&A is also included inside every lesson.

---

# STUDY SCHEDULE (~1 hr/day)

| Part | Content | Approx. days |
|---|---|---:|
| Module 1 | Fundamentals (7 lessons + lab) | 8 |
| Module 2 | JVM Memory (6 + lab) | 7 |
| Module 3 | Garbage Collection (5 + lab) | 6 |
| Module 4 | Threads (5 + lab) | 6 |
| Module 5 | Database and Pools (9 + 2-day lab) | 11 |
| Module 6 | Communication and App (9 + 2-day lab) | 11 |
| Module 7 | Cluster and Testing (7 + 2-day lab) | 9 |
| Module 8 | Diagnostics, PMI/TPV (9 + 2-day lab) | 11 |
| Module 9 | Monitoring and Operations (8 + 2-day lab) | 10 |
| Module 10 | Performance Engineering (6 + lab) | 7 |
| Capstone | DigiStack project and Gauntlet | 8 |
| Interview Pack | Practice and mock interviews | 5 |
| **Total** | | **~99 days** |

Modules 2, 3, 4, 8 and the Troubleshooting Playbook are the highest-value interview areas: do not compress them.

---

# TRAINING RULES

1. Preserve all 71 lessons and their numbering; do not reorder or skip.
2. Teach one lesson at a time.
3. Use simple, beginner-friendly English; explain from absolute zero.
4. Use DigiStack Bank examples throughout.
5. Include Admin Console steps, Linux commands and `wsadmin` scripts wherever applicable.
6. Include real troubleshooting scenarios and interview Q&A in every lesson.
7. Complete each module lab and assessment after its lessons.
8. Complete the capstone after Lesson 71.
9. Never blindly increase heap, thread pools or JDBC connections.
10. Always collect evidence before changing anything.
11. Change one thing at a time; measure before and after every major change.
12. In PROD, never set PMI to "all"; prefer low-overhead monitoring.

---

# FINAL LEARNING TARGET

**Senior IBM WebSphere Performance Tuning and Middleware Administrator.**

After completing the course you should be able to:

- Investigate Linux, JVM, GC, thread and JDBC problems.
- Tune WebSphere communication, IHS, plugin, sessions and caching.
- Configure and troubleshoot clusters, load balancing and WLM.
- Perform load, stress and soak testing and read p95/p99 results.
- Analyze thread dumps, heap dumps, native memory and GC logs.
- Configure PMI, TPV and Request Metrics.
- Build Prometheus/Grafana and ELK monitoring.
- Follow a safe production tuning change procedure.
- Perform RCA, capacity planning and peak-season readiness reviews.
- Lead end-to-end WebSphere performance engineering.

**Official Starting Point:** Module 1 – Lesson 1: Performance Tuning Basics.
**Completion:** 71 Lessons + 10 Module Labs + Troubleshooting Playbook + 1 Enterprise Capstone + Interview Pack.

---
