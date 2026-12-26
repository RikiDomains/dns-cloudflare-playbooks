# DNS, RDAP & Cloudflare Playbooks

Short, practical engineering checklists for setting up custom domains on Cloudflare Pages, configuring edge redirects to Telegram, hardening email DNS records (`SPF`, `DKIM`, `DMARC`), and diagnosing EPP / RDAP domain status codes (`clientHold`, `serverHold`).

Published and maintained by [Riki Domains](https://rikidomains.at/en.html).

## Playbooks

| Playbook | Focus | Extended Guide |
|---|---|---|
| [`cloudflare-pages-custom-domain.md`](./playbooks/cloudflare-pages-custom-domain.md) | Apex & `www` DNS setup, SSL/TLS, HSTS preload zones (`.app`, `.dev`) | [Custom Domain on Cloudflare Pages](https://rikidomains.at/en/guides/custom-domain-cloudflare-pages/) |
| [`telegram-redirect-cloudflare-rules.md`](./playbooks/telegram-redirect-cloudflare-rules.md) | 302 vs 301 edge redirects to `t.me/` channels or bots without a VPS | [Redirect a Custom Domain to Telegram](https://rikidomains.at/en/guides/redirect-domain-to-telegram/) |
| [`email-dns-spf-dkim-dmarc.md`](./playbooks/email-dns-spf-dkim-dmarc.md) | MX, SPF, DKIM proxy pitfalls, DMARC rollout & Cloudflare Email Routing | [Free Email on Your Own Domain](https://rikidomains.at/en/guides/free-email-on-your-own-domain/) |
| [`rdap-clienthold-troubleshooting.md`](./playbooks/rdap-clienthold-troubleshooting.md) | Reading RDAP statuses, `clientHold` vs `serverHold`, CT logs & recovery | [Three Domain Locks Explained](https://rikidomains.at/en/guides/three-domain-locks/) |

## Related Open Data

- [RikiDomains/domain-datasets](https://github.com/RikiDomains/domain-datasets) — anonymized CSV datasets covering 2,054 domain registrations by TLD (`v2026-12`) and complaint-handling timelines across 14 zones (`v2026-10`).

## License

MIT License — copy, adapt, and reuse freely in runbooks and internal docs.
