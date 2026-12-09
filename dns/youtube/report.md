# Youtube DNS Maintenance Report

Generated: `2026-12-09T03:42:48Z`

## DNS lifecycle

| State | Hosts |
|---|---:|
| Active | 266 |
| Pending | 1 |
| Suspect | 0 |
| Quarantine | 12 |
| Excluded | 0 |
| Expired | 2 |

## HTTPS/TLS observation

| State | Hosts |
|---|---:|
| Alive | 266 |
| Unknown | 0 |
| Suspect | 0 |
| Dead | 0 |

## Stability window

The score is based on measured HTTPS/TLS checks within the configured calendar-day window. SKIPPED observations are excluded.

Measured hosts: **266**
Average stability: **99.8%**

## Current HTTPS/TLS failures

| Type | Hosts |
|---|---:|
| REFUSED | 4 |

### Failure details

| Hostname | State | Since | Observations | Last error | IPv4 | Stability | Samples |
|---|---|---|---:|---|---|---:|---:|
| `rr1---sn-gxuo03g-3c2z.googlevideo.com` | alive | `2026-12-09T03:42:48Z` | 1 | REFUSED | 87.245.220.140 | 95.8 | 24 |
| `rr2---sn-gxuo03g-3c2z.googlevideo.com` | alive | `2026-12-09T03:42:48Z` | 1 | REFUSED | 87.245.220.141 | 95.8 | 24 |
| `rr3---sn-gxuo03g-3c2z.googlevideo.com` | alive | `2026-12-09T03:42:48Z` | 1 | REFUSED | 87.245.220.142 | 95.8 | 24 |
| `rr4---sn-gxuo03g-3c2z.googlevideo.com` | alive | `2026-12-09T03:42:48Z` | 1 | REFUSED | 87.245.220.143 | 95.8 | 24 |

## Discovery

Discovery state updated: `2026-12-09T03:42:48Z`

## Notes

- Public active DNS file: `YouTube_DNS`.
- DNS lifecycle is time-based and does not depend on how many times per day the workflow runs.
- Hostname policy exclusions are semantic decisions and are tracked separately from DNS quarantine.
- HTTPS/TLS health is observational and never removes a hostname from the public DNS file.
