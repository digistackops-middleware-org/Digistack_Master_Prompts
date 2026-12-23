Version 13 — Reports & JVM Heap Tuning
Version Overview

Objective: Generate a large Transaction Report to stress the JVM heap; tune and prove improvement via PMI/GC monitoring. Business Scope: One Transaction Report — multi-thousand synthetic rows, PDF/CSV dump. No Daily/Customer/Audit/Login variants. WebSphere Focus: JVM Heap Management, Heap Sizing, Large Report Generation, Thread Pool Tuning, Performance Monitoring, GC, Memory Analysis. Expected Outcome: Report generates without OOM on a large synthetic dataset; JVM heap tuned and improvement verified via PMI/GC logs before/after. Prerequisites: P01 v12 signed off. Note: v14.5 (wsadmin Jython Toolkit & Troubleshooting) follows; P01 consolidation is triggered after v14.5 sign-off.

Capacity Engineering Drill (runs alongside the sprints below)

Beyond the single-report OOM fix, this version also runs a structured capacity exercise against the whole v13 stack: a JMeter test plan ramped 50 → 200 → 500 concurrent users against the Report endpoint and existing Deposit/Withdraw paths, with baseline throughput/p95 latency/error rate captured at each step and nmon/GC logs/PMI counters watched live. A tuning cycle changes one lever at a time with a re-test after each (heap size, GC policy, WebContainer thread pool, DS pool size). A breaking point is found deliberately, with a heap dump/thread dump captured mid-failure and analyzed to confirm what broke first (CPU, heap, or connection pool). A one-page capacity report is produced: baseline vs tuned numbers, resource usage at target load, headroom remaining, and the specific scale-out trigger. A short standup rehearsal (3-minute spoken summary, plus prepared answers to "prove we need 4 more vCPUs" and "what breaks first") is the artifact this drill produces — not the tuning itself.

Sprint 1

Goal: Generate synthetic transaction data at scale. App Dev: DB — bulk-insert multi-thousand synthetic transaction rows. Acceptance Criteria: Multi-thousand rows confirmed present, documented row count/rationale.

Sprint 2

Goal: Build the Transaction Report generator (unoptimized first pass). Business Features: Transaction Report (PDF/CSV dump). App Dev: UI — "Generate Report" button. Backend — ReportService (naive, loads all rows into memory). Acceptance Criteria: Report generates on a small dataset.

Sprint 3

Goal: Run the report against the full dataset; capture OOM/heap-pressure behavior. WebSphere Admin: Run at default heap settings; capture GC logs and PMI metrics (deliberately allowing OOM as the baseline). Acceptance Criteria: Heap pressure/OOM clearly captured — the "before" evidence.

Sprint 4

Goal: Tune JVM heap sizing per CAP01 §2.1's lab-adjusted table. WebSphere Admin: Apply CAP01 §2.1's lab-adjusted values (Xms=Xmx, fixed heap): Node1/App member (combined DMgr+Node1 VM) = 1 GB within its 3 GB VM; Node2/App member = 1.25 GB within its 2 GB VM. Re-run report, capture GC/PMI logs again. Acceptance Criteria: Report completes with no OOM; GC behavior measurably improved vs. Sprint 3 baseline.

Sprint 5

Goal: Package/deploy digistack-bank-v13.ear; tune thread pools for report load. WebSphere Admin: Deploy v13; review Web Container thread pool sizing under report load, adjust if needed. Acceptance Criteria: Report generation no longer degrades concurrent Login/Deposit/Withdraw responsiveness.

Sprint 6

Goal: Write and execute test cases for Version 13. Learning Objective: Test Case discipline (TCS01/TCS02). Deliverables: TestCases-v13.md (including TP01 Pipeline Results section). WebSphere Admin: Execute TP01_Test_Pipeline.md stages 1–5 (DEV → SIT → UAT → PRE-PROD → PROD) and record every stage in the "TP01 Pipeline Results — v13" table. Acceptance Criteria: All Critical/High test cases pass per TCS01 §2.7; all TP01 pipeline stages Pass (Critical/High) per TP01 R3. Enterprise Outcome: Version 13 test coverage complete.

Sprint 7

Goal: Sign off Version 13. Learning Objective: SetupDoc discipline (SDD01). WebSphere Admin: Capture backupConfig baseline; final smoke test. Deliverables: SetupDoc-v13.md. Acceptance Criteria: SetupDoc complete and followed start to finish; backupConfig captured; smoke test passes. Enterprise Outcome: Version 13 signed off.

Sprint 8

Goal: Fault Injection + Incident Simulation for Version 13. Learning Objective: Real fault diagnosis against a live broken environment (PIS01/FIS01). WebSphere Admin: Phase 1 — inject a realistic fault tied to this version's topic. Phase 2 — incident ticket raised from real symptoms. Phase 3 — investigate live, perform RCA, restore environment. Deliverables: FaultDrill-v13.md. Acceptance Criteria: Fault injected, incident raised, RCA completed, environment restored to known-good state. Enterprise Outcome: Version 13 fault drill complete. Non-gating — does not block sign-off.

Version 13 Deliverables: digistack-bank-v13.ear, SetupDoc-v13.md, TestCases-v13.md, FaultDrill-v13.md, tuned JVM heap/thread pool config, one-page capacity report + standup rehearsal notes (capacity drill).
Exit Criteria (target, not yet verified): Multi-thousand-row Transaction Report generates successfully; baseline heap pressure/OOM captured; JVM Xms/Xmx tuning applied; GC/PMI comparison shows improvement; Web Container thread-pool behavior under report load validated; capacity drill breaking point found and explained; Smoke passed; Fault drill complete (Sprint 8, non-gating).
Lessons Learned: Reproducing a real performance problem before tuning validates the fix against evidence, not a guess.
Technical Debt: None.