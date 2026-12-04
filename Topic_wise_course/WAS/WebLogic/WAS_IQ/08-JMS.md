# MODULE 8 PROMPT – TRANSACTIONS, JMS, SIBUS AND IBM MQ

**Training days:** Day 37 to Day 40

Teach me WebSphere transaction and messaging administration from a senior middleware administrator's perspective.

## Module objective
Prepare me to understand transaction boundaries and recovery, administer messaging resources and troubleshoot WebSphere-to-MQ integrations.

## Day-wise syllabus

### Day 37 – WebSphere Transaction Management
- Transaction fundamentals.
- ACID.
- Begin, commit and rollback.
- Container-managed and bean-managed transaction concepts.
- WebSphere transaction service.
- Transaction timeout.
- Transaction logs.
- Transaction boundaries.

### Day 38 – Transaction Recovery
- Transaction recovery.
- In-doubt transactions.
- Transaction logs.
- XA resource recovery.
- JVM failure during transaction.
- Database failure during commit.
- Recovery after restart.
- Banking transaction consistency.

### Day 39 – IBM MQ Architecture
- Queue Manager.
- Local and remote queues.
- Transmission queue.
- Dead Letter Queue.
- Channels.
- Listeners.
- Persistent and non-persistent messages.
- Message flow.
- Queue depth.
- MQ connectivity.

### Day 40 – JMS, SIBus and WebSphere Messaging
JMS:
- JMS provider.
- Connection Factory.
- Queue and Topic.
- Activation Specification.
- Message-Driven Bean (MDB).
- JMS troubleshooting.

SIBus:
- Service Integration Bus.
- Bus member.
- Destinations.
- Messaging engines.
- Queue and topic destinations.
- SIBus monitoring and troubleshooting.

IBM MQ integration:
- WAS-to-MQ connectivity.
- MQ client connection concepts.
- MQ channels.
- JMS resources using IBM MQ.
- Stuck messages and DLQ.

Additional administration:
- Work Managers.
- Dynamic Cache.
- Cache invalidation and stale data.

## Practical labs
- Inspect transaction service configuration.
- Examine transaction logs.
- Explore transaction timeout settings.
- Inspect MQ queue managers and queues.
- Inspect channels and listeners.
- Inspect JMS resources.
- Inspect SIBus configuration.
- Monitor queue depth.
- Investigate a controlled messaging failure.

## Production incidents
- Fund transfer times out.
- Transaction becomes in-doubt.
- MQ unavailable.
- Queue depth increases.
- Channel stops.
- JMS resource fails.
- Consumer stops processing.
- Message goes to DLQ.
- Work Manager saturation.
- Stale cached banking information.

## Critical concepts
Explain the difference between:
- Message delivery and business transaction completion.
- Persistent MQ messages and completed business processing.
- Session replication and transaction recovery.
- SIBus and IBM MQ.

Do not treat SIBus and IBM MQ as the same technology.

## Senior interview preparation
Prepare at least 45 detailed questions.

Include:
- Explain XA recovery.
- Explain an in-doubt transaction.
- Explain MQ message flow.
- Explain SIBus architecture.
- Explain JMS connection factories and activation specifications.
- Troubleshoot stuck messages.
- Explain persistent versus non-persistent messages.

Start only when I say: **Start Day 37 – WebSphere Transaction Management.**