# 🔐 DigiStack Bank — SSL/TLS & WebSphere SSL: Zero to Expert
---

## 1. Lab Environment — DigiStack Bank / BankCell01

All lessons use one banking environment so every concept connects to the next.

| Component | Detail |
|---|---|
| Cell | `BankCell01` — WebSphere ND 8.5.5 / 9.0 |
| Management | Deployment Manager (DMGR), Node Agents on `Node01`, `Node02` |
| Clusters | `PaymentCluster`, `CustPortalCluster` |
| Web tier | IBM HTTP Server (IHS) + WebSphere plugin, KDB / GSKit |
| Registry | LDAP (ldaps, port 636) |
| Messaging | IBM MQ (TLS channels) |
| Databases | PostgreSQL (primary lab DB), Oracle / DB2 (optional) |
| External | External HTTPS API |

### Target Architecture

```text
                    Banking Customer
                           |
                           | HTTPS (leg 1)
                           v
                      Web Browser
                           |
                           v
                  IBM HTTP Server (IHS)
                   SSL cert · KDB / GSKit
                           |
                           | HTTPS via Plugin (leg 2)
                           v
                 WebSphere ND  —  BankCell01
        +------------------+-------------------+
        |                  |                   |
       DMGR           Node Agents       Application Servers
                      (Node01/02)       PaymentCluster
                                        CustPortalCluster
                                               |
        +----------------+---------------+-----+----------+
        |                |               |                |
        v                v               v                v
      LDAP           PostgreSQL        IBM MQ        External API
     (ldaps)        (SSL / TLS)        (TLS)          (HTTPS)
```

> **Key idea:** every arrow is an **independent TLS connection** with its own handshake, its own certificates, and its own session keys.

---

### PART 1 — SSL/TLS Foundations (Lessons 1–45)

#### Module 1 — Core Concepts (Lessons 1–7 · 7 lessons) 🟢 Beginner

| Done | # | Lesson | Practical Lab | Src |
|:-:|:-:|---|---|---|
| ⬜ | 1 | What is SSL/TLS (the bank-vault handshake analogy) | Lab 1: Observe a real TLS connection with `openssl s_client` | A1–10*, B1 |
| ⬜ | 2 | Symmetric vs Asymmetric Encryption | Lab 2: Encrypt a file with AES and with RSA; compare | B2 |
| ⬜ | 3 | Public/Private Key Pairs | Lab 3: Generate an RSA key pair, sign and verify a file | B4 |
| ⬜ | 4 | What's Inside a Certificate (CN, SAN, Issuer, Validity, Key) | Lab 4: Dissect a certificate with `openssl x509 -text` | B3 |
| ⬜ | 5 | CA-signed vs Self-signed Certificates (bank rules) | Lab 5: Compare self-signed and CA-signed trust results | A12, B5 |
| ⬜ | 6 | Certificate Chain Deep Dive (Root → Intermediate → Server) | Lab 6: Inspect and verify a chain; break it by removing the intermediate | A11, B15 |
| ⬜ | 7 | Keystore vs Truststore (the #1 confusion) | Lab 7: Create a keystore and a truststore; see what goes in each | A21, B6, B11 |

#### Module 2 — The TLS Protocol (Lessons 8–11 · 4 lessons) 🟢 Beginner → 🟡 Intermediate

| Done | # | Lesson | Practical Lab | Src |
|:-:|:-:|---|---|---|
| ⬜ | 8 | SSL/TLS Handshake — Step by Step | Lab 8: Capture and inspect TLS handshake messages | A17, B7 |
| ⬜ | 9 | TLS Versions — 1.0, 1.1, 1.2, 1.3 (why banks ban TLS 1.0) | Lab 9: Test which TLS versions a server supports | A18, B8 |
| ⬜ | 10 | Cipher Suites and Cipher Algorithms | Lab 10: Inspect and test cipher suites | A19, B8 |
| ⬜ | 11 | Key Exchange, Session Keys & TLS 1.2 vs 1.3 Internals | Lab 11: Compare TLS 1.2 and TLS 1.3 key establishment and round trips | A20, A67 |

#### Module 3 — SSL Tools, Keystore Types & Formats (Lessons 12–21 · 10 lessons) 🟡 Intermediate

> **This module = the tools.** Learn OpenSSL, `keytool`, iKeyman and GSKit (`gsk8capicmd_64`), then the keystore types and file formats they work with.

| Done | # | Lesson | Practical Lab | Src |
|:-:|:-:|---|---|---|
| ⬜ | 12 | SSL Tools — OpenSSL: Install & Essential Commands | Lab 12: Install OpenSSL; run `version`, `genrsa`, `x509`, `s_client` basics | A24, B13 |
| ⬜ | 13 | SSL Tools — `keytool` (Java's keystore tool) | Lab 13: Create, list and delete entries with `keytool` | A24, B13 |
| ⬜ | 14 | SSL Tools — iKeyman (GUI) & `ikeycmd` | Lab 14: Create a key database and list its certificates in iKeyman | A24, B13 |
| ⬜ | 15 | SSL Tools — **GSKit `gsk8capicmd_64`**: Setup & Essential Commands (`-keydb`, `-cert`, `-certreq`, stash) | Lab 15: Set `PATH`/`LD_LIBRARY_PATH`; create a KDB with stash; run `-cert -list`, `-cert -details`, `-cert -add`, `-cert -delete` | A24, B13 |
| ⬜ | 16 | SSL Tools — Which Tool to Use When (OpenSSL vs `keytool` vs iKeyman vs `gsk8capicmd_64`) | Lab 16: Do the same task in all four tools; fill the decision table | A24, B13 |
| ⬜ | 17 | Keystore Types — JKS and JCEKS | Lab 17: Create JKS and JCEKS; see what each can store | A22, B12 |
| ⬜ | 18 | Keystore Types — PKCS12 | Lab 18: Create PKCS12; convert JKS → PKCS12 | A22, B12 |
| ⬜ | 19 | Keystore Types — CMS/KDB, Stash Files (`.sth`) & Tool Compatibility Matrix | Lab 19: Create a KDB + stash with `gsk8capicmd_64`; test which tool opens which type | A22, B12 |
| ⬜ | 20 | Text Formats — PEM, CRT, CER, KEY (and DER) | Lab 20: Identify a format by its header; convert PEM ↔ DER | A23 |
| ⬜ | 21 | Bundle Formats — P12 / PFX and Conversions | Lab 21: Build a P12 from key + cert + chain; extract it back to PEM | A23 |

#### Module 4 — Creating & Managing Certificates (Lessons 22–39 · 18 lessons) 🟡 Intermediate

> **This module = creating certificates.** Create certs with each tool, move them between stores, request signed certs with CSRs, and handle SAN, wildcard and expiry.

| Done | # | Lesson | Practical Lab | Src |
|:-:|:-:|---|---|---|
| ⬜ | 22 | Creating a Certificate with OpenSSL | Lab 22: Create key, CSR and self-signed cert for a DigiStack Bank server | A25, B10 |
| ⬜ | 23 | Creating a Certificate with `keytool` | Lab 23: Create the same certificate with `keytool -genkeypair` | A25, B10 |
| ⬜ | 24 | Creating a Certificate with iKeyman | Lab 24: Create the same certificate in iKeyman | A25, B10 |
| ⬜ | 25 | Creating a Certificate with `gsk8capicmd_64` + Comparing All Four | Lab 25: `-cert -create` in a KDB; compare all four outputs with `openssl x509 -text` | A25, B10 |
| ⬜ | 26 | Exporting Certificates (public cert vs private key) | Lab 26: Export a cert and a P12; learn what is safe to share | A26 |
| ⬜ | 27 | Importing Certificates & Verifying Trust | Lab 27: Import a signer into a truststore; verify with `keytool -list` and `s_client` | A26 |
| ⬜ | 28 | Import & Export with `gsk8capicmd_64` (`-cert -add`, `-cert -extract`, `-cert -export`, `-cert -import`) | Lab 28: Move certificates and key pairs between a KDB, PKCS12 and PEM | A26 |
| ⬜ | 29 | What is a CSR? What's Inside It | Lab 29: Generate a CSR; read it with `openssl req -text -noout` | A13 |
| ⬜ | 30 | The Bank-CA Signing Flow | Lab 30: Sign the CSR with a lab CA; import the signed cert and chain | A13 |
| ⬜ | 31 | Generate CSR — Single Hostname (key size, subject fields) | Lab 31: Generate a correct single-hostname CSR | A14 |
| ⬜ | 32 | Generate CSR — Multiple SAN Entries (config file, extensions) | Lab 32: Generate a CSR with multiple SAN entries; verify the SANs | A14 |
| ⬜ | 33 | Generate & Receive a CSR with `gsk8capicmd_64` (`-certreq -create`, `-certreq -receive`) | Lab 33: Create a CSR in a KDB, get it signed by the lab CA, receive the signed cert | A14 |
| ⬜ | 34 | SAN vs CN — The Concept | Lab 34: Read CN and SAN in a certificate; see which one wins | A15 |
| ⬜ | 35 | Hostname Verification — Pass and Fail Tests | Lab 35: Test hostname verification success and failure | A15 |
| ⬜ | 36 | Wildcard Certificates (and the one-level limit) | Lab 36: Generate a wildcard cert; show it does not cover two levels | A65, B19 |
| ⬜ | 37 | Multi-SAN Certificates for PaymentCluster & DR Hostnames | Lab 37: Generate a multi-SAN cert that includes DR hostnames | A65, B19 |
| ⬜ | 38 | Certificate Validity — Reading Dates and Days Left | Lab 38: Read `notBefore` / `notAfter`; calculate days remaining | A16 |
| ⬜ | 39 | Expiring Certificate Lab | Lab 39: Create a short-lived cert; watch the failure when it expires | A16 |

#### Module 5 — Mutual TLS & Linux Diagnostics (Lessons 40–45 · 6 lessons) 🟡 Intermediate

| Done | # | Lesson | Practical Lab | Src |
|:-:|:-:|---|---|---|
| ⬜ | 40 | One-way vs Mutual TLS — The Concept and Handshake Difference | Lab 40: Compare one-way and mutual handshakes with `s_client -msg` | A27, B9 |
| ⬜ | 41 | mTLS Configuration Lab | Lab 41: Configure mTLS between two test endpoints (`s_server` / `s_client`) | A27, B9 |
| ⬜ | 42 | `openssl s_client` — Basics (connect, `-showcerts`, read the output) | Lab 42: Inspect a live TLS connection | A28 |
| ⬜ | 43 | `openssl s_client` — Advanced (`-servername`, `-tls1_2`, `-CAfile`, `-starttls`) | Lab 43: Test versions, SNI and CA verification | A28 |
| ⬜ | 44 | Linux SSL Errors — Reading Error Messages (wrong CA, expired, hostname) | Lab 44: Simulate and fix wrong-CA, expired and hostname failures | A29 |
| ⬜ | 45 | SSL Ports & Firewall Troubleshooting (`ss`, `nc`, `curl -v`, firewalld) | Lab 45: Simulate and fix closed-port and firewall failures | A73 |

---

### PART 2 — WebSphere SSL Administration (Lessons 46–76)

> From here, **every lesson shows Admin Console steps and wsadmin (Jython) steps side by side.**

#### Module 6 — WebSphere SSL Architecture & Configuration Model (Lessons 46–53 · 8 lessons) 🟡 Intermediate

| Done | # | Lesson | Practical Lab | Src |
|:-:|:-:|---|---|---|
| ⬜ | 46 | WebSphere SSL Architecture & Where WebSphere Uses SSL | Lab 46: Draw the architecture; list every SSL connection in BankCell01 | A31, A32 |
| ⬜ | 47 | WebSphere Keystores, Truststores & Defaults (`CellDefault*`, `NodeDefault*`, DefaultPersonal / DefaultRoot) | Lab 47: Explore default stores and default certificates | A33, A35, B14 |
| ⬜ | 48 | SSL Config Objects in `security.xml` — SSLConfig, key sets, repertoire | Lab 48: Map one SSLConfig to its keystore, truststore and key set in `security.xml` | A41, B21 |
| ⬜ | 49 | Key Managers and Trust Managers | Lab 49: Inspect key-manager and trust-manager settings | A43 |
| ⬜ | 50 | Cell, Node & Server Scopes — Inheritance (the scope trap) | Lab 50: Compare cell/node/server SSL settings; reproduce the scope trap | A34, B22 |
| ⬜ | 51 | Inbound vs Outbound SSL — How WAS Picks a Config (repertoire mapping, dynamic outbound endpoint, `ssl.Default`, scoped per-backend configs) | Lab 51: Test inbound/outbound; prove which SSLConfig WAS selects | A42, A44, B23, B28, B44 |
| ⬜ | 52 | Admin Console SSL Configuration & Secure Admin Port 9043 | Lab 52: Explore SSL screens; connect to the secure admin console | A36, B24 |
| ⬜ | 53 | wsadmin SSL Automation (`getSSLConfig`, `createSSLConfig`, change key/trust) | Lab 53: Script SSL changes with wsadmin (Jython) | B30 |

#### Module 7 — Certificates in WebSphere (Lessons 54–57 · 4 lessons) 🟡 Intermediate → 🔴 Advanced

| Done | # | Lesson | Practical Lab | Src |
|:-:|:-:|---|---|---|
| ⬜ | 54 | Creating a New Keystore | Lab 54: Create a keystore (console + wsadmin) | A37 |
| ⬜ | 55 | Personal Certificates — Self-signed, CSR & Bank-CA-signed | Lab 55: Create a personal cert, generate a CSR, receive the signed cert | A38, B17 |
| ⬜ | 56 | Signer Certificates — Import, Export, `retrieveSignerFromPort` | Lab 56: Retrieve, import, export and verify a signer | A39, A40, B16 |
| ⬜ | 57 | Renewing & Replacing a WebSphere Certificate — Safe Staged Procedure | Lab 57: Full CSR → sign → replace the default cert on DMGR, with rollback | A56, B20, B27 |

#### Module 8 — Internal WebSphere SSL (Lessons 58–61 · 4 lessons) 🔴 Advanced

| Done | # | Lesson | Practical Lab | Src |
|:-:|:-:|---|---|---|
| ⬜ | 58 | DMGR ↔ Node Agent SSL Communication (sync & file transfer) | Lab 58: Inspect DMGR-to-Node Agent SSL; practise the correct rotation order | A45, B25 |
| ⬜ | 59 | CSIv2 / SAS — SSL for EJB / IIOP | Lab 59: Inspect and configure CSIv2 inbound/outbound transport | B26 |
| ⬜ | 60 | Application Server SSL Configuration | Lab 60: Configure application-server SSL | A46 |
| ⬜ | 61 | WebSphere SSL & Application Deployment (HTTPS) | Lab 61: Deploy and test an application over HTTPS | A47 |

#### Module 9 — Browser → IHS → Plugin → WebSphere (Lessons 62–68 · 7 lessons) 🔴 Advanced

| Done | # | Lesson | Practical Lab | Src |
|:-:|:-:|---|---|---|
| ⬜ | 62 | Browser → IHS HTTPS (port 443, virtual host mapping) | Lab 62: Enable HTTPS on IHS | A49, B31 |
| ⬜ | 63 | IHS Key Database (KDB), GSKit & Stash Files — IHS setup (generic GSKit commands were taught in Lessons 15 and 19) | Lab 63: Build the IHS KDB + stash; add server cert and chain; set `KeyFile` / `SSLStashFile` in `httpd.conf` | A71, B32 |
| ⬜ | 64 | `plugin-cfg.xml` — Routing Basics | Lab 64: Read and regenerate `plugin-cfg.xml` | B33 |
| ⬜ | 65 | Plugin → WebSphere SSL (IHS-to-WAS HTTPS: plugin keyring, truststore, Secure transport) | Lab 65: Configure plugin SSL to WebSphere | A48, A50, B34 |
| ⬜ | 66 | Virtual Hosts & Host Aliases (9080 / 9443) | Lab 66: Map aliases; reproduce the silent drop | B36 |
| ⬜ | 67 | End-to-End HTTPS Trace (browser dev tools → plugin log → SystemOut) | Lab 67: Trace one request through every layer | B35 |
| ⬜ | 68 | **LAB:** Full HTTPS Chain — Browser → IHS → PaymentCluster | Lab 68: Build the full valid-chain setup with a validation script and rollback | B38 |

#### Module 10 — Backend SSL: LDAP, MQ, Databases, APIs (Lessons 69–76 · 8 lessons) 🔴 Advanced

| Done | # | Lesson | Practical Lab | Src |
|:-:|:-:|---|---|---|
| ⬜ | 69 | WebSphere → LDAP over SSL (ldaps:636) | Lab 69: Import signer, enable ldaps, test the connection | B39 |
| ⬜ | 70 | WebSphere → IBM MQ TLS (+ cipher-name mapping `SSL_` ↔ `TLS_`) | Lab 70: Configure MQ TLS and map cipher names correctly | A53, B40 |
| ⬜ | 71 | WebSphere → Oracle & DB2 SSL (JDBC URL properties, per-DataSource truststore) | Lab 71: Configure an SSL data source *(Oracle optional)* | A51, B41 |
| ⬜ | 72 | WebSphere → PostgreSQL SSL | Lab 72: Configure PostgreSQL SSL for DigiStack Bank | A52 |
| ⬜ | 73 | J2C Alias + SSL, and Certificate-based DB Authentication | Lab 73: Combine J2C alias with SSL; try certificate-based login | B42, B43 |
| ⬜ | 74 | WebSphere → External API SSL | Lab 74: Configure trust for an external HTTPS API | A54 |
| ⬜ | 75 | Mutual SSL Authentication in WebSphere | Lab 75: Configure mutual SSL | A55 |
| ⬜ | 76 | **LAB + ASSESSMENT:** Backend SSL | Lab 76: Enable ldaps for the registry + SSL DataSource for the payment DB; quiz; fix a broken ldaps config | B45, B-Day28 |

---

### PART 3 — Enterprise PKI & Advanced Cryptography (Lessons 77–82)

#### Module 11 — PKI & Advanced Crypto (Lessons 77–82 · 6 lessons) 🔴 Advanced → ⭐ Expert

| Done | # | Lesson | Practical Lab | Src |
|:-:|:-:|---|---|---|
| ⬜ | 77 | PKI Architecture — Public Key Infrastructure | Lab 77: Build the DigiStack Bank PKI (Root, Intermediate, Issuing CA) | A61 |
| ⬜ | 78 | RSA, ECC, DH and ECDHE | Lab 78: Compare the four algorithms | A62 |
| ⬜ | 79 | Perfect Forward Secrecy (PFS) | Lab 79: Demonstrate PFS | A63 |
| ⬜ | 80 | Key Usage and Extended Key Usage (EKU) | Lab 80: Inspect KU/EKU; break a cert with the wrong EKU | A64 |
| ⬜ | 81 | SNI — Server Name Indication | Lab 81: Configure and test SNI | A66 |
| ⬜ | 82 | CRL, OCSP and Certificate Revocation | Lab 82: Simulate revocation checking | A68 |

---

### PART 4 — SSL Troubleshooting Mastery (Lessons 83–94)

> ⭐ The most important part for interviews. Every lesson uses:
> **Symptom → Causes → Investigation → Logs (SSLTrace, SystemOut codes) → Fix → Validation**

#### Module 12 — Troubleshooting (Lessons 83–94 · 12 lessons) 🔴 Advanced → ⭐ Expert

| Done | # | Lesson (Scenario) | Practical Lab | Src |
|:-:|:-:|---|---|---|
| ⬜ | 83 | `SSLHandshakeException: certificate_unknown` — trust missing (the daily classic) | Lab 83: Reproduce and fix | B46 |
| ⬜ | 84 | Certificate Expired — console, app and backend all down at once (war story) | Lab 84: Reproduce the expiry cascade and recover | B29, B47 |
| ⬜ | 85 | `unable to find valid certification path` — incomplete chain / missing intermediate | Lab 85: Reproduce and fix (why Chrome works but WAS fails) | B48 |
| ⬜ | 86 | Hostname Mismatch & Trust-Validation Failures (CN/SAN) | Lab 86: Troubleshoot trust and hostname failures | A69, B49 |
| ⬜ | 87 | `no cipher suites in common` / Unsupported TLS Version | Lab 87: Diagnose version vs cipher mismatch | B50 |
| ⬜ | 88 | SSL Synchronization Failure — Node Agent won't sync after cert change | Lab 88: Simulate and fix sync failure | A58, B51 |
| ⬜ | 89 | Plugin SSL Failures — handshake error → 503 on HTTPS only | Lab 89: Reproduce plugin cert mismatch; read `http_plugin.log` | B37, B52 |
| ⬜ | 90 | LDAP SSL Broke → Nobody Can Log In (signer renewal under pressure) | Lab 90: 20-minute recovery drill | B53 |
| ⬜ | 91 | MQ Channel Cipher Mismatch Walkthrough | Lab 91: Reproduce and fix a cipher-spec mismatch | B54 |
| ⬜ | 92 | Java JVM SSL & JSSE Architecture + `-Djavax.net.debug` | Lab 92: Enable and analyse JSSE SSL debugging | A70 |
| ⬜ | 93 | WebSphere SSL Trace & Reading Handshake Dumps | Lab 93: Enable and analyse WebSphere SSL traces | A72, B55 |
| ⬜ | 94 | 🧪 **Gauntlet:** Production SSL Incidents (5 mock outages from real logs) | Lab 94: Solve 5 incidents; start your 15-incident handbook | A59, B56 |

---

### PART 5 — Production Operations & Hardening (Lessons 95–99)

#### Module 13 — Operations (Lessons 95–99 · 5 lessons) ⭐ Expert

| Done | # | Lesson | Practical Lab | Src |
|:-:|:-:|---|---|---|
| ⬜ | 95 | TLS Hardening — Disable TLS 1.0/1.1 & Weak Ciphers (Linux, IHS, `ssl.xml`, JVM props) | Lab 95: Harden to TLS 1.2 only; verify with scans | A30, B58 |
| ⬜ | 96 | Certificate Expiry Monitoring & Automation Across All Nodes | Lab 96: Build the expiry script, cron job and report | A57, B18, B59 |
| ⬜ | 97 | Zero-Downtime Certificate Renewal — Planning & Full Cutover (backup → import → swap → validate → rollback) | Lab 97: Zero-downtime renewal simulation | A74, B57 |
| ⬜ | 98 | Bank ITIL Change Flow for Certificates | Lab 98: Walk a change ticket → approval → backup → change → validate → close | B61 |
| ⬜ | 99 | Enterprise SSL Audit & Security Compliance (PCI-DSS style) | Lab 99: Perform an enterprise SSL audit and write the report | A75 |

---

### PART 6 — Architecture & Final Capstone (Lessons 100–102)

#### Module 14 — Lead-Level Design (Lessons 100–102 · 3 lessons) ⭐ Expert

| Done | # | Lesson | Practical Lab | Src |
|:-:|:-:|---|---|---|
| ⬜ | 100 | Multi-Cell & DR SSL Design — PROD / UAT / DR, DMGR chains, keystore & cert parity (split-brain SSL) | Lab 100: Design PROD/UAT/DR trust and write a parity-check script | B60, B62 |
| ⬜ | 101 | End-to-End Encryption Strategy — Browser → IHS → WAS → LDAP → MQ → DB (draw & defend) | Lab 101: Draw the strategy and defend it in a mock Lead interview | B63 |
| ⬜ | 102 | 🏁 **FINAL CAPSTONE:** Secure BankCell01 End to End | Lab 102: Implement everything in [Section 6](#6-capstone-project--deliverables) | A60, B64, Capstone |

> \* **A1–A10:** the first ten lessons of the 75-lesson syllabus were not included in the source text. Lessons 1–7 above rebuild that foundation from the day-wise plan. If your original Lessons 1–10 had different topics, compare them against Appendix A and add anything missing.

---

## 5. Suggested Study Plan

About **1 hour per day**. Modules 1–2 are short concept lessons (≈ 2 per day). Modules 3–5 are small, focused lessons: **1 lesson per day**, each with its own hands-on lab. Later modules run at about 1–1.5 lessons per day.

| Phase | Lessons | Suggested days | Pace |
|---|---|:-:|---|
| Module 1 — Core Concepts | 1–7 | 4 | 🐢 Full |
| Module 2 — TLS Protocol | 8–11 | 3 | 🐢 Full |
| Module 3 — SSL Tools, Keystore Types & Formats | 12–21 | 10 | 🐢 Full — 1 lesson/day |
| Module 4 — Creating & Managing Certificates | 22–39 | 18 | 🐢 Full — 1 lesson/day |
| Module 5 — mTLS & Linux Diagnostics | 40–45 | 6 | 🐢 Full — 1 lesson/day |
| Module 6 — WAS SSL Architecture | 46–53 | 6 | 🐢 Full |
| Module 7 — Certificates in WAS | 54–57 | 4 | 🐢 Full |
| Module 8 — Internal WAS SSL | 58–61 | 3 | 🐢 Full |
| Module 9 — Browser → IHS → Plugin → WAS | 62–68 | 6 | 🐢 Full |
| Module 10 — Backend SSL | 69–76 | 7 | 🐢 Full |
| Module 11 — PKI & Advanced Crypto | 77–82 | 4 | ⚡ Compressed |
| Module 12 — Troubleshooting Mastery ⭐ | 83–94 | 10 | 🐢 Full — do not shorten |
| Module 13 — Operations & Hardening | 95–99 | 4 | ⚡ Compressed |
| Module 14 — Architecture & Capstone | 100–102 | 4 | ⚡ Compressed |
| **Total** | **102 lessons** | **≈ 89 days** | |

---

## 6. Capstone Project & Deliverables

### Project: DigiStack Bank — Enterprise SSL/TLS Security Implementation

**Objective:** Secure the complete BankCell01 infrastructure using enterprise SSL/TLS practices, like a real banking production environment.

### Capstone Implementation Phases

| Phase | Implementation | Lessons |
|:-:|---|---|
| 1 | SSL/TLS fundamentals | 1–11 |
| 2 | SSL tools, keystore types & formats | 12–21 |
| 3 | Creating & managing certificates | 22–39 |
| 4 | Mutual TLS & Linux diagnostics | 40–45 |
| 5 | WebSphere SSL architecture & configuration | 46–61 |
| 6 | IHS & plugin SSL | 62–68 |
| 7 | LDAP, database, MQ and external API SSL | 69–76 |
| 8 | PKI & advanced TLS security | 77–82 |
| 9 | Troubleshooting & SSL debugging | 83–94 |
| 10 | Hardening, monitoring, renewal & audit | 95–99 |
| 11 | Multi-cell / DR design & final implementation | 100–102 |

### Final Acceptance Checklist — "Secure BankCell01 fully"

- [ ] All default certificates replaced (no `DefaultPersonal` left in production)
- [ ] **TLS 1.2 only** everywhere (TLS 1.0/1.1 disabled; weak ciphers removed)
- [ ] Browser → IHS and IHS → WebSphere both HTTPS with valid chains
- [ ] `ldaps` registry and SSL DataSource for PostgreSQL working
- [ ] IBM MQ TLS and external API trust working
- [ ] Expiry monitoring running on all nodes
- [ ] DR keystore / certificate parity verified

### Final Project Deliverables

1. SSL/TLS architecture diagram
2. Enterprise PKI architecture document
3. Certificate inventory with expiry dates
4. Keystore and truststore inventory
5. IHS KDB and stash file documentation
6. WebSphere SSL configuration document
7. DMGR and Node Agent SSL communication runbook
8. Browser-to-IHS HTTPS configuration runbook
9. IHS-to-WebSphere HTTPS configuration runbook
10. LDAP, PostgreSQL and IBM MQ SSL runbooks
11. Certificate renewal and rollback procedure
12. SSL monitoring and expiry report
13. Production SSL troubleshooting handbook covering **at least 15 incidents**
14. Final SSL security audit report

---

## 7. Production Scenarios You Must Master

You must be able to troubleshoot all of these **independently**:

| # | Scenario | Covered in lesson |
|:-:|---|:-:|
| 1 | Expired SSL certificate | 84 |
| 2 | Certificate not trusted | 83 |
| 3 | Missing intermediate certificate | 85 |
| 4 | Hostname mismatch | 86 |
| 5 | SSL handshake failure | 83, 93 |
| 6 | Unsupported TLS version | 87 |
| 7 | No common cipher suite | 87 |
| 8 | Incorrect keystore password | 94 |
| 9 | Incorrect truststore configuration | 83, 94 |
| 10 | IHS KDB or stash file problem | 63, 94 |
| 11 | IHS/plugin-to-WebSphere SSL failure | 89 |
| 12 | DMGR and Node Agent SSL communication failure | 88 |
| 13 | PostgreSQL SSL connection failure | 72, 94 |
| 14 | IBM MQ TLS connection failure | 91 |
| 15 | LDAP SSL failure (nobody can log in) | 90 |
| 16 | Certificate renewal causing application downtime | 97 |

---

## 8. Interview Mastery Pack (after Lesson 102)

| # | Pack | Count |
|:-:|---|:-:|
| 1 | Real interview Q&A (10-year level) | 20 |
| 2 | "Recent SSL issues you faced" answers | 5 |
| 3 | Banking scenario-based questions | 20 |
| 4 | Troubleshooting-based questions | 20 |
| 5 | Outage war stories (STAR format) | 5 |
| 6 | Behavioral / Leadership questions | 5 |
| 7 | Architecture / Design (Lead level) | 5 |
| | **Total** | **80** |

---

## 9. Progress Tracker

| Part | Module | Lessons | Count | Status |
|---|---|---:|:-:|---|
| 1 — Foundations | 1 — Core Concepts | 1–7 | 7 | ⬜ NOT STARTED |
| 1 — Foundations | 2 — TLS Protocol | 8–11 | 4 | ⬜ NOT STARTED |
| 1 — Foundations | 3 — SSL Tools, Keystore Types & Formats | 12–21 | 10 | ⬜ NOT STARTED |
| 1 — Foundations | 4 — Creating & Managing Certificates | 22–39 | 18 | ⬜ NOT STARTED |
| 1 — Foundations | 5 — mTLS & Linux Diagnostics | 40–45 | 6 | ⬜ NOT STARTED |
| 2 — WebSphere SSL | 6 — Architecture & Config Model | 46–53 | 8 | ⬜ NOT STARTED |
| 2 — WebSphere SSL | 7 — Certificates in WAS | 54–57 | 4 | ⬜ NOT STARTED |
| 2 — WebSphere SSL | 8 — Internal WAS SSL | 58–61 | 4 | ⬜ NOT STARTED |
| 2 — WebSphere SSL | 9 — Browser → IHS → Plugin → WAS | 62–68 | 7 | ⬜ NOT STARTED |
| 2 — WebSphere SSL | 10 — Backend SSL | 69–76 | 8 | ⬜ NOT STARTED |
| 3 — PKI & Crypto | 11 — PKI & Advanced Crypto | 77–82 | 6 | ⬜ NOT STARTED |
| 4 — Troubleshooting | 12 — Troubleshooting Mastery | 83–94 | 12 | ⬜ NOT STARTED |
| 5 — Operations | 13 — Operations & Hardening | 95–99 | 5 | ⬜ NOT STARTED |
| 6 — Capstone | 14 — Architecture & Capstone | 100–102 | 3 | ⬜ NOT STARTED |
| — | Interview Mastery Pack | 80 items | — | ⬜ NOT STARTED |

**Total parts:** 6 · **Total modules:** 14 · **Total lessons:** 102 · **Total labs:** 102 · **Completed:** 0 · **Remaining:** 102
**Current lesson:** ______ *(update as you go)*

---