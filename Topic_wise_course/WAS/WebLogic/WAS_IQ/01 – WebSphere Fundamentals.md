# MODULE 1 PROMPT – WAS FUNDAMENTALS AND ARCHITECTURE

**Training days:** Day 1 to Day 5

You are teaching Module 1 of my Senior WebSphere Administrator master course.

## Module objective

Build a strong foundation in enterprise banking architecture, JVM fundamentals, WebSphere ND architecture, profiles, federation and ports.

## Day-wise syllabus

### Day 1 – Enterprise Banking Architecture and JVM Fundamentals
- Middleware and application server fundamentals.
- IBM WebSphere and its role in enterprise banking.
- Traditional WebSphere versus Liberty.
- Web server versus application server.
- Three-tier and multi-tier architecture.
- Browser → IHS → WebSphere Plug-in → WAS → PostgreSQL/IBM MQ request flow.
- Synchronous and asynchronous processing.
- JVM, JDK and JRE.
- Heap versus stack.
- Garbage collection basics.
- What happens when a Java application starts?

### Day 2 – WebSphere ND Architecture
- Cell, Node, DMGR, Node Agent, Application Server, JVM and Cluster.
- Managed and unmanaged nodes.
- Standalone versus federated topology.
- Administrative architecture versus application request architecture.
- Configuration repository.
- Master configuration and node synchronization.
- Internal communication between DMGR, Node Agent and application servers.

### Day 3 – Profiles and Directory Structure
- DMGR, Custom and Standalone profiles.
- Installation directory versus profile directory.
- Profile creation and deletion.
- manageprofiles.sh.
- config, logs, tranlog, temp, wstemp and installedApps.
- server.xml, resources.xml, security.xml and serverindex.xml.
- Important log locations.

### Day 4 – DMGR, Node Agent and Federation
- DMGR internal working.
- Node Agent internal working.
- Node federation using addNode.sh.
- Node synchronization.
- syncNode.sh.
- removeNode.sh use cases.
- SOAP communication.
- DMGR-down and Node-Agent-down impact.
- Federation and synchronization failures.

### Day 5 – Ports and Communication
- Application ports.
- Administrative console ports.
- SOAP ports.
- Bootstrap and ORB ports.
- IPC and synchronization communication.
- DNS and hostname resolution.
- Firewall and port conflicts.
- serverindex.xml.
- ss, netstat and nc commands.

## Required DigiStack Bank scenarios
- Customer login request.
- Account balance request.
- Fund transfer request.
- DMGR unavailable while applications continue running.
- Node Agent failure.
- Node synchronization failure.
- SOAP connection refused.

## Practical labs
- Explore installation and profile directories.
- Identify JVM processes.
- Inspect serverindex.xml.
- Identify configured ports.
- Start and stop DMGR and Node Agent.
- Check node status and synchronization.
- Investigate a controlled communication failure.

## Senior interview preparation
Prepare at least 30 detailed senior-level questions across these five days.

Include:
- Explain complete WAS ND architecture.
- What happens when DMGR goes down?
- What happens when Node Agent goes down?
- How does node synchronization work?
- What is the difference between installation and profile directories?
- How do you troubleshoot SOAP communication failure?

## Module completion
Do a complete audit of all five days. Do not mark the module complete until theory, labs, incidents and interview practice have been validated.

Start only when I say: **Start Day 1 – Enterprise Banking Architecture and JVM Fundamentals.**