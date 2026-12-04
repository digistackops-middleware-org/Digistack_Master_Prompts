Module 1 – MQ Basics You Need at Work
Days 1–5 · Foundation
Day 1 – What is IBM MQ and Why WebSphere Applications Use It?
You will learn:
- What IBM MQ is.
- Why banks use MQ.
- What problem MQ solves.
- Why WebSphere applications communicate with MQ.
- How MQ prevents applications from depending on each other being available at the same time.
Lab 1 – Understand the Banking Messaging Architecture

Scenario: DigiStack Bank needs to send a customer transaction to another banking system.

Tasks:
- Identify the WebSphere application.
- Identify the MQ server.
- Understand why the application sends a message to MQ.
- Draw the basic WAS-to-MQ architecture.
- Identify the responsibilities of the WAS admin and MQ admin.
Lab outcome: You can explain to another middleware admin why IBM MQ is used in the application architecture.

Day 2 – Synchronous vs Asynchronous Communication
You will learn:
- What synchronous communication means.
- What asynchronous communication means.
- What happens when another system is unavailable.
- Why MQ is useful for asynchronous communication.
Lab 2 – Banking System Availability Simulation

Scenario: The payment application is running, but the receiving bank's application is temporarily unavailable.

Tasks:
- Draw a synchronous communication flow.
- Draw an asynchronous communication flow.
- Identify where the request waits in each design.
- Explain what happens if the receiving system is unavailable.
- Explain how MQ helps the banking application continue processing.
Lab outcome: You can explain why MQ is used to avoid tightly coupling applications.

Day 3 – MQ Queue, Queue Manager and Message
You will learn:
- What a message is.
- What a queue is.
- What a Queue Manager is.
- How messages are stored and managed at a basic level.
- The difference between a queue and a Queue Manager.
Lab 3 – Identify MQ Components

Scenario: The DigiStack Bank team gives you an architecture document containing:
- Queue Manager
- Application Queue
- Message
- Consumer application
Tasks:
- Identify each component.
- Draw how a message enters a queue.
- Draw how a consumer reads the message.
- Understand which MQ objects the WAS admin needs to know.
Lab outcome: You will understand the core MQ terms commonly used in meetings, incidents and configuration documents.

Day 4 – How a Message Travels from WebSphere to MQ
You will learn:
- How the application creates a message.
- How WebSphere sends it.
- How MQ receives it.
- How the message is stored in a queue.
- How another application consumes it.
Lab 4 – Trace a Banking Transaction

Scenario: A customer transfers ₹10,000.

Tasks:
- Trace the request from the application.
- Identify the JMS layer.
- Identify the MQ connection.
- Identify the destination queue.
- Trace where the message is stored.
- Identify the receiving application.
Lab outcome: You can trace the end-to-end flow of a message without getting confused by MQ terminology.

Day 5 – MQ Architecture from a WebSphere Admin Perspective
You will learn:
- How WAS.
- JMS.
- MQ client.
- Queue Manager.
- MQ queue.
Work together.

Lab 5 – Architecture Review

Scenario: You join DigiStack Bank as a new WebSphere administrator. Your team provides an MQ architecture.

Tasks:
- Identify all components.
- Identify which components belong to WAS.
- Identify which components belong to MQ.
- Identify connectivity dependencies.
- Prepare a simple explanation of the architecture.
Lab outcome: You understand the complete basic architecture.

Module 2 – WebSphere and MQ Connectivity
Days 6–10 · Connectivity
Day 6 – How WebSphere Connects to IBM MQ
You will learn:
- How WebSphere establishes an MQ connection.
- The connection path.
- Why connectivity is required before messaging works.
- What happens when a connection fails.
Lab 6 – Map the WAS-to-MQ Connection

Scenario: WAS is hosted on one VM and MQ on another VM.

Tasks:
- Identify WAS server IP.
- Identify MQ server IP.
- Identify the MQ listener port.
- Draw the connection path.
- Identify which components must be available.
Lab outcome: You can understand the infrastructure requirements for WAS-to-MQ connectivity.

Day 7 – MQ Client, Host, Port, Queue Manager and Channel
You will learn:
- MQ Client.
- Hostname.
- IP address.
- Port.
- Queue Manager name.
- Channel name.
- Why each connection detail matters.
Lab 7 – Verify MQ Connection Details

Scenario: The MQ team gives you connection details for a banking application.

Tasks:
- Identify the MQ hostname.
- Identify the MQ port.
- Identify the Queue Manager.
- Identify the channel.
- Understand where these values are used in WebSphere.
- Create a connection-information checklist.
Lab outcome: You can correctly understand MQ connection information provided by the MQ team.

Day 8 – MQ Client Mode vs Bindings Mode
You will learn:
- Client connection mode.
- Bindings connection mode.
- The difference between network-based communication and local integration.
- Why the mode matters during troubleshooting.
Lab 8 – Identify the Connection Mode

Scenario: You are investigating a WebSphere application that uses IBM MQ.

Tasks:
- Identify the connection mode.
- Understand whether a network connection is expected.
- Determine whether host and port are applicable.
- Identify the configuration you should inspect.
- Compare both modes.
Lab outcome: You can determine which connectivity model your WebSphere application is using.

Day 9 – Troubleshoot WAS-to-MQ Connectivity
You will learn:
- A structured troubleshooting approach.
- How to identify connection failures.
- How to check WebSphere configuration.
- How to gather evidence before involving the MQ team.
Lab 9 – MQ Connection Failure Investigation

Scenario: The banking application reports that it cannot connect to MQ.

Tasks:
- Check the application status.
- Examine SystemOut.log.
- Identify MQ-related error messages.
- Check the WebSphere connection configuration.
- Validate the connection details.
- Prepare an incident report.
Lab outcome: You can begin an MQ connection incident from the WAS side independently.

Day 10 – Firewall, DNS, Connection Refused, Timeout and Connection Failures
You will learn:
- DNS resolution failures.
- Connection refused.
- Connection timeout.
- Firewall blocking.
- MQ listener unavailable.
- Network path problems.
Lab 10 – Network Troubleshooting

Scenario: WAS cannot connect to MQ.

Tasks:
- Verify hostname resolution using nslookup or getent.
- Check connectivity using ping where permitted.
- Test the MQ port using nc or telnet where available.
- Interpret connection refused.
- Interpret connection timeout.
- Determine whether to involve network, WAS or MQ teams.
Lab outcome: You can differentiate common network problems instead of blindly restarting WebSphere.

Module 3 – JMS and WebSphere Configuration
Days 11–15 · Most important configuration module
Day 11 – JMS Explained in Simple English
You will learn:
- What JMS is.
- Why Java applications use JMS.
- The relationship between JMS and IBM MQ.
- Why WebSphere provides JMS resources.
Lab 11 – JMS Message Flow

Scenario: A Java application needs to send a banking notification.

Tasks:
- Identify the application.
- Identify JMS.
- Identify the MQ provider.
- Identify the queue.
- Draw the message flow.
Lab outcome: You understand JMS as the messaging interface used by Java applications.

Day 12 – MQ JMS Connection Factory in WebSphere
You will learn:
- What a Connection Factory is.
- Why applications use it.
- Which properties are important.
- How it connects to MQ.
- Where you find it in WebSphere.
Lab 12 – Connection Factory Configuration Review

Scenario: An application team asks you to verify an MQ Connection Factory.

Tasks:
- Locate the MQ messaging provider.
- Locate the Connection Factory.
- Identify the JNDI name.
- Review connection properties.
- Identify Queue Manager and connection settings.
- Understand the scope of the resource.
Lab outcome: You can inspect an MQ Connection Factory in WebSphere and explain its purpose.

Day 13 – JMS Queue, Destination and JNDI
You will learn:
- What a JMS Destination is.
- What a JMS Queue is.
- What a JNDI name is.
- Why applications look up resources by JNDI.
- How resource mapping works.
Lab 13 – Application Resource Mapping

Scenario: The application team gives you these names:
- jms/PaymentCF
- jms/PaymentQueue
Tasks:
- Identify the Connection Factory.
- Identify the Queue.
- Understand JNDI lookup.
- Map the application to WebSphere resources.
- Identify common mapping mistakes.
Lab outcome: You can troubleshoot missing or incorrect JMS resource references.

Day 14 – WebSphere MQ Resource Configuration in Admin Console
You will learn:
- Where messaging resources are located.
- How to navigate the WebSphere Administrative Console.
- How to identify the IBM MQ messaging provider.
- How Connection Factories are configured.
- How JMS Destinations are configured.
- Scope and configuration synchronization.
Lab 14 – WebSphere Console MQ Resource Inspection

Scenario: You are given an existing WAS environment.

Tasks:
- Navigate to the JMS resources.
- Locate MQ Connection Factories.
- Locate JMS Queue resources.
- Review JNDI names.
- Review scope.
- Review the connection settings.
- Save and synchronize configuration if required by the lab.
Lab outcome: You can navigate and inspect MQ-related WebSphere resources confidently.

Day 15 – How an Application Uses MQ Resources Configured in WAS
You will learn:
- Application resource references.
- JNDI lookup.
- Connection Factory usage.
- Destination usage.
- How application configuration and WebSphere resources connect.
Lab 15 – Application-to-MQ Resource Validation

Scenario: A banking application has been deployed but is failing to send messages.

Tasks:
- Identify application resource references.
- Match references to WebSphere JNDI resources.
- Verify the Connection Factory.
- Verify the destination.
- Identify mismatches.
- Document your findings.
Lab outcome: You can troubleshoot a resource configuration mismatch between an application and WebSphere.

Module 4 – MDB and Application Messaging
Days 16–18 · Application consumption
Day 16 – What is MDB (Message-Driven Bean)?
You will learn:
- What MDB means.
- Why MDB is used.
- How an MDB receives messages.
- How it differs from a normal request-response application.
- What happens when messages arrive.
Lab 16 – Understand Message Consumption

Scenario: DigiStack Bank receives customer payment requests through MQ.

Tasks:
- Identify the message producer.
- Identify the queue.
- Identify the MDB.
- Identify the consumer.
- Trace the message lifecycle.
Lab outcome: You understand how applications consume messages automatically through WebSphere.

Day 17 – Activation Specification
You will learn:
- What an Activation Specification is.
- Why MDBs use it.
- How it connects an application to a destination.
- Important properties.
- What happens when the configuration is incorrect.
Lab 17 – Activation Specification Review

Scenario: An MDB application is deployed in WebSphere.

Tasks:
- Locate the Activation Specification.
- Identify its JNDI name.
- Identify the MQ destination.
- Review connection details.
- Check application mapping.
- Understand the relationship between the MDB and Activation Specification.
Lab outcome: You can inspect the configuration that allows WebSphere to consume MQ messages.

Day 18 – MDB Not Consuming Messages: Troubleshooting from WAS
You will learn:
- Why messages remain in the queue.
- How MDB consumption failures occur.
- How to inspect application status.
- What logs to inspect.
- How to determine whether the issue is application, WAS or MQ related.
Lab 18 – Messages Not Being Consumed

Scenario: The Payment queue contains 5,000 messages, but the application is not processing them.

Tasks:
- Check application status.
- Check MDB-related configuration.
- Check Activation Specification.
- Check logs.
- Verify connectivity.
- Determine whether the problem is on the WAS or MQ side.
- Write a troubleshooting summary.
Lab outcome: You can begin investigating an MDB processing incident.

Module 5 – MQ Security and SSL
Days 19–21 · Security
Day 19 – MQ Authentication and Authorization
You will learn:
- Authentication.
- Authorization.
- User IDs.
- MQ access permissions.
- Why WebSphere may connect but still be denied access.
Lab 19 – Access Denied Investigation

Scenario: WAS can reach MQ, but MQ rejects the connection.

Tasks:
- Identify the error.
- Understand authentication versus authorization.
- Review the WebSphere connection settings.
- Identify which information the MQ team needs.
- Prepare a clear escalation report.
Lab outcome: You can identify security-related MQ connection problems.

Day 20 – MQ SSL/TLS
You will learn:
- Why WAS-to-MQ SSL is required.
- Certificates.
- Truststores and keystores.
- TLS channels.
- Certificate trust.
- Where SSL configuration affects WebSphere.
Lab 20 – MQ SSL Configuration Review

Scenario: DigiStack Bank requires encrypted WAS-to-MQ communication.

Tasks:
- Identify whether SSL is enabled.
- Identify the SSL configuration associated with the connection.
- Understand which certificate belongs to the client and server.
- Identify trust requirements.
- Review SSL-related configuration from the WAS side.
Lab outcome: You understand the TLS components required for secure WAS-to-MQ communication.

Day 21 – Troubleshooting SSL Handshake Failures Between WAS and MQ
You will learn:
- Certificate trust failure.
- Certificate expiry.
- Wrong certificate.
- TLS protocol mismatch.
- Cipher mismatch.
- SSL handshake failure.
Lab 21 – MQ SSL Incident

Scenario: The WAS application worked yesterday, but after certificate renewal it cannot connect to MQ.

Tasks:
- Review logs.
- Identify the SSL handshake failure.
- Check trust configuration.
- Check certificate expiry.
- Identify TLS configuration mismatches.
- Prepare the correct evidence for the MQ or security team.
Lab outcome: You can systematically investigate SSL failures without randomly changing certificates.

Module 6 – Production Troubleshooting
Days 22–25 · Job readiness
Day 22 – MQ Errors a WebSphere Admin Commonly Encounters
You will learn:
- Common MQ connection and resource errors.
- How to interpret MQ error messages.
- How to correlate MQ errors with WAS logs.
- When to escalate.
Lab 22 – MQ Error Identification

Scenario: Your application generates different MQ errors.

Tasks:
- Review sample errors.
- Identify the failure category.
- Determine the WAS-side check.
- Determine the MQ-side check.
- Prepare an escalation checklist.
Lab outcome: You will know how to respond when MQ error messages appear in WebSphere logs.

Day 23 – Queue Depth, Messages Stuck and MQ Backlog
You will learn:
- Queue depth.
- Message buildup.
- Producer and consumer.
- Why queue depth increases.
- How an application processing problem creates a backlog.
- How backlog impacts banking systems.
Lab 23 – MQ Backlog Investigation

Scenario: The Payment queue grows from 100 messages to 20,000 messages.

Tasks:
- Understand queue depth.
- Identify producer and consumer.
- Check the application processing status.
- Investigate MDB or application issues.
- Identify possible downstream problems.
- Prepare an incident analysis.
Lab outcome: You can understand the relationship between message backlog and WebSphere application processing.

Day 24 – WebSphere Restart, Connection Failures and Recovery
You will learn:
- What happens to MQ connections when WAS stops.
- What happens during WAS startup.
- How connections are recreated.
- Common post-restart issues.
- Why connection recovery may take time.
- What to verify after restart.
Lab 24 – Post-Restart Messaging Validation

Scenario: WebSphere was restarted during planned maintenance, but the application is not communicating with MQ correctly.

Tasks:
- Check application startup.
- Check JMS resources.
- Check MQ connectivity.
- Review logs.
- Validate messaging functionality.
- Perform post-restart checks.
Lab outcome: You can perform MQ-related validation after a WebSphere restart.

Day 25 – Real Production Incidents: End-to-End WAS and MQ Troubleshooting
You will learn:
- How to combine all 24 previous lessons.
- How to identify the problem layer.
- How to troubleshoot logically.
- How to communicate with the MQ team.
- How to document incidents professionally.
Lab 25 – Production Incident Drill

Scenario: DigiStack Bank's payment application has multiple problems:
- WebSphere application is running.
- Payments are not completing.
- Messages are accumulating.
- Some MQ connection errors appear.
- The MQ team says the Queue Manager is available.
Tasks:
- Investigate WebSphere.
- Check application status.
- Review SystemOut.log.
- Check JMS resources.
- Validate MQ connection details.
- Investigate message backlog.
- Investigate possible MDB issues.
- Identify possible network or SSL problems.
- Determine the likely root cause.
- Prepare a production RCA.
Lab outcome: You can troubleshoot a multi-layer MQ incident from the WebSphere administrator's perspective.

Final Mini Project – DigiStack Bank WebSphere & IBM MQ Integration
Final hands-on project
This is the final project that will combine all 25 lessons and their labs.

You will act as the WebSphere Middleware Administrator responsible for supporting a banking application integrated with IBM MQ.
1. Project scenario






















10














DigiStack Bank has a banking application deployed in WebSphere.

The application must send transaction messages to IBM MQ. Another banking service consumes these messages and processes the transactions.

Your responsibility is to configure, verify, monitor and troubleshoot the WebSphere side of the integration.
Architecture
Customer / Banking Application
Payment request · ₹10,000 transfer

WebSphere Application Server
Java application · JMS · Connection Factory

IBM MQ
Queue Manager · Banking transaction queue

Banking Consumer Application
Reads and processes messages

In the lab, the receiving application can be a simple test consumer. You do not need to build a full banking application.

2. Project environment
Component	Lab configuration
WebSphere	IBM WebSphere ND 9.0.5.28
MQ server	IBM MQ on a separate VM
Application	Sample banking messaging application
JMS	JMS resources configured in WAS
MQ Queue Manager	Dedicated lab Queue Manager
MQ Queue	Banking transaction queue
Connection	WebSphere to MQ
Security	MQ authentication; TLS optional extension
Logs	SystemOut.log, FFDC and MQ error information

We can perform this project using a sample application or a small Java messaging application. The objective is middleware administration, not application development.

3. Final project – Implementation phases
Phase 1 – Understand the architecture
Lessons covered: 1–5

Tasks:
- [ ] Explain why DigiStack Bank uses MQ.
- [ ] Identify the WAS application.
- [ ] Identify the MQ server.
- [ ] Identify the Queue Manager.
- [ ] Identify the transaction queue.
- [ ] Understand the producer and consumer.
- [ ] Draw the complete messaging architecture.
Deliverable: Architecture diagram and component explanation.

Phase 2 – Collect connection details
Lessons covered: 6–8

Create a connection information sheet.
Parameter	Example lab value
MQ Host	mqserver.digistack.local
MQ Port	1414
Queue Manager	DSQM1
Channel	WAS.CLIENT.CHANNEL
Queue	PAYMENT.REQUEST.Q
Connection mode	Client
Protocol	TCP/IP

These are example lab values, not actual production settings.

Tasks:
- [ ] Identify MQ hostname.
- [ ] Identify port.
- [ ] Identify Queue Manager.
- [ ] Identify channel.
- [ ] Identify queue.
- [ ] Understand Client mode.
- [ ] Document connectivity dependencies.
Deliverable: MQ connectivity worksheet.

Phase 3 – Network connectivity validation
Lessons covered: 9–10

Before configuring WebSphere, verify the basic network path.

Example Linux checks:
hostname


nslookup mqserver.digistack.local


ping mqserver.digistack.local


nc -zv mqserver.digistack.local 1414


Tasks:
- [ ] Verify DNS.
- [ ] Verify hostname resolution.
- [ ] Verify MQ port connectivity.
- [ ] Understand connection refused.
- [ ] Understand timeout.
- [ ] Record the results.
Deliverable: Connectivity test report.

Phase 4 – Configure JMS resources in WebSphere
Lessons covered: 11–15

Inside WebSphere Administrative Console, inspect or configure the MQ JMS resources.

Your configuration work will include:
- [ ] Verify IBM MQ messaging provider.
- [ ] Create or inspect the Connection Factory.
- [ ] Configure the Queue Manager details.
- [ ] Configure host and port.
- [ ] Configure channel.
- [ ] Configure connection mode.
- [ ] Configure the JMS Queue.
- [ ] Configure the JNDI names.
- [ ] Verify resource scope.
- [ ] Save configuration.
- [ ] Synchronize nodes if required.
- [ ] Verify the configuration.
Exact fields and screens may vary depending on the MQ provider type, WebSphere version, and resource configuration approach used in the lab.

Deliverable: WebSphere JMS resource configuration record.

Phase 5 – Application integration validation
Lessons covered: 11–15

Example application resource mapping:
Application requirement	WebSphere resource
Connection Factory	jms/PaymentCF
Destination	jms/PaymentQueue
MQ Queue	PAYMENT.REQUEST.Q
Queue Manager	DSQM1

Tasks:
- [ ] Understand application JNDI references.
- [ ] Verify Connection Factory mapping.
- [ ] Verify destination mapping.
- [ ] Check application resource references.
- [ ] Check application startup.
- [ ] Check logs.
- [ ] Test messaging.
Deliverable: Application-to-WebSphere-to-MQ resource mapping document.

Phase 6 – MDB and message consumption
Lessons covered: 16–18

Configure or inspect the receiving application using MDB and an Activation Specification, if the application is designed to use MDB.

Tasks:
- [ ] Identify the MDB.
- [ ] Identify the Activation Specification.
- [ ] Verify the destination.
- [ ] Verify MQ connectivity.
- [ ] Verify the application is running.
- [ ] Send a test message.
- [ ] Verify message consumption.
- [ ] Check the queue if the message is not consumed.
Deliverable: Message consumption validation report.

Phase 7 – Security validation
Lessons covered: 19–21

Tasks:
- [ ] Understand how MQ authentication works.
- [ ] Understand authorization failures.
- [ ] Identify whether TLS is required.
- [ ] Identify SSL configuration used by WAS.
- [ ] Check certificate trust requirements.
- [ ] Check certificate expiry.
- [ ] Understand the MQ channel TLS requirements.
- [ ] Investigate simulated authentication failure.
- [ ] Investigate simulated SSL handshake failure.
Deliverable: MQ security checklist.

Phase 8 – Monitoring and production troubleshooting
Lessons covered: 22–24

Tasks:
- [ ] Review WebSphere logs.
- [ ] Identify MQ-related exceptions.
- [ ] Check application status.
- [ ] Review messaging resources.
- [ ] Investigate queue backlog.
- [ ] Understand queue depth.
- [ ] Investigate messages not being consumed.
- [ ] Simulate connection failure.
- [ ] Perform WAS restart.
- [ ] Validate MQ connectivity after restart.
- [ ] Verify application functionality.
Deliverable: Production troubleshooting checklist.

4. Final incident simulation
Production incident: Payments are stuck
Simulated critical incident
Incident reported by banking application team:
Payment transactions are not completing. WebSphere is running. MQ appears to be running. However, payment messages are accumulating and customers are experiencing delays.


Your investigation
You must investigate without randomly restarting components.
Investigation 1 – WebSphere
- Is the application running?
- Are there startup errors?
- Are there MQ connection exceptions?
- Is the application functioning?
Investigation 2 – JMS resources
- Is the Connection Factory correct?
- Is the JNDI name correct?
- Is the destination correct?
- Is the scope correct?
Investigation 3 – Connectivity
- Is the MQ host reachable?
- Is the port accessible?
- Is DNS correct?
- Is the connection mode correct?
Investigation 4 – Security
- Is authentication failing?
- Is authorization failing?
- Is there an SSL handshake issue?
- Is the certificate expired or untrusted?
Investigation 5 – Message consumption
- Is the MDB active?
- Is the Activation Specification correct?
- Is the receiving application running?
- Is queue depth increasing?
Investigation 6 – Recovery
- What is the root cause?
- Which team must fix it?
- What action is required from WAS?
- What should be verified after recovery?

5. Final project checklist
DigiStack Bank – MQ Integration Mini Project
Project completion
0/25



[ ] Explain the IBM MQ architecture
[ ] Explain synchronous and asynchronous messaging
[ ] Identify Queue Manager, Queue and Message
[ ] Trace a message from WAS to MQ
[ ] Identify the WAS and MQ responsibilities
[ ] Collect MQ connection details
[ ] Understand client and bindings mode
[ ] Verify DNS and network connectivity
[ ] Validate MQ port connectivity
[ ] Understand JMS
[ ] Configure or inspect Connection Factory
[ ] Configure or inspect JMS Queue
[ ] Verify JNDI names
[ ] Validate application resource mappings
[ ] Understand MDB
[ ] Inspect Activation Specification
[ ] Troubleshoot messages not being consumed
[ ] Understand MQ authentication and authorization
[ ] Understand MQ SSL/TLS
[ ] Troubleshoot SSL handshake failures
[ ] Identify common MQ errors
[ ] Investigate queue depth and message backlog
[ ] Validate connectivity after WAS restart
[ ] Troubleshoot the complete banking incident
[ ] Prepare final incident RCA and handover