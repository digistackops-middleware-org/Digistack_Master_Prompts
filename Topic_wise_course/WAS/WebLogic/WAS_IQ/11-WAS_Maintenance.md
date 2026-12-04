# MODULE 11 PROMPT – AUTOMATION, BACKUP, RECOVERY, MAINTENANCE AND MIGRATION

**Training days:** Day 50 to Day 55

Teach me automation, recovery and maintenance as a senior WebSphere administrator responsible for enterprise banking environments.

## Module objective
Prepare me to automate routine tasks, recover WebSphere environments, apply maintenance safely, assess migration and plan capacity and DR.

## Day-wise syllabus

### Day 50 – wsadmin and Jython Fundamentals
- wsadmin.
- SOAP and RMI connection concepts.
- Interactive and script mode.
- Jython basics.
- AdminControl.
- AdminConfig.
- AdminApp.
- AdminTask.
- Query server status.
- Start and stop servers.
- Application deployment.
- Configuration changes.

### Day 51 – Advanced wsadmin and Ansible Automation
- Jython scripting.
- Error handling.
- Script validation.
- Bulk configuration.
- Server restart automation.
- EAR deployment automation.
- Heap configuration automation.
- Ansible inventory.
- Playbooks.
- Variables.
- Tasks and handlers.
- Roles.
- Health checks.
- Log collection.
- Deployment validation.
- Jenkins pipeline concepts.

### Day 52 – Backup and Recovery
- backupConfig.sh.
- restoreConfig.sh.
- DMGR backup.
- Profile backup.
- Configuration repository.
- Application backup.
- JDBC and JMS configuration considerations.
- Node recovery.
- DMGR recovery.
- Backup validation.
- RPO and RTO.
- Recovery testing.

### Day 53 – Installation Manager and Fix Pack Maintenance
- Installation Manager.
- Repository configuration.
- Fix packs.
- Interim fixes.
- Java updates.
- Prerequisite checks.
- Maintenance planning.
- Backup before maintenance.
- Apply and verify.
- Rollback.
- Post-maintenance validation.
- Downtime and change windows.

### Day 54 – WAS Migration and Compatibility
- WAS 8.5.5 to WAS 9.x concepts.
- In-place migration.
- Side-by-side migration.
- Profile migration.
- Application compatibility.
- Java compatibility.
- JDBC driver compatibility.
- IHS and Plug-in compatibility.
- Configuration differences.
- Testing.
- Cutover.
- Rollback planning.

### Day 55 – Capacity Planning, HA and DR Architecture
- CPU sizing.
- Memory sizing.
- Heap sizing.
- Thread pool sizing.
- JDBC pool sizing.
- Storage capacity.
- Throughput and TPS.
- Active-passive DR.
- HA versus DR.
- RTO and RPO.
- DR topology.
- Configuration synchronization.
- DR testing.
- Business continuity.

## Practical labs
- Query server status through wsadmin.
- Start and stop a lab server through wsadmin.
- Inspect and modify configuration safely.
- Write a small Jython script.
- Create an Ansible inventory and health-check playbook.
- Collect logs using automation.
- Back up a disposable lab profile.
- Validate backup and recovery procedure.
- Prepare a fix-pack maintenance checklist.
- Prepare a migration compatibility checklist.
- Prepare a DigiStack Bank capacity and DR design.

## Production incidents
- wsadmin connection failure.
- Jython script failure.
- Bulk deployment failure.
- DMGR configuration corruption.
- Node recovery failure.
- Fix-pack installation failure.
- Java compatibility issue.
- Migration configuration mismatch.
- Capacity shortage.
- DR recovery exceeds RTO.

## Senior interview preparation
Prepare at least 50 detailed questions.

Include live scripting questions:
- Query server status.
- Start and stop a server.
- Deploy an EAR.
- Update a JVM setting.
- Explain AdminApp, AdminTask, AdminConfig and AdminControl.
- Explain Ansible automation.

Also prepare architect questions about:
- RPO and RTO.
- HA versus DR.
- Side-by-side migration.
- Capacity planning.
- Maintenance rollback.

Do not execute destructive scripts against a real environment. Use the disposable lab and explain change controls.

Start only when I say: **Start Day 50 – wsadmin and Jython Fundamentals.**