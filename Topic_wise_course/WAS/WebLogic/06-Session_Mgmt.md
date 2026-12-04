# IBM WebSphere Session Management – Zero-to-Pro Master Course

> **Dedicated Session Management Course — Senior WAS Administrator Level**

---

## 🏦 Project: DigiStack Bank

| Item | Value |
|---|---|
| **WebSphere** | ND 9.0.5.28 |
| **Java** | Java 8 |
| **OS** | RHEL 8 / Rocky Linux 8 |
| **Database** | PostgreSQL 13 |
| **Web Server** | IHS 9.0.5 |
| **Target Experience** | 10-year Senior WebSphere Administrator |

---

## 1. Course Objective

At the end of this course, you should independently be able to:

- Understand WebSphere Session Manager architecture.
- Understand how HTTP sessions work.
- Configure session management in WebSphere.
- Configure session timeout and cookie settings.
- Understand JSESSIONID and clone IDs.
- Configure session affinity with WebSphere Plug-in routing.
- Configure WebSphere memory-to-memory replication.
- Understand Data Replication Configure database session persistence.
- Troubleshoot random customer logout.
- Troubleshoot session replication failures.
- Investigate session-related JVM memory problems.
- Handle JVM crashes and session recovery.
- Design session management for a banking cluster.
- Perform production changes and prepare RCA documents.

---

## 2. Final Course Structure

**36 lessons across 10 phases**, with more depth on the topics that matter most to a senior WebSphere administrator.

| 36 | Lessons |
|---|---|
| **10** | Phases |
| **60+** | Practical lab activities planned |
| **1** | Enterprise capstone |

> Every major configuration topic includes **Admin Console**, **wsadmin/Jython**, **verification** and **troubleshooting** exercises.

---

## 3. Complete Phase-Wise Syllabus

---

### 📘 Phase 1 – HTTP Session Fundamentals
**Lessons 1–4 | Beginner**

> **Objective:** Understand what a session is before configuring WebSphere.

| Lesson | Topic | What you will learn |
|---|---|---|
| 1 | What Is Session Management? | Session, stateless HTTP, why applications need sessions |
| 2 | HTTP Cookies and JSESSIONID | Cookie creation, `Set-Cookie`, `Cookie` header, session identification |
| 3 | Session Lifecycle | Creation, access, timeout, invalidation, login and logout |
| 4 | Session Architecture in WebSphere | Session Manager, JVM memory, session ownership and request flow |

**Practical labs:**

- [ ] LAB 1.1 – Understand customer login sessions.
- [ ] LAB 1.2 – Ins Developer Tools.
- [ ] LAB 1.3 – Delete cookies and observe session behaviour.
- [ ] LAB 1.4 – Test session timeout and logout.
- [ ] LAB 1.5 – Trace a request from browser to WebSphere JVM.

**DigiStack Bank example:**

> A customer logs in and checks account balance. WebSphere must identify that customer on every subsequent request.

---

### 📘 Phase 2 – WebSphere Session Manager Configuration
**Lessons 5–9 | Intermediate**

> **Objective:** Independently configure and manage session settings using WebSphere.

| Lesson | Topic | What you will learn |
|---|---|---|
| 5 | WebSphere Session Manager Architecture | Session Manager components and internal working |
| 6 | Session Management Configuration Scope | Cell, server, application and web-module settings |
| 7 | Session Tracking Mechanisms | Cookie tracking, URL rewriting and tracking configuration |
| 8 | Session Timeout Configuration | Application timeout, inactive timeout and configuration precedence |
| 9 | Session Cookie Configuration | Cookie name, path, domain, `Secure`, `HttpOnly` and related settings |

**Practical labs:**

- [ ] LAB 2.1 – Inspect Session Management in Admin Console.
- [ ] LAB 2 session management.
- [ ] LAB 2.3 – Review web-module session settings.
- [ ] LAB 2.4 – Configure session timeout.
- [ ] LAB 2.5 – Test cookie-based tracking.
- [ ] LAB 2.6 – Verify configuration synchronization.
- [ ] LAB 2.7 – Configure and verify settings using wsadmin.

**Important administrator knowledge:**

> You will learn where settings are configured, which configuration takes precedence, when application changes are required, and when a restart or redeployment is necessary.

---

### 📗 Phase 3 – Session Affinity and WebSphere Plug-in Integration
**Lessons 10–13 | Advanced**

> ⚡ **Critical interview topic**
>
> **Objective:** Understand how WebSphere maintains customer routing to the correct JVM.

| Lesson | Topic | What you will learn |
|---|---|---|
| 10 | Load Balancing and Session Affinity | Why a session must return to its owning JVM |
| 11 | JSESSIONID and Clone ID | JSESSIONID structure, clone ID identification and routing |
| 12 | WebSphere Plug-in Session Routing | How `plugin-cfg.xml` routes requests to cluster members |
| 13 | Affinity Failure and Routing Recovery | JVM failure, retry behaviour and loss of affinity |

**Practical labs:**

- [ ] LAB 3.1 – Prepare two WebSphere cluster members.
- [ ] LAB 3.2 – Configure and verify Plug-in routing.
- [ ] LAB 3.3 – Identify clone IDs.
.4 – Inspect JSESSIONID.
- [ ] LAB 3.5 – Verify repeated requests reach the expected JVM.
- [ ] LAB 3.6 – Stop one JVM and investigate routing behaviour.
- [ ] LAB 3.7 – Troubleshoot a re-login loop caused by incorrect affinity.

**What you must understand:**

- Session affinity is **not** session replication.
- Sticky routing does **not** create a backup copy of the session.
- A failed JVM may cause session loss if no recovery mechanism exists.
- The WebSphere Plug-in and WebSphere Session Manager have **different responsibilities**.

---

### 📕 Phase 4 – WebSphere Session Replication and DRS
**Lessons 14–19 | Advanced to Expert**

> 🔥 **Most important technical phase**
>
> **Objective:** Configure high availability for customer sessions.

| Lesson | Topic | What you will learn |
|---|---|---|
| 14 | Session Replication Fundamentals | Why replication is required and how it works |
| 15 | WebSphere Data Replication Service (DRS) | DRS architecture and internal components |
| 16 | Replication Domains and Topology | Single-row, multi-row and replication domain concepts |
| 17 | Memory-to-Memory Replication Modes | Both client and server modes, configuration choices |
| 18 | Replica Count and Backup Configuration replica number and backup selection |
| 19 | Session Replication Monitoring and Internals | Serialization, replication frequency, timeouts and DRS troubleshooting |

**Practical labs:**

- [ ] LAB 4.1 – Prepare a two-member cluster.
- [ ] LAB 4.2 – Inspect replication settings.
- [ ] LAB 4.3 – Create and configure a replication domain.
- [ ] LAB 4.4 – Configure memory-to-memory replication.
- [ ] LAB 4.5 – Configure replication settings through Admin Console.
- [ ] LAB 4.6 – Configure and inspect DRS settings using wsadmin.
- [ ] LAB 4.7 – Verify replication between JVMs.
- [ ] LAB 4.8 – Stop JVM1 and test recovery on JVM2.
- [ ] LAB 4.9 – Investigate replication failures.

**DigiStack Bank example:**

> A customer is transferring money. JVM1 owns the session. JVM2 has a replicated copy. JVM1 crashes. We investigate whether JVM2 can recover the session.

---

### 📙 Phase 5 – Database Session Persistence
**Lessons 20–23 | Advanced**

> **Objective:** Understand how WebSphere can store session information outside JVM memory.

| Lesson | Topic | What you will learn |
|---|---|---|
| 20 | Database Session Persistence Architecture | Why session data is stored in a database |
| 21 | Session Database Prerequisites | Schema, DataSource, JDBC Provider and JNDI |
| 22 | WebSphere Database Persistence Configuration | Configure session persistence through Console and wsadmin |
| 23 | Database Persistence Performance and Recovery | Persistence scheduling, overhead and failure handling |

**Practical labs:**

- [ ] LAB 5.1 – Understand the session database.
- [ ] LAB 5.2 – Prepare a test database.
- [ ] LAB 5.3 – Review JDBC prerequisites.
- [ ] LAB 5.4 – Configure session database persistence.
- [ ] LAB 5.5 – Test session recovery after JVM restart.
- [ ] LAB 5.6 – Investigate database connectivity failure.
- [ ] LAB 5.7 – Compare replication and persistence.

**Important distinction:**

| Technology | Main purpose |
|---|---|
| Session affinity | Routes requests to the owning JVM |
| Memory-to-memory replication | Maintains session copies across JVMs |
| Database persistence | Stores session data in a database |

> ⚠️ These three concepts must **never** be confused in a senior-level interview.

---

### 📔 Phase 6 – Session Security
**Lessons 24–26 | Advanced**

> **Objective:** Protect banking customer sessions.

| Lesson | Topic | What you will learn |
|---|---|---|
| 24 | Session Security Fundamentals | Session hijacking, fixation and session theft |
| 25 | Secure Session Cookies | `Secure`, `HttpOnly`, `SameSite` and HTTPS |
| 26 | Session Invalidation and Authentication Security | Session ID renewal, logout, invalidation and session termination |

**Practical labs:**

- [ ] LAB 6.1 – Inspect cookie security attributes.
- [ ] LAB 6.2 – Verify HTTPS session communication.
- [ ] LAB 6.3 – Verify HttpOnly and Secure.
- [ ] LAB 6.4 – Test session invalidation.
- [ ] LAB 6.5 – Review[ ] LAB 6.6 – Prepare a banking session security checklist.

---

### 📒 Phase 7 – Session Performance, Memory and Capacity Planning
**Lessons 27–30 | Expert**

> **Objective:** Understand how sessions affect JVM performance and cluster capacity.

| Lesson | Topic | What you will learn |
|---|---|---|
| 27 | Session Memory Consumption | Session objects, active sessions and JVM heap |
| 28 | Session Serialization and Replication Overhead | Serialization cost, object size and replication traffic |
| 29 | Session Timeout and Capacity Tuning | Inactive session cleanup, cache behaviour and sizing |
| 30 | Session Monitoring and Performance Analysis | PMI, JVM metrics, heap dumps and performance diagnosis |

**Practical labs:**

- [ ] LAB 7.1 – Generate multiple test sessions.
- [ ] LAB 7.2 – Observe JVM heap consumption.
- [ ] LAB 7.3 – Investigate excessive session growth.
- [ ] LAB 7.4 – Analyze replication overhead.
- [ ] LAB 7.5 – Monitor active sessions and session cleanup.
- [ ] LAB 7.6 – Analyze a heap dump using Eclipse MAT.
- [ ] LAB 7.7 – Calculate session capacity for 50,000 banking users.

---

### 📓 Phase 8 – Session Failover and Recovery
**Lessons 31–32 | Production Expert**

> **Objective:** Handle session-related failures independently.

| Lesson | Topic | What you will learn |
|---|---|---|
| 31 | JVM Failure and Session Recovery | JVM crash, primary/backup session, recovery timeline and limitations |
| 32 | Cluster Restart and Session Continuity | Rolling restart, session preservation, application restart and recovery planning |

**Practical labs:**

- [ ] LAB 8.1 – Simulate unexpected JVM failure.
- [ ] LAB 8.2 – Verify session recovery.
- [ ] LAB 8.3 – Test a rolling restart.
- [ ] LAB 8.4 – Investigate customer logout during maintenance.
- [ ] LAB 8.5 – Prepare a session recovery procedure.

---

### 📕 Phase 9 – Production Troubleshooting and RCA
**Lessons 33–34 | Senior Administrator**

> **Objective:** Troubleshoot real banking incidents.

| Lesson | Topic | What you will learn |
|---|---|---|
| 33 | Session Troubleshooting and Log Analysis | SystemOut, SystemErr, trace, Plug-in logs and replication diagnostics |
| 34 | Advanced Production Session Failure Scenarios | Random logout, session mismatch, DRS failure, OOM and lost transactions |

**Practical incident scenarios:**

1. Customer randomly logged out during peak hours.
2. Customer repeatedly redirected to login after reaching JVM2.
3. Session expires after exactly 30 minutes.
4. JVM1 crashes and session recovery fails.
5. DRS stops replicating sessions.
6. Session replication causes performance degradation.
7. Session objects cause `OutOfMemoryError`.
8. UAT works but production sessions fail.
9. Customer loses application session during rolling restart.
10. Session database becomes unavailable.

**Every incident will follow:**

```
Symptom → Evidence → Investigation → Root Cause → Recovery → Prevention → RCA
```

---

### 📗 Phase 10 – Production Design and Senior-Level Interviews
**Lessons 35–36 | Expert**

> **Objective:** Design and defend a session management architecture.

| Lesson | Topic |
|---|---|
| 35 | Enterprise Banking Session Architecture, Sizing and DR Design |
| 36 | Senior WebSphere Session Management Interview Marathon and Mock Production Simulation |

**Practical work:**

- [ ] Design session management for a four-JVM PaymentCluster.
- [ ] Select affinity and replication strategies.
- [ ] Decide when database persistence is appropriate.
- [ ] Estimate session memory requirements.
- [ ] Design backup and recovery.
- [ ] Explain the architecture in an interview.


**Capstone design example – DigiStack Bank PaymentCluster:**

> 4 JVMs behind IHS + Plug-in, cookie-based affinity, memory-to-memory replication with `replica=2`, 30-minute inactive timeout, Secure + HttpOnly JSESSIONID, PMI monitoring on all members, documented recovery runbook for JVM failure and rolling restart.

---

## 4. Key Technical Reference (Cheat Sheet)

### JSESSIONID anatomy

```
JSESSIONID=0000AbCdEf1234567890abcdef:-1
         └──── session id ────┘ └ clone id
```

| Component | Purpose |
|---|---|
| Session ID | Unique identifier of the HTTP session |
| Clone ID | Identifies the owning JVM (clone) for Plug-in routing |
| `:1` variant | Indicates session present in cache / replicated |

### Configuration precedence (highest wins)

```
1. Application (web.xml / web container default)
2. Application server session management settings
```

> Changes made in Admin Console override web.xml unless the application explicitly disables it. Always verify with the application team before production changes.

### Replication modes comparison

| Mode | Where sessions live | Failover speed | Memory cost | DB cost |
|---|---|---|---|---|
| Affinity only | Owning JVM | Session lost on JVM failure | Low | None |
| Memory-to-memory | JVM heap (primary + backup) | Fast | High | None |
| Database persistence | Database | Moderate | Low | High |
| M2M + DB persistence | Heap + DB | Fastest + durable | High | High |

### Key wsadmin snippets (Jython)

```python
# View session management settings
AdminConfig.show(server_id, 'SessionManager')

# Set session timeout (example)
AdminTask.setAdminSessionTimeout(...)   # verify with your fixlicationDomain')

# Regenerate Plug-in config
AdminTask.genPluginCfg('[-config.root /opt/IBM/WebSphere/AppServer/profiles/AppSrv01/config]')
```

> ⚠️ Always validate wsadmin syntax against your exact WAS 9.0.5 fix level before running in production.

### Log locations for session troubleshooting

| Log | Location | What to look for |
|---|---|---|
| SystemOut.log | `<profile>/logs/server1/` | DRS / session errors, HMGR messages |
| SystemErr.log | `<profile>/logs/server1/` | Serialization failures |
| http_plugin.log | IHS Plug-in logs dir | Routing, affinity failures |
| trace.log | Session trace enabled | Session create/invalidate events |

---

## 5. Interview Question Bank (Preview)

1. Difference between session affinity and session replication?
2. What is a clone ID and how does the Plug-in use it?
3. What happens to sessions when a cluster member crashes with no replication?
4. How does memory-to-memory replication work — client/server mode?
5. When would you choose database persistence over replication?
6. How do you troubleshoot "customer randomly logged out"?
7. How do sessions cause `OutOfMemoryError` in JVM heap?
8. What is DRS and how do you verify it is working?
9. What is the impact of a rolling restart on customer sessions?
10. How do `> Full answers covered in **Lesson 36**.

---

## 6. Course Completion Checklist

- [ ] All 36 lessons completed
- [ ] All 10 phases with labs executed
- [ ] Two-JVM cluster with affinity working
- [ ] Memory-to-memory replication verified
- [ ] JVM crash recovery tested
- [ ] Database persistence configured and tested
- RCA document written
- [ ] Capstone architecture designed and defended

---

## 7. License & Credits

- Course structure and labs designed for the **DigiStack Bank** training project.
- Target audience: WebSphere ND 9 administrators preparing for senior/lead production roles.

---

*IBM WebSphere Session Management – Zero-to-Pro Master Course | Phase 1–10 | 36 Lessons*
