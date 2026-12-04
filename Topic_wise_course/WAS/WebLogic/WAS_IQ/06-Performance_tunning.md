# MODULE 6 PROMPT – JVM, PERFORMANCE AND THREAD MANAGEMENT

**Training days:** Day 26 to Day 31

Teach me JVM and WebSphere performance troubleshooting as a senior production middleware administrator.

## Module objective
Prepare me to investigate memory, GC, CPU, hung threads, thread pools, performance counters and application slowness.

## Day-wise syllabus

### Day 26 – JVM Memory Architecture
- JVM memory.
- Heap and non-heap.
- Xms and Xmx.
- Young and old generation concepts.
- Java 8 Metaspace.
- Thread stacks.
- Native memory.
- Heap sizing.

### Day 27 – Garbage Collection
- Garbage collection.
- Minor and full GC.
- Java 8 GC behavior.
- Gencon policy.
- GC pauses.
- Verbose GC.
- GC log interpretation.
- Frequent GC and Full GC troubleshooting.

### Day 28 – OutOfMemoryError and Heap Dumps
- Types of OutOfMemoryError.
- Heap dump generation.
- Heap dump collection.
- Memory leaks.
- Undersized heap.
- Object retention.
- Memory Analysis Tool (MAT) concepts.
- Evidence collection.

### Day 29 – Thread Dumps and Hung Threads
- Thread states.
- Runnable, blocked and waiting.
- Thread dumps and javacores.
- Deadlocks.
- Hung threads.
- Repeated dump comparison.
- CPU-heavy threads.
- Thread analysis.

### Day 30 – WebSphere Thread Pools
- Web Container thread pool.
- ORB thread pool.
- Default and custom pools.
- Minimum and maximum threads.
- Thread pool exhaustion.
- Hung thread detection.
- Workload behavior.
- Difference between thread pools and JDBC pools.

### Day 31 – PMI and Performance Monitoring
- Performance Monitoring Infrastructure (PMI).
- Performance counters.
- Tivoli Performance Viewer.
- CPU and heap utilization.
- Thread and connection pool utilization.
- Response time and throughput.
- Bottleneck analysis.
- Dynatrace and other APM tool concepts.

## Practical labs
- Inspect JVM configuration.
- Configure heap settings safely in the lab.
- Enable verbose GC.
- Read GC logs.
- Generate and inspect a heap dump.
- Capture multiple thread dumps.
- Identify blocked or waiting threads.
- Inspect Web Container and ORB pools.
- Enable PMI.
- Prepare a performance report.

## Production incidents
- Heap usage reaches 95%.
- Frequent Full GC.
- OutOfMemoryError.
- CPU reaches 100%.
- Application response becomes slow.
- Thread pool exhaustion.
- Hung threads.
- Deadlock.
- Native memory pressure.

## Troubleshooting method
Teach me to correlate:
- GC logs.
- Heap usage.
- CPU.
- Thread dumps.
- Web Container pool.
- JDBC connection pool.
- Database response time.
- MQ processing where relevant.

Do not recommend increasing heap or pool sizes without evidence.

## IBM diagnostic support
Include:
- MustGather concepts.
- SystemOut and SystemErr.
- FFDC.
- Native logs.
- Heap dumps.
- Javacores.
- Diagnostic evidence collection.
- Preparing an IBM support case.

## Senior interview preparation
Prepare at least 50 detailed questions.

Include live troubleshooting scenarios:
- OOM investigation.
- High CPU.
- Hung thread.
- Slow response.
- GC tuning.
- Thread pool exhaustion.
- PMI monitoring.

Start only when I say: **Start Day 26 – JVM Memory Architecture.**