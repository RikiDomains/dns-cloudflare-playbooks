# Playbook: Email DNS Records (`MX`, `SPF`, `DKIM`, `DMARC`)

Common pitfalls when wiring custom-domain email (Cloudflare Email Routing, Proton Mail, Zoho, or self-hosted mail relays).

## 1. Core Records Checklist

| Record | Host | Purpose | Common Mistake |
|---|---|---|---|
| `MX` | `@` | Routes inbound mail to provider servers | Leaving old registrar MX records active alongside new ones |
| `TXT` (SPF) | `@` | Lists authorized outbound mail senders | Publishing **two** `v=spf1` TXT records (invalidates SPF completely — merge into one) |
| `CNAME` / `TXT` (DKIM) | `<selector>._domainkey` | Cryptographic signature for outbound mail | Turning **Cloudflare Proxy (orange cloud) ON** for DKIM `CNAME` records — must always be **DNS only (grey cloud)** |
| `TXT` (DMARC) | `_dmarc` | Policy for messages failing SPF/DKIM | Jumping straight to `p=reject` before verifying all automated senders |

## 2. Safe DMARC Rollout Sequence
1. Start with monitoring: `v=DMARC1; p=none; rua=mailto:dmarc@yourdomain.com`
2. After 7–14 days with clean alignment across web apps and transactional mailers, tighten to `p=quarantine; pct=100`
3. Move to `p=reject` once every legitimate sender signs with aligned DKIM/SPF.

## 3. Remember Negative DNS Caching
If your mail provider checks DNS before you finish adding DKIM/MX records, the provider's resolver may cache the missing (`NXDOMAIN`) result for up to your zone's SOA negative TTL (commonly 15–30 minutes). Waiting one negative TTL window usually turns verification checks green automatically.

Full guide comparing free forwarding and mailbox setups: [Free Email on Your Own Domain](https://rikidomains.at/en/guides/free-email-on-your-own-domain/).
