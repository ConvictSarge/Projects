# An operations status page I can trust at a glance

## The problem

I run about 50 self-hosted services and a set of business automations, and for long stretches of the day I can only reach them from a locked-down workstation. I needed one page that answers three questions fast: is anything broken, is anything waiting on me, and how old is the information I am looking at?

## What I built

- One page, served by the automation platform I already operate. No extra application to patch, back up and monitor.
- Access is authenticated and every data feed refuses requests without a valid session. (Details of the access design are deliberately not published.)
- Feeds are allow-listed. Internal addresses, credentials and financial figures never reach the page.
- Every panel shows the time its data was collected and turns "Stale" past a per-source limit. An old number can't pass as a current one.
- "Needs attention" is separated from "for information", so the page doesn't train me to ignore it.
- It adapts to where I am: links that only work on the home network are disabled when the page is opened remotely.
- Strict Content-Security-Policy, no caching and frame denial on every response.

## How it was validated

| Check | Result |
|---|---|
| Scripted verification from outside the network: access control, response headers, every feed with and without a valid session, sign-out | 50/50 |
| The same script from inside the network | 50/50 |
| Access-control regression test | 16/16 |
| Headless-browser self-test under the exact production security policy at five screen sizes, 1366 px to 5120 px wide: every view renders, no page scroll, nothing clipped, no text under 10 px, zero JavaScript errors | 80/80 |
| Rollback | Applied live as a no-op, then the full verification was run again |

Backend changes were independently reviewed before production.

## What went wrong after release

A scheduled maintenance job for the page failed the next morning, and so did its alert. Write-up: [an alert that shared a failure domain with the job it watched](../incidents/2026-12-alert-shared-failure-domain.md).

## Operational value

Service health, pending approvals and the age of every figure are on one screen, reachable from the one workstation I am allowed to use during the day.

## Skills shown

Linux, n8n, HTTP security headers, systemd, Python test harnesses, headless browser testing, monitoring design, rollback planning.
