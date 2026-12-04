# MODULE 4 PROMPT – IBM HTTP SERVER AND WEBSPHERE PLUG-IN

**Training days:** Day 17 to Day 21

Teach me IHS and the WebSphere Plug-in as a dedicated subject. Focus on the WebSphere administrator's responsibilities.

## Module objective
Prepare me to administer IHS, configure the WebSphere Plug-in, route requests to WAS clusters and troubleshoot HTTP connectivity.

## Day-wise syllabus

### Day 17 – IHS Architecture and Administration
- What is IBM HTTP Server?
- Apache relationship.
- Why banks use IHS.
- DMZ and web-tier architecture.
- IHS installation overview.
- httpd.conf.
- HTTP/HTTPS ports.
- DocumentRoot.
- IHS processes.
- Start, stop and restart.
- IHS logs.

### Day 18 – WebSphere Plug-in Architecture
- Why the Plug-in is required.
- Plug-in request flow.
- plugin-cfg.xml.
- WebSphere backend connection.
- ServerCluster, Server, UriGroup and Route.
- Cluster routing.
- Plug-in logs.
- Session affinity introduction.

### Day 19 – Web Server Definition and Plug-in Management
- Web Server Definition.
- Node association.
- Plug-in generation.
- Plug-in propagation.
- Configuration refresh.
- Managed versus manual propagation.
- Stale configuration.

### Day 20 – Virtual Hosts and Request Mapping
- Virtual hosts.
- Host aliases.
- HTTP/HTTPS aliases.
- Context roots.
- URI matching.
- Application mappings.
- Hostname and port mismatches.

### Day 21 – IHS/Plug-in Troubleshooting and SSL Basics
- HTTP 404, 500 and 503.
- Backend connection failures.
- Plug-in configuration problems.
- IHS access and error logs.
- Plug-in logs.
- Basic SSL certificate concepts.
- IHS-to-WAS HTTPS overview.
- Routing and load-balancing checks.

## Practical labs
- Inspect IHS installation and processes.
- Read and understand httpd.conf.
- Identify IHS ports.
- Inspect plugin-cfg.xml.
- Create a Web Server Definition.
- Generate and propagate plug-in configuration.
- Route DigiStack Bank through IHS.
- Investigate stale plug-in configuration.
- Troubleshoot an application that works directly on WAS but fails through IHS.

## Production incidents
- HTTP 503.
- HTTP 404.
- Backend WAS server unreachable.
- Stale plugin-cfg.xml.
- Wrong virtual host.
- Incorrect URI mapping.
- IHS process unavailable.
- SSL connection failure.

## Senior interview preparation
Prepare at least 40 detailed questions.

Include:
- Explain IHS-to-WAS request flow.
- How is plugin-cfg.xml generated?
- How do you propagate the Plug-in?
- How do you troubleshoot HTTP 503?
- Why does direct WAS access work but IHS access fail?
- What is the difference between a virtual host and a context root?
- How do you verify backend connectivity?

Do not teach full session replication here. That belongs to Module 5. Do not teach full certificate management here. That belongs to Module 9.

Start only when I say: **Start Day 17 – IHS Architecture and Administration.**