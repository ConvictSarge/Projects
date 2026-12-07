# The job failed, and so did the alert that should have told me

## Summary

A scheduled maintenance job for one of my internal services failed, and the alert for that failure failed with it. Both depended on the same automation server, which was starved for disk I/O during backups. An independent follow-up check caught it and a written runbook restored service.

## Impact

The service ran degraded for 67 minutes: people already using it were unaffected, new sessions could not start. No data was lost.

## Timeline (relative to the scheduled job)

- Earlier that morning: scheduled backups start on both hypervisor nodes.
- T+0: the job runs. Its request to the automation server gets no response. It tries to send a failure alert through the same server, and that times out too.
- About T+16 min: a separate follow-up check, scheduled for exactly this purpose, finds the job did not complete and alerts me by a different route. The recovery runbook starts.
- T+67 min: the automation server is healthy again, the job runs once and succeeds. Service fully restored.

## Detection

Not by the job's own alert, which never arrived. By an independent check that does not depend on the job or the automation server.

## Root cause

The automation server was starved for disk I/O while backups ran, with load far above normal. The job and its alert both depended on that one server, so a single slow system took out the work and the warning about the work.

## Fix

A written recovery procedure with a health gate: wait until the automation server answers its health check twice in a row, then run the job once. No improvisation at the keyboard, no repeated retries piling onto a struggling server.

## Prevention

- Planned: failure alerts for scheduled jobs go out on a path that does not pass through the system being checked.
- Planned: more slack around the job's timing instead of a hand-off to the second.
- Backup I/O pressure on that guest is tracked as its own infrastructure item.

## Lessons

An alert that shares a failure domain with the thing it watches is not an alert. Draw the dependency chain of your "it failed" message before you trust it.
