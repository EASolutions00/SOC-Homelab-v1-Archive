# Phase 3 — SOC Tools Deployment

## Objectives
- Install Wazuh SIEM on SOC-01
- Install Velociraptor DFIR server on IR-01
- Install BookStack documentation platform on DOC-01
- Take pre-install snapshots for rollback safety

## Tools Deployed

| Tool | Host | URL | Port(s) |
|------|------|-----|---------|
| Wazuh | SOC-01 | https://192.168.58.60 | 443, 1514, 1515 |
| Velociraptor | IR-01 | https://192.168.58.61:8889 | 8889 (GUI), 8000 (frontend) |
| BookStack | DOC-01 | http://192.168.58.62:6875 | 6875 |

## Firewall Rules Applied

### SOC-01 (UFW)
- 22/tcp — SSH
- 443/tcp — Wazuh dashboard

### IR-01 (UFW)
- 22/tcp — SSH
- 8889/tcp — Velociraptor GUI

## Issues Resolved

### Wrong Velociraptor Download (GitHub repo URL vs release binary)
- **Problem:** Downloaded HTML page instead of binary from repo URL
- **Second attempt:** Downloaded `.sig` signature file instead of executable
- **Fix:** Downloaded correct Linux AMD64 binary from GitHub Releases page

### Velociraptor GUI Bound to 127.0.0.1
- **Problem:** Config generated with GUI on `127.0.0.1:8889` — inaccessible remotely
- **Fix:** Changed to `0.0.0.0:8889` in server.config.yaml

### BookStack APP_KEY Missing
- **Problem:** Container logs showed `The application key is missing, halting init!`
- **Fix:** Generated APP_KEY via container command, added to .env, restarted stack

## Outcome
All three SOC platforms operational. Dashboard logins confirmed for all services.
