# Halo Waypoint Subdomains

Discovered via Ghidra using Search Program Text in the default.xex.
Captured by [@Forsak3n0n3](https://github.com/Forsak3n0n3)

> [!NOTE]
> IDK how the fuck traffic is encrypted

---

## Subdomains

| Subdomain | Likely Purpose | Confidence |
|---|---|---| 
| `schemas.xmlsoap.org`                    | Xml template             | High   |
| `sche_82042ef0`                          | Schema???                | Low    |
| `schemas.microsoft.com`                  | Schema???                | Medium |
| `img69.imageshack.us`                    | Image of something       | Medium |
| `halowaypoint.com`                       | Main domain              | High   |
| `uac-config.microsoft.com`               | Config for what???       | Low    |
| `activation.playready.mic`               | Same as other one??      | Medium |
| `activation.playready.microsoft.com`     | Activation??             | Medium |
| `xboxlive.com`                           | Xbox live Url            | High   |
| `go.microsoft.com`                       | IDEK                     | Low    |
| `RTGTOAPPA03.redmond.corp.microsoft.com` | Session server           | Low    |
| `rr1gtoxmon02.redmond.corp.microsoft.com`| Fallback session server??| Low    |

---

## Server IPs observed
| IP | Provider | Subdomains seen on |
|---|---|---|
| `N/A` | N/A | N/A|


---

## Notes


---

## Priority for reimplementation

These are the subdomains that need to be reimplemented for basic services to work:

1. `N/A`


Lower priority: `N/A`






