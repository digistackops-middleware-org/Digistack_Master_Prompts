# MODULE 2 PROMPT – APPLICATION DEPLOYMENT

**Training days:** Day 6 to Day 11

Teach me application deployment from a WebSphere administrator's point of view.

## Module objective
Prepare me to inspect, install, map, update, troubleshoot and roll back enterprise applications on WAS ND 9.0.5.28.

## Day-wise syllabus

### Day 6 – EAR, WAR and JAR Architecture
- EAR, WAR and JAR.
- Enterprise application structure.
- Java EE modules from an administrator's perspective.
- application.xml and web.xml.
- EJB modules.
- Dependencies and package inspection.

### Day 7 – Admin Console Deployment
- Install application wizard.
- Application installation options.
- Deployment targets.
- Server versus cluster deployment.
- Application startup and status.
- Save and synchronize configuration.
- Deployment validation.

### Day 8 – Application Mappings and Bindings
- Module-to-server and module-to-cluster mapping.
- Virtual host mapping.
- Context root.
- Resource references.
- Resource bindings.
- JNDI names.
- Deployment mapping mistakes.

### Day 9 – Classloader Architecture
- Parent and child classloaders.
- Application and module classloaders.
- Parent-first and parent-last.
- Classloader isolation.
- ClassNotFoundException.
- NoClassDefFoundError.
- NoSuchMethodError.
- Duplicate JAR conflicts.

### Day 10 – Shared Libraries and Dependencies
- Shared libraries.
- Application-level and server-level libraries.
- Scope.
- Library association.
- Native libraries.
- Classpath conflicts.
- Dependency management.

### Day 11 – Application Update, Rollback and Release
- Full install versus update.
- AdminApp.install and AdminApp.update concepts.
- Application version management.
- Cluster deployment.
- Rolling release.
- Pre-deployment and post-deployment checks.
- Rollback and change management.

## Required practical labs
- Inspect a sample DigiStack Bank EAR.
- Identify WAR, EJB JAR and common JAR.
- Deploy an application through Admin Console.
- Map modules to a cluster.
- Configure virtual host and context root.
- Inspect classloader settings.
- Create and associate a shared library.
- Update an application.
- Simulate failed deployment and roll back.

## Production incidents
- Application deployed but does not start.
- Application starts on one JVM but fails on another.
- ClassNotFoundException.
- NoSuchMethodError due to JAR conflict.
- Wrong context root.
- Wrong virtual host.
- Application works directly on WAS but not through the expected URL.
- Failed release and rollback.

## Senior interview preparation
Prepare at least 35 detailed questions.

Include live explanations of:
- End-to-end EAR deployment.
- Deployment to a cluster.
- Application update and rollback.
- Classloader troubleshooting.
- Shared library selection.
- Deployment failure investigation.

Do not repeat IHS/Plug-in deep-dive content from Module 4. Explain only the deployment-related dependency.

Start only when I say: **Start Day 6 – EAR, WAR and JAR Architecture.**