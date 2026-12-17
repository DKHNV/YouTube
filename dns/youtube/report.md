# Youtube DNS Maintenance Report

Generated: `2026-12-17T12:53:16Z`

## DNS lifecycle

| State | Hosts |
|---|---:|
| Active | 304 |
| Pending | 2 |
| Suspect | 0 |
| Quarantine | 4 |
| Excluded | 0 |
| Expired | 8 |

## HTTPS/TLS observation

| State | Hosts |
|---|---:|
| Alive | 304 |
| Unknown | 0 |
| Suspect | 0 |
| Dead | 0 |

## Stability window

The score is based on measured HTTPS/TLS checks within the configured calendar-day window. SKIPPED observations are excluded.

Measured hosts: **304**
Average stability: **99.8%**

## Current HTTPS/TLS failures

| Type | Hosts |
|---|---:|
| TIMEOUT | 1 |

### Failure details

| Hostname | State | Since | Observations | Last error | IPv4 | Stability | Samples |
|---|---|---|---:|---|---|---:|---:|
| `rr6---sn-4pvgq-gv8e.googlevideo.com` | alive | `2026-12-17T05:42:28Z` | 2 | TIMEOUT | 80.77.169.209 | 56.5 | 23 |

## Discovery

Discovery state updated: `2026-12-17T12:53:16Z`

## Notes

- Public active DNS file: `YouTube_DNS`.
- DNS lifecycle is time-based and does not depend on how many times per day the workflow runs.
- Hostname policy exclusions are semantic decisions and are tracked separately from DNS quarantine.
- HTTPS/TLS health is observational and never removes a hostname from the public DNS file.
