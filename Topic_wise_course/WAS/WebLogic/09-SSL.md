# SSL/TLS and IBM WebSphere SSL Administration – Master Course

**Course Level:** Absolute Beginner to Enterprise SSL/TLS Expert  
**Target Role:** Senior IBM WebSphere SSL / Middleware Administrator  
**Total Lessons:** 75  
**Total Practical Labs:** 75  
**Enterprise Capstone Projects:** 1  
**Current Progress:** Lessons 1–20 Completed  
**Next Lesson:** Lesson 21 – Keystore vs Truststore

---

# 1. Course Objectives

By completing this course, you will learn to:

- Understand SSL/TLS fundamentals and cryptography.
- Generate, import, export and manage digital certificates.
- Work with keystores and truststores.
- Configure SSL in IBM WebSphere Application Server ND.
- Configure HTTPS in IBM HTTP Server (IHS).
- Configure IHS-to-WebSphere plugin SSL.
- Configure SSL for PostgreSQL and IBM MQ connections.
- Troubleshoot enterprise SSL/TLS failures.
- Perform certificate renewal and zero-downtime changes.
- Conduct enterprise SSL security audits.

# 2. Practical Lab Environment

The practical exercises will use the DigiStack Bank enterprise environment.

| VM | Software / Purpose |
|---|---|
| VM1 | IBM WebSphere ND 9.0.5.28 – DMGR and custom profile |
| VM2 | PostgreSQL 16 – Database server |
| VM3 | IBM HTTP Server 9.0.5.28 – Web front end |
| Additional environment | IBM MQ for messaging and TLS exercises |

**Virtualization:** VMware Workstation  
**Operating System:** RHEL / Rocky Linux  
**Application:** DigiStack Bank simulated banking application

# 3. PART 1 – SSL/TLS Fundamentals

## LEVEL 1 – SSL Basics (Lessons 1–10)

**Status: COMPLETED – 10/10**

| Lesson | Topic | Practical Lab |
|---|---|---|
| 1 | What is SSL? Why do we need SSL? | Lab 1: Understand HTTP and HTTPS using curl |
| 2 | HTTP vs HTTPS | Lab 2: Compare HTTP and HTTPS traffic |
| 3 | Encryption: Plaintext vs Ciphertext | Lab 3: Encrypt and decrypt sample text |
| 4 | Symmetric Encryption | Lab 4: Encrypt files using AES |
| 5 | Asymmetric Encryption | Lab 5: Generate RSA public/private keys |
| 6 | Public Key vs Private Key | Lab 6: Verify public and private key relationship |
| 7 | Hashing and Digital Signatures | Lab 7: Generate SHA-256 hash and digital signature |
| 8 | What is a Digital Certificate? | Lab 8: Inspect a real digital certificate |
| 9 | Certificate Authority (CA) | Lab 9: Create a test Certificate Authority |
| 10 | Root CA vs Intermediate CA | Lab 10: Build a root and intermediate CA hierarchy |

## LEVEL 2 – SSL Intermediate and Advanced (Lessons 11–20)

**Status: COMPLETED – 10/10**

| Lesson | Topic | Practical Lab |
|---|---|---|
| 11 | Certificate Chain – Deep Dive | Lab 11: Inspect and verify a certificate chain |
| 12 | Self-signed vs CA-signed Certificate | Lab 12: Compare self-signed and CA-signed certificates |
| 13 | What is CSR? | Lab 13: Generate a Certificate Signing Request |
| 14 | Generate CSR – Practical Deep Dive | Lab 14: Generate CSR with multiple SAN entries |
| 15 | SAN vs CN – Hostname Verification | Lab 15: Test hostname verification |
| 16 | Certificate Expiry and Validity | Lab 16: Create and inspect an expiring certificate |
| 17 | SSL/TLS Handshake – Step by Step | Lab 17: Capture and inspect TLS handshake messages |
| 18 | TLS Versions – TLS 1.0, 1.1, 1.2, 1.3 | Lab 18: Test supported TLS versions |
| 19 | Cipher Suites and Cipher Algorithms | Lab 19: Inspect and test cipher suites |
| 20 | Symmetric Key Exchange and Session Keys | Lab 20: Compare TLS 1.2 and TLS 1.3 key establishment |

## LEVEL 3 – SSL Expert (Lessons 21–30)

**Status: UPCOMING – 0/10**

| Lesson | Topic | Practical Lab |
|---|---|---|
| 21 | Keystore vs Truststore | Lab 21: Create a keystore and truststore |
| 22 | JKS, JCEKS and PKCS12 | Lab 22: Create and compare JKS, JCEKS and PKCS12 stores |
| 23 | PEM, CRT, CER, KEY, P12 and PFX formats | Lab 23: Convert between certificate and key formats |
| 24 | OpenSSL Installation and Commands | Lab 24: Install OpenSSL and practise essential commands |
| 25 | Certificate Creation using OpenSSL | Lab 25: Create a DigiStack Bank server certificate |
| 26 | Certificate Import and Export | Lab 26: Import and export certificates |
| 27 | Mutual TLS (mTLS) | Lab 27: Configure mutual TLS between two test endpoints |
| 28 | SSL Inspection using OpenSSL s_client | Lab 28: Inspect a live TLS connection using openssl s_client |
| 29 | SSL Troubleshooting in Linux | Lab 29: Simulate and troubleshoot common SSL failures |
| 30 | Advanced TLS Security and Hardening | Lab 30: Harden TLS protocols and cipher configuration |

---

# 4. PART 2 – IBM WebSphere SSL Administration

## LEVEL 1 – WebSphere SSL Basics (Lessons 31–40)

**Status: UPCOMING – 0/10**

| Lesson | Topic | Practical Lab |
|---|---|---|
| 31 | Introduction to WebSphere SSL Architecture | Lab 31: Draw and understand WebSphere SSL architecture |
| 32 | How WebSphere Uses SSL | Lab 32: Identify SSL connections in WebSphere |
| 33 | WebSphere Keystore and Truststore | Lab 33: Explore WebSphere keystores and truststores |
| 34 | Cell, Node and Server SSL Configuration | Lab 34: Compare cell, node and server SSL settings |
| 35 | DefaultKeyStore and DefaultTrustStore | Lab 35: Inspect default WebSphere stores |
| 36 | WebSphere Admin Console – SSL Configuration | Lab 36: Explore SSL settings in the Admin Console |
| 37 | Creating a New Keystore | Lab 37: Create a new WebSphere keystore |
| 38 | Creating a Personal Certificate | Lab 38: Create a personal certificate |
| 39 | Creating a Signer Certificate | Lab 39: Create and import a signer certificate |
| 40 | Importing and Exporting Certificates | Lab 40: Export and import WebSphere certificates |

## LEVEL 2 – WebSphere SSL Configuration (Lessons 41–50)

**Status: UPCOMING – 0/10**

| Lesson | Topic | Practical Lab |
|---|---|---|
| 41 | WebSphere SSL Configurations | Lab 41: Explore WebSphere SSL configurations |
| 42 | SSL Repertoire and SSL Configuration Mapping | Lab 42: Configure and verify SSL repertoire mappings |
| 43 | Key Managers and Trust Managers | Lab 43: Inspect key managers and trust managers |
| 44 | Inbound vs Outbound SSL | Lab 44: Test inbound and outbound SSL connections |
| 45 | DMGR and Node Agent SSL Communication | Lab 45: Inspect DMGR-to-Node Agent SSL communication |
| 46 | Application Server SSL Configuration | Lab 46: Configure application-server SSL |
| 47 | WebSphere SSL and Application Deployment | Lab 47: Deploy and test an application using HTTPS |
| 48 | IHS and WebSphere Plugin SSL | Lab 48: Configure IHS-to-WebSphere plugin SSL |
| 49 | Browser to IHS HTTPS Configuration | Lab 49: Configure browser-to-IHS HTTPS |
| 50 | IHS to WebSphere HTTPS Configuration | Lab 50: Configure IHS-to-WebSphere HTTPS |

## LEVEL 3 – WebSphere SSL Production Expert (Lessons 51–60)

**Status: UPCOMING – 0/10**

| Lesson | Topic | Practical Lab |
|---|---|---|
| 51 | WebSphere to Oracle Database SSL | Lab 51: Understand and configure Oracle JDBC SSL (Oracle environment optional) |
| 52 | WebSphere to PostgreSQL SSL | Lab 52: Configure PostgreSQL SSL for DigiStack Bank |
| 53 | WebSphere to IBM MQ SSL | Lab 53: Configure IBM MQ TLS connections |
| 54 | WebSphere to External API SSL | Lab 54: Configure trust for an external HTTPS API |
| 55 | Mutual SSL Authentication in WebSphere | Lab 55: Configure mutual SSL authentication |
| 56 | SSL Certificate Renewal and Replacement | Lab 56: Renew and replace a WebSphere certificate |
| 57 | SSL Certificate Expiration Monitoring | Lab 57: Build certificate-expiry monitoring |
| 58 | WebSphere SSL Synchronization and Troubleshooting | Lab 58: Simulate SSL synchronization failures |
| 59 | Production SSL Failures and Real-time Scenarios | Lab 59: Troubleshoot production-style SSL incidents |
| 60 | End-to-End DigiStack Bank SSL Implementation | Lab 60: Implement SSL across the DigiStack environment |

---

# 5. PART 3 – Enterprise SSL Security Expert

## LEVEL 1 – Enterprise PKI and Advanced Cryptography (Lessons 61–69)

**Status: UPCOMING – 0/9**

| Lesson | Topic | Practical Lab |
|---|---|---|
| 61 | PKI Architecture – Public Key Infrastructure | Lab 61: Build DigiStack Bank PKI architecture |
| 62 | RSA, ECC, DH and ECDHE Algorithms | Lab 62: Compare RSA, ECC, DH and ECDHE |
| 63 | Perfect Forward Secrecy (PFS) | Lab 63: Demonstrate Perfect Forward Secrecy |
| 64 | Certificate Key Usage and Extended Key Usage | Lab 64: Inspect Key Usage and EKU |
| 65 | Wildcard Certificates and SAN Certificates | Lab 65: Generate wildcard and multi-SAN certificates |
| 66 | SNI – Server Name Indication | Lab 66: Configure and test SNI |
| 67 | TLS 1.2 vs TLS 1.3 Internal Working | Lab 67: Compare TLS 1.2 and TLS 1.3 handshakes |
| 68 | CRL, OCSP and Certificate Revocation | Lab 68: Simulate certificate revocation checking |
| 69 | Certificate Trust Validation and Hostname Verification | Lab 69: Troubleshoot trust and hostname verification failures |

## LEVEL 2 – Java, IBM GSKit and Advanced Troubleshooting (Lessons 70–73)

**Status: UPCOMING – 0/4**

| Lesson | Topic | Practical Lab |
|---|---|---|
| 70 | Java JVM SSL and JSSE Architecture | Lab 70: Enable and analyse Java JSSE SSL debugging |
| 71 | IBM GSKit and IHS Key Database (KDB) | Lab 71: Inspect IHS KDB, stash and certificates |
| 72 | WebSphere SSL Debugging and Trace Analysis | Lab 72: Enable and analyse WebSphere SSL traces |
| 73 | SSL Ports, Firewall and Network Troubleshooting | Lab 73: Troubleshoot SSL ports and firewall connectivity |

## LEVEL 3 – Enterprise SSL Lifecycle and Compliance (Lessons 74–75)

**Status: UPCOMING – 0/2**

| Lesson | Topic | Practical Lab |
|---|---|---|
| 74 | Certificate Renewal and Zero-Downtime Planning | Lab 74: Perform a zero-downtime certificate renewal simulation |
| 75 | Enterprise SSL Audit and Security Compliance | Lab 75: Perform an enterprise SSL security audit |

---

# 6. FINAL ENTERPRISE CAPSTONE PROJECT

## Project: DigiStack Bank – Enterprise SSL/TLS Security Implementation

### Project Objective

Secure the complete DigiStack Bank infrastructure using enterprise SSL/TLS practices, similar to a real banking production environment.

### 6.1 Target Architecture

```text
                  Banking Customer
                         |
                         | HTTPS
                         |
                    Web Browser
                         |
                         v
                IBM HTTP Server (IHS)
                  SSL Certificate
                    KDB / GSKit
                         |
                         | HTTPS
                         v
                WebSphere ND Cluster
                  WebSphere SSL
                         |
             +-----------+-----------+
             |           |           |
             v           v           v
           DMGR       Node Agent   Application
                                     Server
                                        |
                  +---------------------+------------------+
                  |                     |                  |
                  v                     v                  v
             PostgreSQL              IBM MQ           External API
                TLS                   TLS                 TLS
```

**Important:** Each independent TLS connection has its own handshake and traffic keys.

### 6.2 Capstone Implementation Phases

| Phase | Implementation | Lessons |
|---|---|---|
| 1 | SSL/TLS fundamentals | 1–20 |
| 2 | Keystore, truststore and certificate management | 21–30 |
| 3 | WebSphere SSL architecture | 31–40 |
| 4 | WebSphere SSL configuration | 41–47 |
| 5 | IHS and WebSphere plugin SSL | 48–50 |
| 6 | Database, MQ and external API SSL | 51–55 |
| 7 | Certificate lifecycle and production operations | 56–60 |
| 8 | PKI and advanced TLS security | 61–69 |
| 9 | Java, GSKit and SSL troubleshooting | 70–73 |
| 10 | Zero-downtime renewal and enterprise audit | 74–75 |

### 6.3 Final Project Deliverables

1. SSL/TLS architecture diagram.
2. Enterprise PKI architecture document.
3. Certificate inventory with expiry dates.
4. Keystore and truststore inventory.
5. IHS KDB and stash file documentation.
6. WebSphere SSL configuration document.
7. DMGR and Node Agent SSL communication runbook.
8. Browser-to-IHS HTTPS configuration runbook.
9. IHS-to-WebSphere HTTPS configuration runbook.
10. PostgreSQL and IBM MQ SSL runbooks.
11. Certificate renewal and rollback procedure.
12. SSL monitoring and expiry report.
13. Production SSL troubleshooting handbook covering at least 15 incidents.
14. Final SSL security audit report.

### 6.4 Production Scenarios

You must be able to troubleshoot these scenarios independently:

- Expired SSL certificate.
- Certificate not trusted.
- Missing intermediate certificate.
- Hostname mismatch.
- SSL handshake failure.
- Unsupported TLS version.
- No common cipher suite.
- Incorrect keystore password.
- Incorrect truststore configuration.
- IHS KDB or stash file problem.
- IHS-to-WebSphere SSL failure.
- DMGR and Node Agent SSL communication failure.
- PostgreSQL SSL connection failure.
- IBM MQ TLS connection failure.
- Certificate renewal causing application downtime.

---

# 7. Standard Teaching Format for Every Lesson

Every lesson will follow this structure:

1. Lesson objective – What you will learn.
2. Basic explanation – Simple English from zero.
3. Technical terms – Explain every important term.
4. Architecture diagram – Understand how components communicate.
5. DigiStack Bank example – Relate the concept to banking.
6. Practical lab – Step-by-step implementation.
7. Exact commands – Linux, OpenSSL, Java or WebSphere commands.
8. Expected output – Understand what success looks like.
9. Verification – Confirm that the configuration works.
10. Troubleshooting – Learn how to identify and fix failures.
11. Production scenario – Understand how banks use the technology.
12. Senior-level interview questions and answers.
13. Quiz and explanations.
14. Quick revision and next lesson preview.

# 8. Course Progress Tracker

| Part / Level | Lessons | Status |
|---|---:|---|
| Part 1 – Level 1 | 1–10 | COMPLETED |
| Part 1 – Level 2 | 11–20 | COMPLETED |
| Part 1 – Level 3 | 21–30 | NOT STARTED |
| Part 2 – Level 1 | 31–40 | NOT STARTED |
| Part 2 – Level 2 | 41–50 | NOT STARTED |
| Part 2 – Level 3 | 51–60 | NOT STARTED |
| Part 3 – Level 1 | 61–69 | NOT STARTED |
| Part 3 – Level 2 | 70–73 | NOT STARTED |
| Part 3 – Level 3 | 74–75 | NOT STARTED |

**Total Lessons:** 75  
**Total Lesson-Aligned Practical Labs:** 75  
**Completed Lessons:** 20  
**Remaining Lessons:** 55  
**Next Lesson:** Lesson 21 – Keystore vs Truststore  
**Next Lab:** Lab 21 – Create a Keystore and Truststore using OpenSSL and Java keytool.

---

# 9. Important Course Rules

1. Preserve the original 75-lesson syllabus and lesson order.
2. Teach only one lesson at a time.
3. Do not repeat completed lessons unless requested.
4. Do not skip or merge lessons.
5. Explain everything in simple, beginner-friendly English.
6. Use DigiStack Bank examples throughout the course.
7. Include practical labs with exact commands and verification.
8. Include production troubleshooting and senior-level interview preparation.
9. Do not mark a lesson or quiz completed until it has actually been completed.
10. Update this progress tracker as lessons are completed.

