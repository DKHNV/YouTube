# Youtube DNS Maintenance Report

Generated: `2026-12-13T13:15:38Z`

## DNS lifecycle

| State | Hosts |
|---|---:|
| Active | 286 |
| Pending | 4 |
| Suspect | 0 |
| Quarantine | 7 |
| Excluded | 0 |
| Expired | 7 |

## HTTPS/TLS observation

| State | Hosts |
|---|---:|
| Alive | 286 |
| Unknown | 0 |
| Suspect | 0 |
| Dead | 0 |

## Stability window

The score is based on measured HTTPS/TLS checks within the configured calendar-day window. SKIPPED observations are excluded.

Measured hosts: **286**
Average stability: **99.8%**

## Current HTTPS/TLS failures

| Type | Hosts |
|---|---:|
| TIMEOUT | 1 |

### Failure details

| Hostname | State | Since | Observations | Last error | IPv4 | Stability | Samples |
|---|---|---|---:|---|---|---:|---:|
| `rr6---sn-4pvgq-gv8e.googlevideo.com` | alive | `2026-12-12T21:59:12Z` | 2 | TIMEOUT | 80.77.169.209 | 57.1 | 21 |

## Discovery

Discovery state updated: `2026-12-13T13:15:38Z`

## Notes

- Public active DNS file: `YouTube_DNS`.
- DNS lifecycle is time-based and does not depend on how many times per day the workflow runs.
- Hostname policy exclusions are semantic decisions and are tracked separately from DNS quarantine.
- HTTPS/TLS health is observational and never removes a hostname from the public DNS file.
