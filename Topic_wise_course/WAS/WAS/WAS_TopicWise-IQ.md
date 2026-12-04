# WebSphere (WAS ND) Interview Prep: 10-Year Middleware Admin (PROD)

## 60-Day Study Plan with Complete Original Course Content

**Course content preservation:** All 19 original topics and all 285 interview questions and answers are included below. The original question-and-answer wording, commands, examples, terminology, and topic order are preserved. Only the 60-day study allocation and day labels have been added.

**Daily allocation:** Most topics are covered over 3 days (5 questions per day). WebSphere Performance Tuning, WebSphere Troubleshooting, and WebSphere Design / Architect are covered over 4 days each (4, 4, 4, and 3 questions) to give these broad senior-level areas more study time.

## 60-Day Schedule

| Day | Topic | Original Q&A coverage |
|---:|---|---:|
| 1 | 1. WebSphere Installation | Questions 1–5 |
| 2 | 1. WebSphere Installation | Questions 6–10 |
| 3 | 1. WebSphere Installation | Questions 11–15 |
| 4 | 2. WebSphere Profiles | Questions 1–5 |
| 5 | 2. WebSphere Profiles | Questions 6–10 |
| 6 | 2. WebSphere Profiles | Questions 11–15 |
| 7 | 3. WebSphere Cluster | Questions 1–5 |
| 8 | 3. WebSphere Cluster | Questions 6–10 |
| 9 | 3. WebSphere Cluster | Questions 11–15 |
| 10 | 4. WebSphere IHS (IBM HTTP Server) | Questions 1–5 |
| 11 | 4. WebSphere IHS (IBM HTTP Server) | Questions 6–10 |
| 12 | 4. WebSphere IHS (IBM HTTP Server) | Questions 11–15 |
| 13 | 5. WebSphere Session Management | Questions 1–5 |
| 14 | 5. WebSphere Session Management | Questions 6–10 |
| 15 | 5. WebSphere Session Management | Questions 11–15 |
| 16 | 6. WebSphere JDBC | Questions 1–5 |
| 17 | 6. WebSphere JDBC | Questions 6–10 |
| 18 | 6. WebSphere JDBC | Questions 11–15 |
| 19 | 7. WebSphere Security | Questions 1–5 |
| 20 | 7. WebSphere Security | Questions 6–10 |
| 21 | 7. WebSphere Security | Questions 11–15 |
| 22 | 8. WebSphere Performance Tuning | Questions 1–4 |
| 23 | 8. WebSphere Performance Tuning | Questions 5–8 |
| 24 | 8. WebSphere Performance Tuning | Questions 9–12 |
| 25 | 8. WebSphere Performance Tuning | Questions 13–15 |
| 26 | 9. WebSphere SSL | Questions 1–5 |
| 27 | 9. WebSphere SSL | Questions 6–10 |
| 28 | 9. WebSphere SSL | Questions 11–15 |
| 29 | 10. WebSphere Deployment | Questions 1–5 |
| 30 | 10. WebSphere Deployment | Questions 6–10 |
| 31 | 10. WebSphere Deployment | Questions 11–15 |
| 32 | 11. WebSphere Fix Pack | Questions 1–5 |
| 33 | 11. WebSphere Fix Pack | Questions 6–10 |
| 34 | 11. WebSphere Fix Pack | Questions 11–15 |
| 35 | 12. WebSphere Monitoring | Questions 1–5 |
| 36 | 12. WebSphere Monitoring | Questions 6–10 |
| 37 | 12. WebSphere Monitoring | Questions 11–15 |
| 38 | 13. WebSphere Troubleshooting | Questions 1–4 |
| 39 | 13. WebSphere Troubleshooting | Questions 5–8 |
| 40 | 13. WebSphere Troubleshooting | Questions 9–12 |
| 41 | 13. WebSphere Troubleshooting | Questions 13–15 |
| 42 | 14. WebSphere DR | Questions 1–5 |
| 43 | 14. WebSphere DR | Questions 6–10 |
| 44 | 14. WebSphere DR | Questions 11–15 |
| 45 | 15. WebSphere Ansible (WAS only) | Questions 1–5 |
| 46 | 15. WebSphere Ansible (WAS only) | Questions 6–10 |
| 47 | 15. WebSphere Ansible (WAS only) | Questions 11–15 |
| 48 | 16. WebSphere DevOps (WAS only) | Questions 1–5 |
| 49 | 16. WebSphere DevOps (WAS only) | Questions 6–10 |
| 50 | 16. WebSphere DevOps (WAS only) | Questions 11–15 |
| 51 | 17. WebSphere Password Rotation | Questions 1–5 |
| 52 | 17. WebSphere Password Rotation | Questions 6–10 |
| 53 | 17. WebSphere Password Rotation | Questions 11–15 |
| 54 | 18. Manager Round Questions | Questions 1–5 |
| 55 | 18. Manager Round Questions | Questions 6–10 |
| 56 | 18. Manager Round Questions | Questions 11–15 |
| 57 | 19. WebSphere Design / Architect | Questions 1–4 |
| 58 | 19. WebSphere Design / Architect | Questions 5–8 |
| 59 | 19. WebSphere Design / Architect | Questions 9–12 |
| 60 | 19. WebSphere Design / Architect | Questions 13–15 |

## How to Use This Plan

- Study the questions and answers assigned to the day.
- Practise explaining each answer aloud as a senior WebSphere middleware administrator.
- Practise the commands included in the original answers in a suitable non-production environment.
- Mark the day complete only after reviewing all assigned questions and answers.

---

# Complete 60-Day Course Content


> 19 topics × 15 gunshot Q&As. Commands are for WAS ND v9 traditional on Linux. Verify paths and versions in your environment.
> Default ports: Dmgr SOAP `8879`, Dmgr console `9060`/`9043` (SSL), Node agent SOAP `8878`, Server SOAP `8880`.

---

### Day 1 — 1. WebSphere Installation (Questions 1–5)

## 1. WebSphere Installation

1. **Which installer does WAS 8.5+/9 use?** IBM Installation Manager (IM). It installs, updates, rolls back and uninstalls from repositories (local or remote).
2. **Silent install command?** `imcl install com.ibm.websphere.ND.v90_<ver> -repositories <repo> -installationDirectory /opt/IBM/WebSphere/AppServer -sharedResourcesDirectory <dir> -acceptLicense -showProgress`
3. **What is a response file?** An XML file that automates IM installs. Record one with `-record`, replay it with `-input`.
4. **Install prerequisites?** Supported OS and packages, ulimit `nofile` (65536+), disk and swap, hostname resolution, umask, a non-root user, and free ports.
5. **Why install as non-root?** Least privilege. It is supported, but then you cannot use privileged ports (<1024) or OS-level registration.

---

### Day 2 — 1. WebSphere Installation (Questions 6–10)

## 1. WebSphere Installation

6. **Install root vs profile root?** Install root holds binaries (shared, patched once). Profile root holds config, logs and apps (per runtime).
7. **What is the shared resources directory?** The IM location shared across packages. Choose it at first install; it cannot be changed later.
8. **How do you verify an install?** `versionInfo.sh`, `imcl listInstalledPackages`, and the IM logs (`/var/ibm/InstallationManager/logs`, or the user's home for non-root installs).
9. **ND vs Base vs Liberty?** ND adds the dmgr, clustering and centralized admin. Base is standalone. Liberty is lightweight and cloud-native.
10. **Where do installers come from?** IBM Passport Advantage (full) and Fix Central (fixes), or an internal mirror or repository.

---

### Day 3 — 1. WebSphere Installation (Questions 11–15)

## 1. WebSphere Installation

11. **Can you install multiple WAS versions on one host?** Yes, in separate install directories (separate package groups), as long as ports and resources don't clash.
12. **How do you uninstall correctly?** Delete the profiles first (`manageprofiles.sh -delete`), stop all processes, then `imcl uninstall`, then clean up the leftovers.
13. **Install failed halfway. What now?** Read the IM log, fix the cause (space, permissions, repo), then retry or uninstall and reinstall. Don't hand-delete files.
14. **How do you install IHS and the plugin?** Through IM from the same repo, as separate offerings (IHS, Web Server Plug-ins), into separate directories.
15. **How do you automate installs at scale?** Ansible or scripts running `imcl` with response files and a central repository, with checksum validation.

---

### Day 4 — 2. WebSphere Profiles (Questions 1–5)

## 2. WebSphere Profiles

1. **What is a profile?** A runtime environment (config, logs, apps) that is separate from the shared binaries.
2. **Profile types?** Deployment Manager, Custom (managed node), Application Server (standalone), Management (admin agent/job manager), Cell (dmgr + node).
3. **Create a dmgr profile?** `manageprofiles.sh -create -templatePath <root>/profileTemplates/management -serverType DEPLOYMENT_MANAGER -profileName Dmgr01 -cellName <cell> -nodeName <node> -adminUserName ... -adminPassword ...`
4. **Create a custom profile?** Use the same command with `-templatePath <root>/profileTemplates/managed`, then federate with `addNode`.
5. **Order to build a cell?** Dmgr profile → start dmgr → custom profiles → `addNode` → create servers and clusters.

---

### Day 5 — 2. WebSphere Profiles (Questions 6–10)

## 2. WebSphere Profiles

6. **What does `addNode` do?** It federates a node into the cell. The dmgr takes over its config, and the node agent starts syncing with the dmgr.
7. **`removeNode` vs `cleanupNode`?** `removeNode` is a clean unfederation (needs dmgr connectivity). `cleanupNode` is run on the dmgr to remove a dead node's config.
8. **Key config files?** `server.xml`, `resources.xml`, `security.xml`, `serverindex.xml`, `variables.xml`, `plugin-cfg.xml`.
9. **How do you delete a profile?** `manageprofiles.sh -delete -profileName X`, then remove the directory, then `-validateAndUpdateRegistry`.
10. **How do you fix port conflicts?** Check `serverindex.xml` and `netstat`, or use a `-portsFile` at creation, or change ports in the console.

---

### Day 6 — 2. WebSphere Profiles (Questions 11–15)

## 2. WebSphere Profiles

11. **How do you back up a profile?** `backupConfig.sh` (zip config), `manageprofiles -backupProfile`, or filesystem snapshots with servers stopped.
12. **Why use multiple profiles on one install?** Independent runtimes with shared binaries, so a patch is applied once.
13. **How does node sync work?** The node agent syncs with the dmgr (auto sync interval is configurable). Manual: `syncNode.sh` or Synchronize in the console.
14. **Can you rename a host or node?** Not easily. For hostname changes, update the config consistently or rebuild the node. Plan names up front.
15. **Dmgr profile corrupted. What now?** Restore from `backupConfig` or a filesystem backup. This is why dmgr backups are mandatory.

---

### Day 7 — 3. WebSphere Cluster (Questions 1–5)

## 3. WebSphere Cluster

1. **What is a cluster?** A logical group of identical servers (members) that share applications and provide scaling and failover.
2. **Vertical vs horizontal?** Vertical: multiple members on one node. Horizontal: members on different nodes (gives HW failover).
3. **How does workload management route?** Weighted round robin per member, with session affinity and prefer-local for EJB/ORB.
4. **What if the dmgr is down?** Apps keep running. You lose admin, config changes and sync. Plan for dmgr recovery.
5. **What if the node agent is down?** The servers keep running, but you can't manage or start them remotely and sync stops.

---

### Day 8 — 3. WebSphere Cluster (Questions 6–10)

## 3. WebSphere Cluster

6. **How do you do a rolling restart?** Use Ripplestart in the console or a script that stops, starts and verifies one member at a time.
7. **How do you add a cluster member?** Create a member from the template on the target node, sync, then start it. The plugin picks it up after regeneration.
8. **What is a core group and HA Manager?** A core group is a set of processes that monitor each other. HA Manager runs singleton services (transaction recovery, messaging engines).
9. **What is peer recovery?** Another member recovers the transaction logs of a failed member. It needs shared storage for the logs.
10. **What are dynamic clusters?** Clusters managed by operating policies (Intelligent Management) that auto-scale members.

---

### Day 9 — 3. WebSphere Cluster (Questions 11–15)

## 3. WebSphere Cluster

11. **How do you test failover?** Stop a member under load, verify the plugin reroutes, sessions survive and there are no errors.
12. **How do you size members per node?** By CPU cores, heap and load tests. Typically keep heap moderate and add members instead of huge heaps.
13. **A node is out of sync. What do you do?** Check the node agent and dmgr connectivity, then run `syncNode` or resync, and read the node agent logs.
14. **Cluster-scoped vs server-scoped resources?** Cluster scope keeps all members consistent. Server scope is for per-member overrides.
15. **How do you keep members identical?** Config at cluster scope, one deployment source, automation, and config diffs between members.

---

### Day 10 — 4. WebSphere IHS (IBM HTTP Server) (Questions 1–5)

## 4. WebSphere IHS (IBM HTTP Server)

1. **What is IHS?** An Apache-based web server that serves static content, terminates SSL and routes to WAS via the plugin.
2. **What is the WAS plugin?** `mod_was_ap24_http` plus `plugin-cfg.xml` (routes, clusters, transports).
3. **Key plugin-cfg elements?** `ServerCluster`, `Server`, `Transport`, `UriGroup`, `VirtualHostGroup`, `Route`.
4. **Regenerate and propagate plugin config?** Generate from the console (Web servers → Generate/Propagate) or `GenPluginCfg`, then copy to the web server and graceful restart if needed.
5. **Managed vs unmanaged web server?** Managed: registered with a node, so the dmgr can propagate config. Unmanaged: you copy files yourself.

---

### Day 11 — 4. WebSphere IHS (IBM HTTP Server) (Questions 6–10)

## 4. WebSphere IHS (IBM HTTP Server)

6. **Important plugin timeouts?** `ConnectTimeout`, `ServerIOTimeout`, `RetryInterval` (default 60 s), and `MaxConnections`.
7. **How does the plugin mark a server down?** On connect or I/O failures it marks the server down and retries after `RetryInterval`.
8. **Diagnose 502/503/504?** `http_plugin.log`, `error_log`, `access_log`. Check backend health, timeouts, max connections and the plugin version.
9. **IHS tuning?** MPM worker: `ThreadsPerChild`, `ServerLimit`, `MaxRequestWorkers` (`MaxClients`), `KeepAlive` and `KeepAliveTimeout`.
10. **SSL on IHS?** `ikeyman`/`ikeycmd` kdb + stash file, `Listen 443`, `SSLEnable`, `KeyFile`, and TLS 1.2+ with strong ciphers.

---

### Day 12 — 4. WebSphere IHS (IBM HTTP Server) (Questions 11–15)

## 4. WebSphere IHS (IBM HTTP Server)

11. **Restart without dropping requests?** `apachectl -k graceful` (or `bin/apachectl -k graceful`).
12. **Redirect HTTP to HTTPS?** mod_rewrite or a Redirect in the port 80 vhost.
13. **Hardening?** `ServerTokens Prod`, `ServerSignature Off`, disable TRACE, security headers, no directory listing, remove default pages, restrict admin.
14. **Why is the IHS keystore separate from WAS?** IHS uses its own kdb for inbound SSL. WAS keystores are for WAS endpoints. Manage and renew both.
15. **What should the timeouts look like end to end?** LB ≥ IHS ≥ plugin `ServerIOTimeout` ≥ app timeouts, aligned deliberately. A wrong order gives random 502/504s.

---

### Day 13 — 5. WebSphere Session Management (Questions 1–5)

## 5. WebSphere Session Management

1. **Session options?** In-memory (local), database persistence, memory-to-memory replication (DRS).
2. **How does session affinity work?** The `JSESSIONID` carries a clone ID. The plugin routes the user back to the same member.
3. **Default session timeout?** 30 minutes. The app's `web.xml` overrides the server setting.
4. **Cookie settings to know?** Name, path, domain, Secure, HttpOnly, max age. Set Secure and HttpOnly in PROD.
5. **DB persistence tuning?** Write frequency (end of servlet, manual, time-based) and write contents (all vs updated attributes) to cut DB load.

---

### Day 14 — 5. WebSphere Session Management (Questions 6–10)

## 5. WebSphere Session Management

6. **Memory-to-memory modes?** Both (peer-to-peer), client only, server only. It needs a replication domain.
7. **What is the in-memory session limit?** Max in-memory sessions (default 1000). Overflow is allowed or not depending on config, so size it for peak users.
8. **What happens to sessions on failover?** The plugin routes to another member, which loads the session from the DB or a replica. Without persistence, the session is lost.
9. **What breaks replication?** Non-serializable session objects and very large sessions.
10. **Session tracking modes?** Cookies (default), URL rewriting, SSL ID.

---

### Day 15 — 5. WebSphere Session Management (Questions 11–15)

## 5. WebSphere Session Management

11. **Users randomly logged out. Causes?** LB or plugin affinity broken, clone ID missing, cookie path/domain mismatch, timeout too short, or a member restart without persistence.
12. **Session fixation protection?** Regenerate the session ID after login, use Secure/HttpOnly cookies, and enable security integration.
13. **How do you size sessions?** (Average session size × peak concurrent sessions) against heap. Keep sessions small.
14. **DB vs DRS: which is better?** DB: durable and simple but a DB dependency and load. DRS: faster but uses member memory and is more complex at scale.
15. **Modern alternative?** An external cache (Redis/Hazelcast/Dynacache with a grid) or stateless design with tokens.

---

### Day 16 — 6. WebSphere JDBC (Questions 1–5)

## 6. WebSphere JDBC

1. **JDBC components?** JDBC provider (driver), data source (config), J2C auth alias (credentials), connection pool.
2. **Key pool settings?** Min/Max connections (default 1/10), Connection timeout (180 s), Reap time (180 s), Unused timeout (1800 s), Aged timeout, Purge policy, Statement cache size.
3. **How do you size the max pool?** (Concurrent DB requests needed) vs (DB max sessions ÷ total members). Never exceed the DB's capacity.
4. **What does "Test connection" do?** Opens a connection using the node's driver path. It confirms the driver, URL and credentials, but it is not a full app test.
5. **`ConnectionWaitTimeoutException` (J2CA0045E)?** The pool is exhausted. Causes: leaks, slow queries or an undersized pool. Fix the cause before raising the max.

---

### Day 17 — 6. WebSphere JDBC (Questions 6–10)

## 6. WebSphere JDBC

6. **What is `StaleConnectionException`?** The DB or network dropped the connection. Fix with a purge policy (`FailingConnectionOnly` or `EntirePool`) and pre-test or validation of connections.
7. **Purge policy: which?** `EntirePool` (default) is the safest after a DB outage. `FailingConnectionOnly` is lighter-touch.
8. **How do you detect connection leaks?** Pool PMI metrics (in use rising and never returning), `WAS.j2c` trace, and the app's unclosed connections in code.
9. **XA vs non-XA?** XA enables two-phase commit across resources. It is costlier and needs transaction log recovery.
10. **How do you tune the statement cache?** Raise it if there is repeated prepared statement use. Watch the memory and DB cursors.

---

### Day 18 — 6. WebSphere JDBC (Questions 11–15)

## 6. WebSphere JDBC

11. **RAC / DR in JDBC URL?** Use the vendor's failover features (Oracle service names and `ADDRESS_LIST`, DB2 client reroute) in the URL or custom properties.
12. **Password change for the DB?** Update the J2C alias, sync, then purge or restart (see Password Rotation).
13. **Scope choice?** Cluster scope for consistency. Server or node scope for exceptions.
14. **Where does the driver live?** A path variable (e.g., `ORACLE_JDBC_DRIVER_PATH`) pointing to the driver directory on every node.
15. **App says "DB is slow". How do you prove it?** PMI JDBC wait time and use time, thread dumps showing threads in the driver, and the DB's slow SQL (AWR).

---

### Day 19 — 7. WebSphere Security (Questions 1–5)

## 7. WebSphere Security

1. **Admin vs application security?** Admin security protects the console, wsadmin and JMX. Application security protects deployed apps. Enable both.
2. **User registry options?** Federated repositories (file, LDAP), standalone LDAP, local OS, custom.
3. **What is LTPA?** The token-based SSO mechanism between WAS cells and Domino and other servers. It uses shared keys; the default expiry is 120 minutes.
4. **How do you rotate LTPA keys?** Generate or export the new keys and import them on all participating cells, then users must re-authenticate.
5. **Admin roles?** Monitor, Configurator, Operator, Administrator, Deployer, Admin security manager, Auditor.

---

### Day 20 — 7. WebSphere Security (Questions 6–10)

## 7. WebSphere Security

6. **How do you secure the console?** SSL ports only (9043), role-based users, LDAP groups, session timeouts, and network restriction.
7. **Password encoding?** Use `PropFilePasswordEncoder` for client property files. `{xor}` is only obfuscation, not encryption; use AES.
8. **Java 2 security?** Policy-based permission control for application code. It is rarely used due to overhead, but required in some regulated settings.
9. **Hardening checklist?** TLS 1.2+, remove sample apps, disable unused ports and endpoints, file permissions, least-privilege OS user, patched.
10. **TAI, SPNEGO, SAML, OIDC?** Trust association interceptors and modern SSO. WAS supports SAML/OIDC through TAI features and Liberty-style configs.

---

### Day 21 — 7. WebSphere Security (Questions 11–15)

## 7. WebSphere Security

11. **Segregation of duties in a bank?** Separate admin, operator and auditor roles, enable the audit subsystem, and use named individual IDs only.
12. **Login failure to LDAP?** Check the bind DN and password, LDAP SSL trust, base DN, filters and SECJ error codes in `SystemOut.log`.
13. **How do you handle CVEs?** Track IBM security bulletins, apply fix packs and interim fixes, and use compensating controls if you can't patch immediately.
14. **Can you lock out the admin?** Yes. Keep a break-glass account and a documented recovery (`wsadmin` with security off is a last resort).
15. **What is a security audit finding you commonly see?** Weak TLS, plaintext passwords in scripts, shared admin IDs, default sample apps and expired certs.

---

### Day 22 — 8. WebSphere Performance Tuning (Questions 1–4)

## 8. WebSphere Performance Tuning

1. **Tuning approach?** Baseline → load test → change one thing → measure → document. No guesswork in PROD.
2. **JVM heap rules?** Set Xms = Xmx in PROD to avoid resizing, leave headroom for the OS and native memory, and watch GC.
3. **GC policy?** `gencon` is the default and best for most transactional apps. Size the nursery (`-Xmn`) for allocation rate.
4. **How do you analyse GC?** Enable verbose GC and read it with GCMV/GCViewer. Look at pause time, frequency, and heap after GC.

---

### Day 23 — 8. WebSphere Performance Tuning (Questions 5–8)

## 8. WebSphere Performance Tuning

5. **Which thread pools matter?** WebContainer, Default, ORB, and SIB. Defaults vary by version, so tune by load test.
6. **Is a bigger thread pool better?** No. Too many threads cause CPU contention and push load onto the DB. Size to what the downstream can handle.
7. **What are hung threads?** Threads running longer than the threshold (default 600 s; `WSVR0605W`). The warning is informational, not a kill.
8. **PMI and TPV?** Performance Monitoring Infrastructure collects metrics. Tivoli Performance Viewer shows them. Use a low overhead level in PROD.

---

### Day 24 — 8. WebSphere Performance Tuning (Questions 9–12)

## 8. WebSphere Performance Tuning

9. **How do you get a javacore?** `kill -3 <pid>`, or via wsadmin `AdminControl.invoke(jvm,'dumpThreads')`.
10. **How do you get a heap dump?** `generateHeapDump` in wsadmin, or on OOM via JVM options. Analyse the PHD/HPROF in MAT/HeapAnalyzer.
11. **Dynacache?** Servlet and object caching to reduce backend load. Size it carefully and set invalidation rules.
12. **JSP tuning?** Precompile JSPs and turn off reload checking in PROD.

---

### Day 25 — 8. WebSphere Performance Tuning (Questions 13–15)

## 8. WebSphere Performance Tuning

13. **OS-level tuning?** `ulimit`, TCP backlog and keepalive, swappiness, and file system. Check the vendor guidance.
14. **IHS and plugin tuning?** `ThreadsPerChild`, `KeepAlive`, plugin `MaxConnections` and timeouts, and enable compression where it helps.
15. **High CPU triage?** `top -H` → get the hot thread ID → convert to hex → find it in the javacore. Also check GC logs first.

---

### Day 26 — 9. WebSphere SSL (Questions 1–5)

## 9. WebSphere SSL

1. **Keystore vs truststore?** The keystore has your private keys and certs (identity). The truststore has the CA/signer certs you trust.
2. **Default WAS keystores?** `CellDefaultKeyStore`, `NodeDefaultKeyStore`, `CellDefaultTrustStore`, `NodeDefaultTrustStore` (PKCS12 by default in v9).
3. **Renew a CA-signed cert?** Create a CSR → CA signs → receive the cert and import the chain → update the alias → save and sync → restart the endpoints.
4. **Self-signed cert expiry?** Default lifetime is long, but renew before expiry. WAS can auto-renew with the expiration monitor.
5. **Retrieve signer from a port?** Console: SSL certificate and key management → Retrieve from port. Used for LDAP, DB and outbound SSL.

---

### Day 27 — 9. WebSphere SSL (Questions 6–10)

## 9. WebSphere SSL

6. **SSL config scope?** Cell, node, server, and outbound rules (Dynamic outbound selection), so you can set different configs per endpoint.
7. **TLS versions?** Set the protocol to TLSv1.2 (or TLSv1.3 on supported fix levels) and disable TLS 1.0/1.1.
8. **Mutual SSL?** Set client authentication to Supported or Required, and make sure the client cert's signer is in the truststore.
9. **SSL handshake failure troubleshooting?** Enable SSL trace or `-Djavax.net.debug=ssl:handshake`. Typical causes: unknown CA, hostname mismatch, expired cert, protocol or cipher mismatch.
10. **Verify cert from outside?** `openssl s_client -connect host:port -showcerts` and `keytool -list -v -keystore ...`.

---

### Day 28 — 9. WebSphere SSL (Questions 11–15)

## 9. WebSphere SSL

11. **Certificate expiry monitoring?** WAS expiration monitor, plus an external inventory and alerts at 60/30/15/7 days.
12. **Intermediate cert issues?** An incomplete chain causes failures on some clients only. Install the full chain in the right order.
13. **Change keystore password?** Update it in the keystore and in the SSL config entry. For IHS, regenerate the stash file.
14. **Renew with minimal downtime?** Plan a rolling approach per member or dynamic update where supported, and test in lower environments.
15. **Biggest SSL outage cause?** Expired certificates (including IHS kdb and downstream trust). Ownership and monitoring fix it.

---

### Day 29 — 10. WebSphere Deployment (Questions 1–5)

## 10. WebSphere Deployment

1. **Ways to deploy?** Admin console, `wsadmin` (`AdminApp.install/update`), Jython scripts, Ansible/Jenkins pipelines, REST.
2. **What goes in an install?** Targets, context root, virtual host mapping, JNDI/resource bindings, class loader policy.
3. **Class loader policies?** Parent-first (default) vs parent-last, and single vs multiple class loaders. Parent-last avoids conflicts with the app's own libraries.
4. **Update types?** Full application, single module, single file, partial application.
5. **Zero-downtime deploy?** Rolling update across members with a plugin that routes around the member being updated, or Rollout Update in the console.

---

### Day 30 — 10. WebSphere Deployment (Questions 6–10)

## 10. WebSphere Deployment

6. **Rollback plan?** Keep the previous EAR/WAR and the config backup. Redeploy the old version and sync.
7. **Why sync nodes after saving?** Config changes live in the dmgr's master repository until synced to nodes.
8. **App won't start. Checks?** `SystemOut.log`, missing JNDI or datasource, class loader conflicts, missing shared libraries, context root clashes.
9. **What are shared libraries?** Reusable JARs associated with apps or servers, which avoids bundling libs in every EAR.
10. **How do you verify a deployment?** App status, SystemOut "started" messages, smoke test URL, and health checks through IHS.

---

### Day 31 — 10. WebSphere Deployment (Questions 11–15)

## 10. WebSphere Deployment

11. **Install vs update?** Install is a new app. Update replaces content while preserving bindings.
12. **Virtual host mapping errors?** Missing the host:port alias causes 404s. Add the alias and regenerate the plugin.
13. **Pre-deployment checklist?** Approved change, config backup, artifact checksum, DB/schema dependencies, rollback plan, comms.
14. **Does a deployment need a server restart?** Often only the application restarts. A restart is needed for JVM, shared library or server-level changes.
15. **How do you automate with wsadmin?** Jython scripts parameterized by environment, run from CI/CD with encoded credentials and exit code checks.

---

### Day 32 — 11. WebSphere Fix Pack (Questions 1–5)

## 11. WebSphere Fix Pack

1. **Fix pack vs iFix?** Fix pack: cumulative maintenance. iFix (interim fix): a targeted fix for specific APARs.
2. **Standard patch process?** Backup → stop servers and node agents → IM update → verify → start → smoke test.
3. **Patch order in a cell?** Dmgr first (it must be at the same or higher level than the nodes), then nodes.
4. **How do you patch with no downtime?** Patch nodes one at a time while the other nodes serve traffic.
5. **How do you roll back?** IM rollback (`imcl rollback`) or restore from the filesystem backup.

---

### Day 33 — 11. WebSphere Fix Pack (Questions 6–10)

## 11. WebSphere Fix Pack

6. **Check the version?** `versionInfo.sh`, `historyInfo.sh`, or the IM installed packages list.
7. **How do you update Java?** Separately via IM Java SDK offerings, or `managesdk.sh` for profile SDK selection.
8. **Pre-checks?** Read the fix pack readme and prerequisites, disk space, compatibility with IHS/plugin, and any known issues.
9. **What to back up?** Binaries (tar/snapshot), profile config (`backupConfig`), and the IM data.
10. **IHS and plugin patching?** Patch them to a compatible level, and test the plugin after.

---

### Day 34 — 11. WebSphere Fix Pack (Questions 11–15)

## 11. WebSphere Fix Pack

11. **A patch failed. What now?** Read the IM log. If binaries are inconsistent, roll back or restore the snapshot, then retry.
12. **How do you apply an iFix?** IM with the iFix repository (or `imcl install <fixid>`), then verify with `versionInfo.sh`.
13. **Patch cadence?** Quarterly in line with security bulletins, with emergency patches for critical CVEs.
14. **Do profiles need updating after a patch?** Usually automatic, and you validate. Some fixes need profile augmentation per the readme.
15. **Testing strategy?** Lower environments first, regression and performance smoke tests, then PROD in a change window with a back-out plan.

---

### Day 35 — 12. WebSphere Monitoring (Questions 1–5)

## 12. WebSphere Monitoring

1. **What do you monitor?** JVM heap and GC, thread pools, JDBC pools, response time, error rate, server status, cert expiry and disk.
2. **Tools?** PMI/TPV, Dynatrace, AppDynamics, Splunk/ELK, Prometheus + JMX exporter, Nagios/Zabbix.
3. **Key logs?** `SystemOut.log`, `SystemErr.log`, `native_stdout/stderr.log`, `trace.log`, `activity.log`, FFDC.
4. **Log rotation?** Set size/time-based rotation and archive count in the server's logging config, and ship logs to central logging.
5. **Alert thresholds example?** Heap after GC > 85%, WebContainer pool > 80%, JDBC wait time rising, 5xx rate, `WSVR0605W`, GC pause > threshold.

---

### Day 36 — 12. WebSphere Monitoring (Questions 6–10)

## 12. WebSphere Monitoring

6. **Which messages do you grep for?** `WSVR0605W` (hung thread), `J2CA0045E` (pool timeout), `SRVE0777E`, `OutOfMemoryError`, `SECJ`, and `CWWKE`-style startup failures.
7. **Check server status?** `serverStatus.sh -all` (needs credentials when security is on).
8. **Enable PMI?** Console (Monitoring and Tuning → PMI) or wsadmin. Use "Basic" in PROD, "Extended" only for a short period.
9. **Synthetic monitoring?** Scripted transactions and health URLs through IHS to catch end-to-end issues.
10. **Capacity planning?** Trend heap, CPU, threads and pool usage, and project growth ahead of peaks.

---

### Day 37 — 12. WebSphere Monitoring (Questions 11–15)

## 12. WebSphere Monitoring

11. **How do you avoid alert fatigue?** Alert on symptoms and business impact, tune thresholds, de-duplicate, and use severity levels.
12. **JMX monitoring?** Use MBeans via `wsadmin` or a JMX exporter to pull metrics into your monitoring stack.
13. **Monitoring DB dependency?** Track connection errors, wait time, and slow queries, together with DB-side metrics.
14. **Dashboards?** Grafana, Splunk or Dynatrace with golden signals: latency, traffic, errors, saturation.
15. **After an incident, what do you add?** The missing alert and runbook that would have caught it earlier.

---

### Day 38 — 13. WebSphere Troubleshooting (Questions 1–4)

## 13. WebSphere Troubleshooting

1. **Server won't start?** Read `startServer.log`/`SystemOut.log`. Look for port conflicts, corrupt config, stale lock/pid, disk full, bad JVM args or missing JDBC drivers.
2. **OutOfMemoryError?** Collect the heap dump and javacore, check GC logs and the OOM type (heap, native, Metaspace-like class memory), then find the leak with MAT.
3. **High CPU?** `top -H` → thread ID → hex → javacore. Check GC first.
4. **Hung threads or slowness?** Take 3 javacores about 10-30 s apart and compare stuck threads and common locks or downstream calls.

---

### Day 39 — 13. WebSphere Troubleshooting (Questions 5–8)

## 13. WebSphere Troubleshooting

5. **Node agent can't sync?** Check the dmgr reachable on SOAP (8879), credentials, time sync and node agent logs, then `syncNode`.
6. **404 on an application?** Context root, virtual host alias, plugin regeneration, the app not started, or the app deployed to a different target.
7. **502/503 through IHS?** Backend down or slow, plugin marked the server down, or timeouts. See the IHS section.
8. **Login failures?** LDAP connectivity and bind, LTPA expiry or key mismatch, and `SECJ` codes.

---

### Day 40 — 13. WebSphere Troubleshooting (Questions 9–12)

## 13. WebSphere Troubleshooting

9. **What is a MustGather?** IBM's per-problem data-collection checklist. `collector.sh` bundles logs and config for IBM Support.
10. **Deadlock?** A javacore shows a "Deadlock detected" section with the threads and locks involved.
11. **"Too many open files"?** Check `ulimit -n` for the WAS user, `lsof -p <pid>`, socket leaks and CLOSE_WAIT. Fix the leak, then raise the limit.
12. **Slow startup?** Many apps, large JSP compilation, slow DB/LDAP connectivity, or slow entropy (`/dev/random`). Check the startup timings.

---

### Day 41 — 13. WebSphere Troubleshooting (Questions 13–15)

## 13. WebSphere Troubleshooting

13. **Enable trace dynamically?** Runtime trace in the console or wsadmin (`traceSpec`), and always turn it off after.
14. **Admin console unreachable?** Is the dmgr running, is the port open, is the SSL cert OK, is the admin app deployed, and any JVM memory issues?
15. **Your first 5 minutes in a P1?** Confirm impact and scope, check recent changes, check the LB/IHS/WAS/DB health, then read logs and resources.

---

### Day 42 — 14. WebSphere DR (Questions 1–5)

## 14. WebSphere DR

1. **RTO and RPO?** RTO: how long you can be down. RPO: how much data loss is acceptable.
2. **HA vs DR?** HA handles component failure within a site. DR handles a whole-site loss.
3. **Typical WAS DR design?** An identical cell at the DR site, DB replication (Data Guard/HADR), shared artifacts, and a traffic switch (GTM/DNS).
4. **Active-active vs active-passive?** Active-active: both sites serve traffic (complex data consistency). Active-passive: DR is on standby (warm or cold).
5. **Hostnames at the DR site?** Use virtual hostnames or aliases so config doesn't need editing on failover.

---

### Day 43 — 14. WebSphere DR (Questions 6–10)

## 14. WebSphere DR

6. **How do you keep DR in sync?** Automation (Ansible/git) for config, the same pipeline deploying apps to both, and certs and keystores replicated.
7. **Failover steps?** Declare DR → promote the DB → start the middleware → validate → switch the traffic → monitor.
8. **Failback?** Re-sync data back to primary, validate, then switch traffic back in a planned window.
9. **How often do you test DR?** At least annually (many banks do more). Record the evidence and RTO achieved.
10. **What dependencies matter?** DB, LDAP, MQ, file shares, LB/DNS, certificates, firewall rules and batch jobs.

---

### Day 44 — 14. WebSphere DR (Questions 11–15)

## 14. WebSphere DR

11. **Backup strategy?** `backupConfig` regularly, filesystem snapshots, off-site copies, and tested restores.
12. **Dmgr lost at primary?** Restore from backup to a new host with the same name or alias and `restoreConfig`, or rebuild from automation.
13. **Data loss on failover?** Possible within the RPO. Async replication loses recent transactions, and in-flight sessions are lost without persistence.
14. **Messaging and transactions at DR?** Recover transaction logs and messaging engines carefully. Define in-doubt transaction handling.
15. **IHS and plugin in DR?** Replicate the IHS config, certs and plugin config, and make sure the plugin points at DR servers.

---

### Day 45 — 15. WebSphere Ansible (WAS only) (Questions 1–5)

## 15. WebSphere Ansible (WAS only)

> Check current IBM/community collections and roles for WAS and IM. Where none fit, use `command`/`shell`/`script` with `imcl`, `manageprofiles.sh` and `wsadmin.sh -f`.

1. **Why Ansible for WAS?** Repeatable, idempotent, auditable builds, patching and deployments across many hosts, with no manual drift.
2. **How do you structure the inventory?** Groups such as `dmgr`, `was_nodes`, `ihs`, and per-environment `group_vars`.
3. **How do you install WAS?** A role that copies the response file template, runs `imcl` silently, and checks the installed version first for idempotency.
4. **How do you create a profile idempotently?** Check whether the profile exists (`creates:`/`stat`) before calling `manageprofiles.sh`.
5. **How do you run wsadmin from Ansible?** `command: wsadmin.sh -lang jython -f script.py` with templated scripts, and handle the return code and output.

---

### Day 46 — 15. WebSphere Ansible (WAS only) (Questions 6–10)

## 15. WebSphere Ansible (WAS only)

6. **How do you protect secrets?** Ansible Vault or an external vault (CyberArk/HashiCorp) and `no_log: true` on sensitive tasks.
7. **Rolling patching?** `serial: 1` with pre-stop checks, patch, start, health check, then the next host.
8. **Which templates?** Jinja2 for IM response files, `wsadmin` Jython scripts, IHS `httpd.conf`, and `plugin-cfg` helper files.
9. **Ordering in a cell build?** Dmgr first, then nodes with `addNode`, then clusters, resources, and deployments.
10. **How do you handle failures?** `block/rescue`, `failed_when`, and `any_errors_fatal`, with a rollback path.

---

### Day 47 — 15. WebSphere Ansible (WAS only) (Questions 11–15)

## 15. WebSphere Ansible (WAS only)

11. **How do you detect config drift?** Run in check mode where possible, or periodic playbooks comparing the effective config to the source of truth.
12. **Handlers?** Restart or graceful reload IHS or servers only when config changes.
13. **How do you test the roles?** Molecule or a sandbox cell, plus smoke tests.
14. **Where do you run it from?** AWX/Ansible Automation Platform with RBAC, an audit trail, and credentials management.
15. **Ansible limitations with WAS?** Many WAS tasks are scripts, so you must make them idempotent yourself, and `wsadmin` is slow, so batch the changes.

---

### Day 48 — 16. WebSphere DevOps (WAS only) (Questions 1–5)

## 16. WebSphere DevOps (WAS only)

1. **What does a WAS CI/CD pipeline look like?** Git → build (Maven/Gradle) → artifact repo (Nexus/Artifactory) → deploy via `wsadmin`/Ansible → smoke tests → promote.
2. **Config as code?** Keep Jython scripts, response files and templates in Git, versioned per environment.
3. **Environment promotion?** The same artifact moves through Dev → Test → UAT → PROD, with only environment properties changing.
4. **Approval gates?** Automated tests plus a manual approval for PROD and a change ticket reference.
5. **Rollback in the pipeline?** Redeploy the previous artifact version, which is stored and tagged, then verify.

---

### Day 49 — 16. WebSphere DevOps (WAS only) (Questions 6–10)

## 16. WebSphere DevOps (WAS only)

6. **How do you do blue-green with WAS?** Two clusters or cells behind a LB or IHS, deploy to idle, test, switch traffic, and keep the old one for rollback.
7. **Tools?** Jenkins/GitLab CI/Azure DevOps, Ansible, UrbanCode Deploy, SonarQube, and Nexus.
8. **How do you handle credentials in the pipeline?** A vault and the CI credential store. Never in the repo or logs.
9. **Smoke tests after deploy?** Health URL checks, a key transaction test, and log scans for new errors.
10. **DevSecOps?** SAST/DAST scanning, dependency checks, and image or config scanning before promotion.

---

### Day 50 — 16. WebSphere DevOps (WAS only) (Questions 11–15)

## 16. WebSphere DevOps (WAS only)

11. **Containers and WAS?** Traditional WAS can run in containers, but modernization usually targets Liberty or Open Liberty for lighter, faster deploys.
12. **How do you manage infra for WAS?** Terraform/Ansible for VMs, networks and load balancers, with Ansible for the middleware layer.
13. **Observability in DevOps?** Pipeline-linked dashboards, deployment markers in APM, and automated alerts on regressions.
14. **Metrics to track?** Deployment frequency, lead time, change failure rate and MTTR.
15. **Typical pipeline failures?** Environment drift, credentials expiry, a missing datasource, a class loader conflict, and sync problems. Add pre-flight checks.

---

### Day 51 — 17. WebSphere Password Rotation (Questions 1–5)

## 17. WebSphere Password Rotation

1. **Which passwords exist in WAS?** Admin users, LDAP bind, J2C aliases (DB/JMS), keystore and truststore passwords, LTPA password, client property files and script credentials.
2. **Rotate a DB password (J2C alias)?** Update the alias, save and sync, purge the pool or restart members rolling, then test the connection and watch the logs.
3. **Why the risk of account lockout?** Old connections or other apps retrying with the old password can lock the DB account. Coordinate with the DBA and purge the pool quickly.
4. **Zero-downtime pattern?** Dual accounts (rotate between account A and B), or have the DBA allow both passwords briefly.
5. **Change the LDAP bind password?** Update it in the federated repository config, test the connection, sync, and restart if needed.

---

### Day 52 — 17. WebSphere Password Rotation (Questions 6–10)

## 17. WebSphere Password Rotation

6. **Rotate the WAS admin password?** Change it in the registry, then update `soap.client.props`, `ssl.client.props`, `sas.client.props` and all scripts. Encode with `PropFilePasswordEncoder`.
7. **Keystore password change?** Change it in the keystore, update the SSL config entry, and regenerate the stash file for IHS kdb.
8. **LTPA key/password rotation?** Generate new keys, distribute them to all cells in the SSO domain, and expect users to log in again.
9. **How do you automate?** `wsadmin` scripts triggered by a PAM tool (CyberArk) or Ansible with a vault, and run in a controlled change.
10. **No plaintext rule?** Never store passwords in scripts or shell history. Use encoded props, vault retrieval and masked logs.

---

### Day 53 — 17. WebSphere Password Rotation (Questions 11–15)

## 17. WebSphere Password Rotation

11. **Rotation procedure?** Pre-checks → config backup → change → sync → validate → rollback if needed → close the change with evidence.
12. **Compliance angle in a bank?** Rotation every N days (e.g., 90), privileged accounts in a vault, audit evidence, and no shared IDs.
13. **What commonly breaks?** Forgotten scripts or monitoring users with the old password, stale connections, and apps with their own copy of the credential.
14. **How do you verify success?** Test connection, check for auth errors in `SystemOut.log`, a successful transaction, and no lockouts on the DB side.
15. **Service accounts vs personal IDs?** Use service accounts for runtime and named IDs for admin work, and rotate with ownership and documentation.

---

### Day 54 — 18. Manager Round Questions (Questions 1–5)

## 18. Manager Round Questions

1. **Tell me about yourself.** 60 seconds: years of experience, stack (WAS/IHS/Tomcat), domain (banking), your scale (servers, apps), and one big win.
2. **Describe your biggest PROD incident.** STAR: impact, your actions, root cause, fix, prevention. Be specific with times and numbers.
3. **How do you handle pressure in a P1?** Stay calm, structure the work (scope → evidence → fix), communicate every 15-30 min, and avoid risky changes.
4. **A time you made a mistake?** Pick a real one, own it, show the fix and the process or automation you added after.
5. **How do you handle conflict with developers or DBAs?** Use evidence (dumps, logs, metrics), keep it blameless, and agree on the next actions.

---

### Day 55 — 18. Manager Round Questions (Questions 6–10)

## 18. Manager Round Questions

6. **How do you prioritise multiple issues?** By business impact and urgency, communicate the order, and escalate when resources are short.
7. **How do you manage on-call and burnout?** Runbooks, automation, alert tuning, and rotation fairness.
8. **How do you mentor juniors?** Pair on incidents, runbooks, shadow-then-lead, and review their changes.
9. **Process improvements you drove?** Examples: cert expiry monitoring, automated patching, a faster deployment pipeline, with before/after numbers.
10. **How do you handle a risky change request?** Risk assessment, test evidence, a back-out plan, a window and approvals. Push back on missing information.

---

### Day 56 — 18. Manager Round Questions (Questions 11–15)

## 18. Manager Round Questions

11. **How do you communicate with non-technical stakeholders?** Plain language, impact and ETA, next update time, no jargon.
12. **Disagree with your manager?** Raise it privately with data, propose an alternative, then commit to the decision.
13. **Why are you leaving?** Positive framing: growth, scale, new tech or scope, never badmouth the current employer.
14. **Why this company/role?** Show you researched their stack and scale, and how your experience maps to their problems.
15. **Where do you see yourself in 5 years?** Senior/lead or architect, owning reliability and automation, mentoring a team.

---

### Day 57 — 19. WebSphere Design / Architect (Questions 1–4)

## 19. WebSphere Design / Architect

1. **Design an HA WAS ND for banking?** Redundant LBs → 2+ IHS (DMZ) → cell with 2+ nodes and vertical members → HA DB/LDAP → DR site with replicated config and data.
2. **Single cell vs multiple cells?** Multiple cells limit blast radius and allow independent patching or ownership. One cell is simpler but couples everything to one dmgr.
3. **Network zones?** DMZ for IHS, app zone for WAS, data zone for DB, and a management zone for the dmgr and admin access. Firewall only the needed ports.
4. **How do you size?** Load-test-driven: TPS and peak concurrency, response targets, heap per member, N+1 capacity and growth headroom.

---

### Day 58 — 19. WebSphere Design / Architect (Questions 5–8)

## 19. WebSphere Design / Architect

5. **Security architecture?** TLS everywhere, LDAP/SSO with RBAC, vaulted secrets, hardening, WAF at the edge, and auditing.
6. **Session design?** Prefer stateless where possible. Otherwise DB or DRS persistence, with sticky sessions and small objects.
7. **Scalability plan?** Horizontal scale by adding nodes and members. Consider dynamic clusters and automation for provisioning.
8. **Environment strategy?** Dev/Test/UAT/PROD/DR with parity in versions, topology shape, and config, and scaled-down sizing for lower environments.

---

### Day 59 — 19. WebSphere Design / Architect (Questions 9–12)

## 19. WebSphere Design / Architect

9. **Patching strategy?** Quarterly rolling patches, a test environment first, automation, and a documented back-out.
10. **Migration paths?** WAS 8.5 → 9, or traditional WAS → Liberty/containers, using migration tooling (WASPreUpgrade/WASPostUpgrade, Migration Toolkit) and a phased cutover.
11. **Observability design?** Central logs, metrics, APM and traces, golden-signal dashboards, and alerting with runbooks.
12. **Automation design?** IaC and config as code (Ansible + Git), pipelines for deploys, and drift detection.

---

### Day 60 — 19. WebSphere Design / Architect (Questions 13–15)

## 19. WebSphere Design / Architect

13. **DR design?** Defined RTO/RPO, replicated data, config-synced DR cell, a GTM/DNS switch, and scheduled tests.
14. **Eliminating single points of failure?** Redundant LB, IHS, nodes, DB (RAC/HADR), LDAP, network paths, and a backed-up dmgr.
15. **WAS vs Liberty vs Tomcat vs JBoss?** WAS ND: full Java EE and enterprise support, centralized admin. Liberty: lightweight, containers. Tomcat: servlet-only, simple. JBoss/WildFly: open-source Java EE. Pick by app needs, support and cost.

---
