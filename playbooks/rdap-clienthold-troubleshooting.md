# Playbook: Debugging `clientHold`, `serverHold`, and RDAP Statuses

When a site suddenly stops resolving across all regions, check the domain's **RDAP status codes** before blaming your server or CDN.

## 1. Quick Triage: Hosting Outage vs Domain Suspension
- **DNS returns `NXDOMAIN` or `SERVFAIL` globally, and RDAP shows `clientHold` or `serverHold`:** the domain has been pulled out of the TLD zone file. Fixing your VPS or Cloudflare rules will not restore access until the hold is cleared.
- **DNS resolves cleanly (`A`/`AAAA` answers return), but HTTP fails or times out:** the domain is active; debug origin hosting, TLS certificates, firewall rules, or regional ISP filtering.

## 2. Key EPP Status Codes

| EPP Status | Applied By | Effect on Resolution | Typical Cause |
|---|---|---|---|
| `ok` | Registry | Active, no restrictions | Normal state (consider enabling transfer lock) |
| `clientTransferProhibited` | Registrar | Active; blocks unauthorized transfers | Standard security lock (keep enabled) |
| `clientHold` | Registrar | **Domain stops resolving** | Unverified ICANN contact email (15-day RAA window), billing dispute, or registrar abuse hold |
| `serverHold` | Registry (TLD operator) | **Domain stops resolving** | Registry policy violation, ccTLD identity check (e.g., NIS2 checks), or legal/court order |
| `redemptionPeriod` | Registry | Offline; 30-day recovery window | Expired domain past registrar grace period (high recovery fee) |

## 3. Certificate Transparency Hygiene
Every public TLS certificate (including Let's Encrypt and Cloudflare Universal SSL) is appended permanently to public **Certificate Transparency (CT)** logs.
- Never bundle internal staging hostnames or admin panels (`staging.internal.example.com`) into a multi-domain public SAN certificate if you do not want those hostnames publicly discoverable.
- Use wildcard certificates (`*.example.com`) or isolated private CAs for non-public endpoints.

Extended references:
- [Three Domain Locks: Registrar Lock, Registry Lock, and Hold](https://rikidomains.at/en/guides/three-domain-locks/)
- [Glossary: `clientHold` and `serverHold`](https://rikidomains.at/en/glossary/clienthold-serverhold/)
- [Glossary: Certificate Transparency Logs](https://rikidomains.at/en/glossary/certificate-transparency/)
