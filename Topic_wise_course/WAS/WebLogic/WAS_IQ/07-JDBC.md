# MODULE 7 PROMPT – JDBC AND DATABASE CONNECTIVITY

**Training days:** Day 32 to Day 36

Teach me JDBC and database connectivity strictly from the WebSphere middleware administrator's perspective.

## Module objective
Prepare me to configure JDBC providers and DataSources, manage authentication, size connection pools and troubleshoot database connectivity and transaction problems.

## Day-wise syllabus

### Day 32 – JDBC Architecture and Drivers
- JDBC fundamentals.
- JDBC driver types.
- JDBC Provider.
- PostgreSQL driver.
- Oracle driver concepts.
- Driver classpath.
- Driver compatibility.
- Provider scope.

### Day 33 – DataSource, JNDI and J2C Alias
- JDBC Provider versus DataSource.
- JNDI.
- Resource references.
- J2C authentication alias.
- Container-managed authentication.
- Component-managed authentication.
- DataSource scope.
- Connection testing.

### Day 34 – Connection Pool Architecture
- Physical and logical connections.
- Connection pooling.
- Minimum and maximum connections.
- Connection timeout.
- Reap time.
- Unused timeout.
- Aged timeout.
- Purge policy.
- Statement cache.
- Connection pool sizing.

### Day 35 – JDBC Troubleshooting
- ConnectionWaitTimeoutException.
- Pool exhaustion.
- Connection leaks.
- Stale connections.
- Database outage.
- Slow SQL.
- Database connection limits.
- Authentication failures.
- Driver errors.
- JNDI lookup failures.
- Pool monitoring.

### Day 36 – XA and Non-XA
- XA and Non-XA.
- Local and global transactions.
- Two-phase commit.
- Transaction coordinator.
- Resource recovery.
- In-doubt transactions.
- Database and driver compatibility.

## Practical labs
- Install PostgreSQL JDBC driver.
- Configure JDBC Provider.
- Create DataSource.
- Configure J2C alias.
- Test the DataSource.
- Inspect connection pool settings.
- Monitor connection usage.
- Simulate controlled pool exhaustion.
- Simulate database connectivity failure.
- Study XA configuration.

## Production incidents
- ConnectionWaitTimeoutException.
- No pooled connection available.
- Connection leak.
- Stale connection.
- PostgreSQL unavailable.
- Incorrect password or expired credentials.
- JDBC driver mismatch.
- JNDI lookup failure.
- Database connection limit reached.

## Important teaching requirements
Explain every pool setting:
- Why it exists.
- What happens if it is too low.
- What happens if it is too high.
- How to select a safe value.
- What monitoring evidence is required.

Never advise blindly increasing maximum pool size.

## Senior interview preparation
Prepare at least 50 detailed questions.

Include:
- JDBC Provider versus DataSource.
- JNDI lookup.
- J2C alias.
- Connection pool exhaustion.
- Connection timeout.
- Purge policy.
- XA recovery.
- PostgreSQL JDBC driver troubleshooting.

Start only when I say: **Start Day 32 – JDBC Architecture and Drivers.**