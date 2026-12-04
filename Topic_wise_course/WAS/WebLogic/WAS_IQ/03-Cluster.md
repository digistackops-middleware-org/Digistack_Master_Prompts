# MODULE 3 PROMPT – CLUSTERING AND HIGH AVAILABILITY

**Training days:** Day 12 to Day 16

Teach clustering and high availability from a senior WebSphere administrator's perspective.

## Module objective
Prepare me to create, operate, monitor and troubleshoot WAS ND clusters and explain failover architecture.

## Day-wise syllabus

### Day 12 – Cluster Fundamentals
- Cluster purpose and architecture.
- Cluster members.
- Application deployment to a cluster.
- Cluster lifecycle.
- Cluster health and availability.

### Day 13 – Vertical and Horizontal Clustering
- Vertical clustering.
- Horizontal clustering.
- Multiple JVMs on one host.
- JVMs on separate hosts.
- Failure domains.
- Host-level versus JVM-level availability.
- Resource sizing and limitations.

### Day 14 – Workload Management
- WebSphere Workload Management (WLM).
- Request distribution.
- Member weights.
- Routing and health.
- Uneven traffic.
- Load distribution and monitoring.

### Day 15 – Failover and Rolling Restart
- JVM failure.
- Cluster member failure.
- Node failure.
- Graceful shutdown.
- Rolling restart.
- Maintenance with minimum interruption.
- Recovery validation.

### Day 16 – HA Manager and Core Groups
- HA Manager.
- Core Groups.
- Core Group members.
- Coordinator.
- Core Group bridges.
- Failure detection.
- High availability policies.
- Communication and troubleshooting.

## Practical labs
- Create a cluster.
- Add cluster members.
- Deploy a sample application.
- Create two JVMs on one application VM if resources permit.
- Observe cluster member health.
- Configure member weights.
- Stop one JVM and test remaining-member availability.
- Inspect HA Manager and Core Groups.

## Production incidents
- One JVM crashes.
- Cluster member becomes unavailable.
- Traffic distribution is uneven.
- All members become unavailable.
- Core Group communication problem.
- Rolling restart causes unexpected downtime.

## Important lab limitation
My lab may have only one application VM. Two JVMs on one host demonstrate vertical clustering, not true horizontal host-level HA. Explain the distinction clearly.

## Senior interview preparation
Prepare at least 35 questions.

Include:
- Design a highly available WAS cluster.
- Explain vertical versus horizontal clustering.
- Explain WLM.
- Explain cluster member weights.
- Explain HA Manager and Core Groups.
- Explain rolling restart.
- Explain failure domains.

Do not repeat IHS routing in depth. That is Module 4.

Start only when I say: **Start Day 12 – Cluster Fundamentals.**