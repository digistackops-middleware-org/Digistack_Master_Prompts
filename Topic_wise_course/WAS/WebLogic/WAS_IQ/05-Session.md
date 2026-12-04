# MODULE 5 PROMPT – WEBSPHERE SESSION MANAGEMENT

**Training days:** Day 22 to Day 25

Teach me session management from the perspective of a WebSphere middleware administrator.

## Module objective
Prepare me to understand, configure and troubleshoot HTTP sessions, session affinity, memory-to-memory replication and database-backed persistence.

## Day-wise syllabus

### Day 22 – HTTP Session Fundamentals
- HTTP statelessness.
- HTTP session.
- JSESSIONID.
- Cookies.
- URL rewriting.
- Session creation and lifecycle.
- Session timeout.
- Session invalidation.
- Session security and fixation.

### Day 23 – Session Affinity and Sticky Sessions
- Why session affinity is required.
- Sticky sessions.
- IHS Plug-in routing.
- Clone IDs.
- Cookie behavior.
- JVM-local session storage.
- Affinity configuration.
- What happens when a JVM fails?

### Day 24 – Memory-to-Memory Replication
- Why session replication is needed.
- Primary and backup session copies.
- Replication domains.
- Replication granularity.
- Serialization.
- Cluster integration.
- Replication overhead.
- Replication failure troubleshooting.

### Day 25 – Database Session Persistence
- Database-backed session persistence.
- Memory-to-memory versus database persistence.
- Session timeout tuning.
- Session size.
- Serialization failures.
- Performance impact.
- Security and failover limitations.

## Practical labs
- Deploy a session-enabled application.
- Inspect JSESSIONID.
- Change and validate session timeout.
- Test session affinity through IHS.
- Configure memory-to-memory replication if lab resources permit.
- Stop one JVM and test session continuity.
- Study database-backed session persistence.

## Production incidents
- Customer is logged out unexpectedly.
- Session lost after JVM failure.
- Session replication failure.
- Session serialization error.
- Very large HTTP sessions.
- Session timeout problems.
- Login works on one JVM but not another.

## Critical concepts
- Affinity is not replication.
- Session replication is not database transaction replication.
- A surviving HTTP session does not guarantee an interrupted fund transfer is safely completed.
- Explain the difference between HTTP session recovery and transaction recovery.

## Senior interview preparation
Prepare at least 40 detailed questions.

Include:
- Explain JSESSIONID.
- Explain session affinity.
- Explain memory-to-memory replication.
- Explain database persistence.
- What happens when the primary JVM fails?
- How do you investigate unexpected customer logout?
- How do you reduce replication overhead?

Do not repeat IHS Plug-in architecture in depth. Use it only to explain affinity and request routing.

Start only when I say: **Start Day 22 – HTTP Session Fundamentals.**