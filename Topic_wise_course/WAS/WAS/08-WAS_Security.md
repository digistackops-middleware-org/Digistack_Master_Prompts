# WebSphere Authentication & Authorization: Unified Master Course

## Training Environment

Every lab and incident runs on one environment, **DigiStack Bank on cell BankCell01**, so each lesson builds on the one before. Traffic flows: browser → IBM HTTP Server → WebSphere plug-in → application cluster → PostgreSQL and IBM MQ.

| Component | Role in the course |
|---|---|
| WebSphere ND 9.0.5.28 | Platform for all security configuration (8.5.5 differences noted in lessons) |
| DMGR | Central administration; where cell-wide security is configured |
| Node01, Node02 and node agents | Managed nodes; used for certificate synchronization and restrict-access lessons |
| PaymentCluster | Runs PaymentApp (UPI and cards): Teller, Manager, Auditor roles |
| CustPortalCluster | Runs CustPortal (internet banking): customer login and SSO |
| IBM HTTP Server 9.0.5.28 | Front-end web server and plug-in |
| LDAP / Active Directory | Central identity source through a federated repository |
| PostgreSQL 16 | Banking database; credentials held as J2C authentication aliases |
| IBM MQ | Banking event messaging; queue manager authentication |
| Linux | Operating system; shell commands taught with each lesson |
| Admin Console and wsadmin (Jython) | The two configuration methods taught for every topic |

---

## Master Roadmap

The course moves from concepts to configuration to failure handling: foundations, architecture, registries, administrative roles, application security, LTPA and SSO, backend authentication, SSL, advanced authentication, enterprise administration, troubleshooting, automation, capstone, interview pack. Priority modules are marked with a star.

| # | Module | Days | Lessons | Labs and incidents |
|---|---|---|---|---|
| 1 | Security Foundations | 1 to 4 | L1 to L4 | Labs 1.1, 1.2 (inside lesson days) |
| 2 | WebSphere Security Architecture and Enabling Security | 5 to 9 | L5 to L8 | Labs 2.1 (inside lessons), 2.2 |
| 3 ⭐ | User Registries and LDAP | 10 to 26 | L9 to L22 | Labs 3.1, 3.2; registry assessment |
| 4 | Administrative Security and Roles | 27 to 35 | L23 to L29 | Labs 4.1, 4.2 |
| 5 | Application Authentication and Authorization | 36 to 47 | L30 to L37 | Labs 5.1 to 5.4 |
| 6 | LTPA and Single Sign-On | 48 to 54 | L38 to L42 | Labs 6.1, 6.2 |
| 7 | JAAS, Backend Authentication and Secrets | 55 to 63 | L43 to L48 | Labs 7.1 to 7.3 |
| 8 | SSL/TLS and Certificates | 64 to 68 | L49 to L53 | Lab 8.1 (inside lessons) |
| 9 | Advanced Authentication | 69 to 74 | L54 to L57 | Labs 9.1, 9.2 |
| 10 | Enterprise Security Administration | 75 to 80 | L58 to L60 | Labs 10.1 to 10.3 |
| 11 ⭐ | Production Troubleshooting | 81 to 97 | L61 | 15 incident days + gauntlet |
| 12 | wsadmin Security Automation | 98 to 100 | L62 to L63 | Lab 12.1 |
| 13 | Capstone: DigiStack Bank Security Implementation | 101 to 106 | none | 12 phases + final assessment |
| IP | Interview Mastery Pack | 107 to 111 | none | 7 packs, 80 items |
| | **Total** | **111** | **63** | **24 labs, 15 incidents** |

---

## Module 1: Security Foundations (Days 1 to 4)

**Outcome:** you understand enterprise security fundamentals before you configure anything in WebSphere. Both labs run inside the lesson days.

| Day | Lesson | Topic | Source |
|---:|---|---|---|
| 1 | L1 | What security is and why banks cannot turn it off; authentication vs authorization (bank gate analogy) | DS L1; OA T1, T2 |
| 2 | L2 | User, group, role, permission, identity, credential; realm, principal, subject | DS L2; OA T3 |
| 3 | L3 | Identification, authentication, authorization, auditing; how an access decision is made. **Lab 1.2:** classify banking scenarios as authentication or authorization | DS L3, L4; DS M1 lab 2 |
| 4 | L4 | Least privilege and separation of duties. **Lab 1.1:** build the DigiStack user access matrix and design roles for Customer, Teller, Manager and Auditor | DS L5; DS M1 labs 1, 3 |

---

## Module 2: WebSphere Security Architecture and Enabling Security (Days 5 to 9)

**Outcome:** you can explain how the WebSphere security components work together, and you can switch security on in BankCell01 without locking yourself out.

| Day | Lesson | Topic | Source |
|---:|---|---|---|
| 5 | L5 | WebSphere security architecture from zero: user registry, authentication mechanism and authorization, and how they connect | DS L6, L9 |
| 6 | L6 | Global security, administrative security and application security: what each one protects. **Lab 2.1:** explore all three in the Admin Console | DS L7, L8; DS M2 labs 1, 2 |
| 7 | L7 | How WebSphere checks user identity and permissions internally | DS L10 |
| 8 | L8 | Enable and disable global security (Admin Console and wsadmin); what breaks when security turns on | OA T6, T7 |
| 9 | Lab 2.2 | Enable security in BankCell01 safely with a file-based registry, verify the configuration, practice the rollback | DS M2 lab 3, M3 lab 1; OA T8 |

---

## Module 3 ⭐: User Registries and LDAP (Days 10 to 26)

**Priority module, full pace.** Outcome: you can design, configure, change and repair the centralized identity source behind a bank's WebSphere cell, in the Admin Console and in wsadmin.

| Day | Lesson | Topic | Source |
|---:|---|---|---|
| 10 | L9 | What a user registry is; the three registry types compared | DS L16; OA T4, T5 |
| 11 | L10 | Local operating system registry and custom registry: how they work and why banks reject them | DS L19; OA T9 |
| 12 | L11 | Standalone LDAP registry: concepts | DS L18; OA T10 |
| 13 | L12 | Standalone LDAP: full Admin Console configuration | OA T10 |
| 14 | L13 | Standalone LDAP: full wsadmin configuration | OA T10 |
| 15 | L14 | Federated repositories: why they are the enterprise standard | DS L17; OA T11 |
| 16 | L15 | Supported LDAP products (Active Directory, TDS, OID, eDirectory) and bank usage patterns | OA T12 |
| 17 | L16 | Bind DN and password: the service account that can take down your cell | OA T13 |
| 18 | L17 | Base DN and user, group and member filters, decoded with an Active Directory example | OA T14 |
| 19 | L18 | Multiple LDAPs and a file repository in one realm | OA T15 |
| 20 | L19 | File repository (FileRegistry.xml), realm configuration and the primary realm | OA T16, T17 |
| 21 | L20 | LDAP failover with multiple hosts; the LDAPS connection on port 636 (certificate trust is completed in L51) | OA T18 |
| 22 | L21 | LDAP authentication flow, LDAP groups and first-line troubleshooting | DS L20 |
| 23 | L22 | Changing registries in production: the TDS to AD zero-downtime story | OA T19 |
| 24 | Lab 3.1 | Configure federated repositories; create users and groups in the file repository | DS M4 labs 1, 2 |
| 25 | Lab 3.2 | Connect BankCell01 to AD or LDAP, log in with an LDAP user, then break the connection and fix it | DS M4 labs 3, 4; OA T20 |
| 26 | Assessment | Registry assessment: configuration quiz and repair of a deliberately broken LDAP configuration | OA Day 18 |

---

## Module 4: Administrative Security and Roles (Days 27 to 35)

**Outcome:** you control who can administer WebSphere, with groups-first role mapping, and you can recover when an administrator is locked out. Banking application roles are separate and come in Module 5.

| Day | Lesson | Topic | Source |
|---:|---|---|---|
| 27 | L23 | Administrative console security; administrative users and groups; groups-first practice | DS L11, L12; OA T24 |
| 28 | L24 | The administrative roles (Monitor, Configurator, Operator, Administrator, Deployer, Auditor, Admin Security Manager) and the capability matrix with banking staff examples | DS L13, L14; OA T21, T22 |
| 29 | L25 | Assigning users and groups to administrative roles in the Admin Console and with `mapUsersToAdminRole` | OA T23 |
| 30 | L26 | Multi-administrator risk and the Admin Security Manager role | OA T25, T26 |
| 31 | L27 | Fine-grained administrative security and authorization groups (taught once; DigiStack taught it twice) | DS L14, L42; OA T27 |
| 32 | L28 | Restricting access to the DMGR, node agents and application servers | DS L15 |
| 33 | L29 | Administrator password change procedure; lockout recovery and break-glass access | OA T28, T29 |
| 34 | Lab 4.1 | Build the BankCell01 role structure (WAS_Admins, WAS_Ops, WAS_Auditors), assign roles, then log in as each user and verify the restrictions | DS M3 labs 2, 3, 4; OA Day 23 lab |
| 35 | Lab 4.2 | Implement fine-grained administrative security for one cluster | DS M9 lab 2 |

---

## Module 5: Application Authentication and Authorization (Days 36 to 47)

**Outcome:** you can secure the DigiStack banking applications end to end, from login method to role-based access on web pages and EJB methods.

| Day | Lesson | Topic | Source |
|---:|---|---|---|
| 36 | L30 | How WebSphere authenticates a web user | DS L21 |
| 37 | L31 | Basic authentication and form-based authentication | DS L22 |
| 38 | L32 | Application security versus administrative security; security roles in an EAR or WAR | DS L26; OA T30, T31 |
| 39 | L33 | Web application security with web.xml: constraints, URL patterns, HTTP methods | DS L27 |
| 40 | L34 | Mapping users and groups to application roles in the Admin Console and wsadmin; Everyone vs All Authenticated; J2EE roles vs registry groups | DS L28; OA T32, T33, T36 |
| 41 | L35 | EJB security and method-level authorization | DS L29 |
| 42 | L36 | RunAs identity and service IDs; how `isUserInRole` works internally | DS L30; OA T34, T35 |
| 43 | L37 | End to end: CustPortal login, authentication, authorization, then PaymentApp | OA T37 |
| 44 | Lab 5.1 | Configure form-based and basic authentication | DS M5 labs 1, 2 |
| 45 | Lab 5.2 | Create security roles in web.xml and map WebSphere users and groups to them | DS M6 labs 1, 2 |
| 46 | Lab 5.3 | Secure PaymentApp: Teller can deposit and withdraw, only Manager approves high-value transfers, Auditor is read-only | DS M6 labs 3, 4; OA T38 |
| 47 | Lab 5.4 | Configure and test EJB method-level security | DS M6 lab 5 |

---

## Module 6: LTPA and Single Sign-On (Days 48 to 54)

**Outcome:** you understand how a login is remembered as a token, how one login works across applications and cells, and how token expiry causes outages.

| Day | Lesson | Topic | Source |
|---:|---|---|---|
| 48 | L38 | LTPA tokens and keys: what they are and how WebSphere uses them | DS L23; OA T39 |
| 49 | L39 | LTPA key management: export and import of ltpa.jceks, rotation, expiration; why DR keys must match PROD | DS L25; OA T40 |
| 50 | L40 | Single sign-on: the LtpaToken2 cookie, the domain name, SSO across applications and servers | DS L24; OA T47 |
| 51 | L41 | Cross-cell SSO between PROD and DR | DS L25; OA T48 |
| 52 | L42 | Token timeout versus session timeout; web SSO versus application SSO; the LTPA expiry outage story | OA T45, T49, T50 |
| 53 | Lab 6.1 | Configure LTPA | DS M5 lab 3 |
| 54 | Lab 6.2 | Configure and test single login across the Admin Console and PaymentApp | DS M5 lab 4; OA T52 |

---

## Module 7: JAAS, Backend Authentication and Secrets (Days 55 to 63)

**Outcome:** you can secure WebSphere's connections to PostgreSQL and IBM MQ, keep passwords out of plain sight, and rotate them without downtime.

| Day | Lesson | Topic | Source |
|---:|---|---|---|
| 55 | L43 | Java Authentication and Authorization Service (JAAS): login modules, Subjects, Principals and Credentials | DS L31, L32 |
| 56 | L44 | WebSphere JAAS login configurations: WSLogin and the others | DS L33 |
| 57 | L45 | Password encoding and secrets: {xor} encoding and the audit trap, stronger encryption, secure configuration | DS L44; OA T41 |
| 58 | L46 | J2C authentication data and JDBC authentication for PostgreSQL, in the Admin Console and wsadmin | DS L34; OA T42 |
| 59 | L47 | IBM MQ authentication, identity mapping and RunAs | DS L35; OA T43 |
| 60 | L48 | Zero-downtime credential rotation: the two-alias technique | OA T44 |
| 61 | Lab 7.1 | Explore JAAS login configurations; inspect Subjects, Principals and Credentials | DS M7 labs 1, 2 |
| 62 | Lab 7.2 | Configure J2C authentication data, then JDBC and IBM MQ backend authentication | DS M7 labs 3, 4 |
| 63 | Lab 7.3 | Rotate the PaymentCluster database password with zero downtime | OA T46 |

---
After SSL
---

## Module 8: SSL/TLS and Certificates (Days 64 to 68)

**Outcome:** you can tell SSL/TLS apart from authentication, manage keystores and truststores, and keep certificates from expiring unnoticed. This module sits before advanced authentication, as the "After SSL" note in the DigiStack course asked.

| Day | Lesson | Topic | Source |
|---:|---|---|---|
| 64 | L49 | SSL/TLS versus authentication: understanding the difference | DS L36 |
| 65 | L50 | Keystores, truststores and signers in WebSphere | OA T53 |
| 66 | L51 | LDAP over SSL: import the signer and complete the trust chain started in L20. **Lab 8.1 (part 1):** switch BankCell01 to ldaps | OA T54 |
| 67 | L52 | Certificate expiry monitoring: a check script and a renewal routine. **Lab 8.1 (part 2):** run the expiry check against BankCell01 | OA T55 |
| 68 | L53 | Node certificate problem leading to node synchronization failure: symptom and fix | OA T56 |

---

## Module 9: Advanced Authentication (Days 69 to 74)

**Outcome:** you understand the stronger authentication mechanisms used in enterprise banks and can place each one in the DigiStack architecture.

| Day | Lesson | Topic | Source |
|---:|---|---|---|
| 69 | L54 | Client certificate authentication and mutual TLS | DS L37 |
| 70 | L55 | Kerberos and SPNEGO authentication | DS L38; OA T51 |
| 71 | L56 | CSIv2 security and EJB authentication | DS L39 |
| 72 | L57 | Trust Association Interceptors, proxy-based SSO and advanced authentication integration | DS L40; OA T51 |
| 73 | Lab 9.1 | Configure client certificate authentication and test mutual TLS | DS M8 labs 1, 2 |
| 74 | Lab 9.2 | Explore Kerberos and SPNEGO integration, CSIv2 and Trust Association Interceptors | DS M8 labs 3, 4 |

---

## Module 10: Enterprise Security Administration (Days 75 to 80)

**Outcome:** you can run WebSphere security at enterprise level: separate security domains, hardened production settings, and evidence ready for an audit. Ox Alpha topics T72 to T78 ("Production Procedures") had numbers but no titles; this module covers them using the DigiStack Module 9 content.

| Day | Lesson | Topic | Source |
|---:|---|---|---|
| 75 | L58 | Cell-level security and security domains | DS L41 |
| 76 | L59 | Production security hardening | DS L43; OA T72 to T78 |
| 77 | L60 | Security auditing, access reviews and compliance | DS L45; OA T72 to T78 |
| 78 | Lab 10.1 | Configure a separate WebSphere security domain | DS M9 lab 1 |
| 79 | Lab 10.2 | Perform a security hardening exercise on BankCell01 | DS M9 lab 3 |
| 80 | Lab 10.3 | Conduct a user access review and security audit | DS M9 lab 4 |

> Fine-grained administrative security (DS L42) and password management (DS L44) are not repeated here; they are taught in L27 and L45.

---

## Module 11 ⭐: Production Troubleshooting (Days 81 to 97)

**Priority module, full pace.** Outcome: you can independently find and fix WebSphere security incidents from logs. All ten DigiStack scenarios and all Ox Alpha troubleshooting days are merged into 15 incident days, each a hands-on break-and-fix lab following the incident day format.

| Day | Item | Scenario | Source |
|---:|---|---|---|
| 81 | L61 | Troubleshooting method: reading SECJ, CWWIM and CWWIS messages; the incident steps; login failure basics | DS L46; OA header |
| 82 | Incident 1 | Cannot log in to the Admin Console | DS S6; OA T57 |
| 83 | Incident 2 | User locked, or not found in the registry | OA T58 |
| 84 | Incident 3 | LDAP connection refused or bind DN failed (server will not start); LDAP server unavailable | DS S3; OA T59 |
| 85 | Incident 4 | Users invisible after a registry change | DS S10; OA T60 |
| 86 | Incident 5 | Login works but console buttons are missing (Monitor versus Administrator) | OA T61 |
| 87 | Incident 6 | Role mapping lost after a federated repository change | DS S10; OA T62 |
| 88 | Incident 7 | HTTP 401 for a customer; HTTP 403 for a teller who cannot deposit on PaymentApp | DS S1, S2, L48; OA T63 |
| 89 | Incident 8 | Re-login on every request; LTPA token expires unexpectedly | DS S4, L47; OA T64 |
| 90 | Incident 9 | SSO broken between PROD and DR; SSO works in one application but fails in another | DS S5; OA T65 |
| 91 | Incident 10 | J2C wrong password, data source fails, payments down | DS S7; OA T66 |
| 92 | Incident 11 | Expired certificate breaks LDAP over SSL, nobody can log in | OA T67 |
| 93 | Incident 12 | Administrator password forgotten: full recovery walkthrough | OA T68 |
| 94 | Incident 13 | UAT versus PROD role mismatch; console works but application authorization fails | OA T69, T70 |
| 95 | Incident 14 | IBM MQ rejects WebSphere connections | DS S8 |
| 96 | Incident 15 | Unauthorized administrative access detected in a test environment; pre-audit access review failure | DS S9; OA T71 |
| 97 | Gauntlet | Five mock outages, diagnosed from logs only | OA Day 53; DS L50 |

---

## Module 12: wsadmin Security Automation (Days 98 to 100)

**Outcome:** you can automate security administration safely. wsadmin steps were already taught inside every lesson, so this module does not re-teach topics; it turns those steps into one reusable script library.

| Day | Lesson | Topic | Source |
|---:|---|---|---|
| 98 | L62 | wsadmin for security administration: connecting, AdminTask and AdminConfig, security objects | DS L49; OA T79 to T81 |
| 99 | L63 | Building the security script library: registries, administrative roles, application role mapping, LTPA, J2C aliases, SSL | DS L49; OA T82 to T85 |
| 100 | Lab 12.1 | Automate security administration on BankCell01 with wsadmin, including a check step and a rollback step | DS M10 lab 6; OA T86, T87 |

---

## Module 13: Capstone, DigiStack Bank Complete Security Implementation (Days 101 to 106)

**Outcome:** you implement authentication and authorization across the whole DigiStack environment, then defend it against the ten final incident challenges. Phases reuse the earlier labs at full scale; they do not re-teach them.

| Day | Capstone phases | What you deliver |
|---:|---|---|
| 101 | Phase 1 | Complete security architecture design |
| 102 | Phases 2 to 4 | Global security configured, enterprise user registry integrated, banking users and groups created |
| 103 | Phases 5 to 7 | Administrative roles, application authentication, application authorization |
| 104 | Phases 8 to 9 | LTPA and SSO; JDBC and IBM MQ authentication |
| 105 | Phases 10 to 11 | SSL and certificate-based authentication; auditing and security hardening |
| 106 | Phase 12 + final assessment | Replay the ten final incident challenges on the capstone build; final practical assessment |

### Banking user access matrix

Application roles and WebSphere administrative roles are separate and are configured independently.

| User | Access permissions |
|---|---|
| Customer | Own balance, transactions and transfers |
| Teller | Deposit, withdraw and customer lookup |
| Manager | Teller operations and transaction approval |
| Auditor | Read-only reports and audit information |
| WAS Operator | Monitor and restart servers |
| WAS Administrator | Manage WebSphere configuration and security |

### Final incident challenges (Phase 12)

Each is resolved with the incident format and a written incident note.

| # | Scenario | Practised earlier in |
|---:|---|---|
| 1 | Customer cannot log in (HTTP 401) | Incident 7 |
| 2 | Teller logs in but cannot deposit (HTTP 403) | Incident 7 |
| 3 | LDAP server becomes unavailable | Incident 3 |
| 4 | LTPA token expires unexpectedly | Incident 8 |
| 5 | SSO works in one application but fails in another | Incident 9 |
| 6 | WebSphere administrator cannot access the Admin Console | Incident 1 |
| 7 | JDBC connection fails due to incorrect authentication data | Incident 10 |
| 8 | IBM MQ rejects WebSphere connections | Incident 14 |
| 9 | Unauthorized administrative access is detected in a test environment | Incident 15 |
| 10 | Security configuration changes cause application login failures | Incidents 4 and 6 |

---

## Interview Mastery Pack (Days 107 to 111)

**Outcome:** 80 prepared answers at 10-year experience level. It adds to, and does not replace, the beginner, intermediate and senior interview questions that close every lesson. The troubleshooting pack draws directly on the Module 11 incidents.

| Day | Pack | Items |
|---:|---|---:|
| 107 | Real interview questions and answers (10-year level) | 20 |
| 108 | "Recent issues you faced" answers; behavioral and leadership questions | 5 + 5 |
| 109 | Banking scenario-based questions | 20 |
| 110 | Troubleshooting-based questions | 20 |
| 111 | Outage war stories in STAR format; architecture and design questions (lead level) | 5 + 5 |
| | **Total** | **80** |

---

## Final Learning Outcomes

After all 111 days you can work as a WebSphere Security Administrator in an enterprise banking production environment. Tick each outcome when you can do it unaided.

- [ ] Explain WebSphere authentication and authorization architecture
- [ ] Configure global security and administrative security
- [ ] Integrate LDAP and federated repositories, and change registries safely
- [ ] Create and manage enterprise users and groups
- [ ] Configure administrative roles, including fine-grained administration
- [ ] Configure application security roles and permissions
- [ ] Configure LTPA and single sign-on, including across cells
- [ ] Explain JAAS, Subjects, Principals and login modules
- [ ] Configure J2C authentication data and rotate passwords with zero downtime
- [ ] Secure JDBC and IBM MQ connections
- [ ] Manage keystores, truststores and certificate expiry
- [ ] Explain mutual TLS, Kerberos, CSIv2 and Trust Association Interceptors
- [ ] Configure security domains, hardening and auditing
- [ ] Troubleshoot HTTP 401 and 403 errors
- [ ] Troubleshoot LDAP, LTPA and SSO failures
- [ ] Automate security administration with wsadmin
- [ ] Handle real-world enterprise security incidents and document them
- [ ] Answer senior-level interview questions on all of the above

---

## Coverage Map

Every item from both sources has a home: 50 of 50 DigiStack lessons, 41 of 41 DigiStack labs, 10 of 10 DigiStack scenarios, and Ox Alpha topics T1 to T71, the registry assessment, the gauntlet and the interview pack. U = unified lesson number.

### DigiStack lessons to unified lessons

| DigiStack module | Where its lessons went |
|---|---|
| M1 Security Fundamentals | L1 to U L1; L2 to U L2; L3 and L4 to U L3; L5 to U L4 |
| M2 Security Architecture | L6 and L9 to U L5; L7 and L8 to U L6; L10 to U L7 |
| M3 Administrative Security | L11 and L12 to U L23; L13 and L14 to U L24; L14 also to U L27; L15 to U L28 |
| M4 User Registry and LDAP | L16 to U L9; L17 to U L14; L18 to U L11; L19 to U L10; L20 to U L21 |
| M5 Authentication | L21 to U L30; L22 to U L31; L23 to U L38; L24 to U L40; L25 to U L39 and L41 |
| M6 Application Authorization | L26 to U L32; L27 to U L33; L28 to U L34; L29 to U L35; L30 to U L36 |
| M7 JAAS and Backend Authentication | L31 and L32 to U L43; L33 to U L44; L34 to U L46; L35 to U L47 |
| M8 Advanced Security | L36 to U L49; L37 to U L54; L38 to U L55; L39 to U L56; L40 to U L57 |
| M9 Enterprise Administration | L41 to U L58; L42 to U L27; L43 to U L59; L44 to U L45; L45 to U L60 |
| M10 Troubleshooting | L46 to U L61; L47 to Incident 8; L48 to Incident 7; L49 to U L62 and L63; L50 to the Day 97 gauntlet |

### Ox Alpha topics to unified lessons

| Ox Alpha topics | Where they went |
|---|---|
| T1 to T8 (foundations, enabling security) | T1, T2 to U L1; T3 to U L2; T4, T5 to U L9; T6, T7 to U L8; T8 to Lab 2.2 |
| T9 to T20 and registry assessment | T9 to U L10; T10 to U L11 to L13; T11 to U L14; T12 to U L15; T13 to U L16; T14 to U L17; T15 to U L18; T16, T17 to U L19; T18 to U L20; T19 to U L22; T20 to Lab 3.2; assessment to Day 26 |
| T21 to T29 and role lab | T21, T22 to U L24; T23 to U L25; T24 to U L23; T25, T26 to U L26; T27 to U L27; T28, T29 to U L29; lab to Lab 4.1 |
| T30 to T38 (application users) | T30, T31 to U L32; T32, T33, T36 to U L34; T34, T35 to U L36; T37 to U L37; T38 to Lab 5.3 |
| T39 to T46 (LTPA and passwords) | T39 to U L38; T40 to U L39; T41 to U L45; T42 to U L46; T43 to U L47; T44 to U L48; T45 to U L42; T46 to Lab 7.3 |
| T47 to T56 (SSO and SSL) | T47 to U L40; T48 to U L41; T49, T50 to U L42; T51 to U L55 and L57; T52 to Lab 6.2; T53 to U L50; T54 to U L51; T55 to U L52; T56 to U L53 |
| T57 to T71 and gauntlet | Incidents 1 to 15 and the Day 97 gauntlet |
| T72 to T91 (no titles in source) | T72 to T78 to U L59, L60 and Labs 10.1 to 10.3; T79 to T87 to U L62, L63 and Lab 12.1; T88 to T91 to Module 13 |
| Interview mastery pack | Interview Mastery Pack, Days 107 to 111 |

### Labs

The 35 DigiStack labs in Modules 1 to 9 merged into 21 unified labs (1.1, 1.2, 2.1, 2.2, 3.1, 3.2, 4.1, 4.2, 5.1 to 5.4, 6.1, 6.2, 7.1, 7.2, 9.1, 9.2, 10.1 to 10.3). The six DigiStack Module 10 labs became Lab 12.1 and the incident days. Two labs come only from Ox Alpha: **Lab 7.3** (password rotation) and **Lab 8.1** (LDAPS and certificate expiry).

---

## Progress Tracker

Set each module's status as you go. Counts match the master roadmap.

| Module | Days | Lessons | Labs | Status |
|---|---:|---:|---|---|
| 1 Security Foundations | 4 | 4 | 2 | Not started |
| 2 Security Architecture and Enabling Security | 5 | 4 | 2 | Not started |
| 3 User Registries and LDAP ⭐ | 17 | 14 | 2 + assessment | Not started |
| 4 Administrative Security and Roles | 9 | 7 | 2 | Not started |
| 5 Application Authentication and Authorization | 12 | 8 | 4 | Not started |
| 6 LTPA and Single Sign-On | 7 | 5 | 2 | Not started |
| 7 JAAS, Backend Authentication and Secrets | 9 | 6 | 3 | Not started |
| 8 SSL/TLS and Certificates | 5 | 5 | 1 | Not started |
| 9 Advanced Authentication | 6 | 4 | 2 | Not started |
| 10 Enterprise Security Administration | 6 | 3 | 3 | Not started |
| 11 Production Troubleshooting ⭐ | 17 | 1 | 15 incidents + gauntlet | Not started |
| 12 wsadmin Security Automation | 3 | 2 | 1 | Not started |
| 13 Capstone | 6 | 0 | 12 phases + final assessment | Not started |
| Interview Mastery Pack | 5 | 0 | 7 packs | Not started |
| **Total** | **111** | **63** | **24 labs, 15 incidents** | |

### Overall completion

- [ ] All 63 lessons completed
- [ ] All 24 module labs completed
- [ ] Registry assessment passed
- [ ] All 15 incidents resolved and documented
- [ ] Gauntlet passed
- [ ] Capstone completed and final practical assessment passed
- [ ] Interview Mastery Pack completed (80 items)