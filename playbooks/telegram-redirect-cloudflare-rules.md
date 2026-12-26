# Playbook: Edge Redirect From a Custom Domain to Telegram

Route `yourdomain.com` (or a dedicated subdomain like `tg.yourdomain.com`) straight to a Telegram channel or bot at the Cloudflare edge — zero VPS, zero PHP, automatic TLS.

## 1. Create a Proxied Placeholder Record
Cloudflare Rules only trigger on proxied (**orange cloud**) hostnames.
- In Cloudflare DNS, add an `A` record for `@` (or `tg`) pointing to `192.0.2.1` (RFC 5737 documentation IP) with **Proxy status: Proxied**.
- Traffic never reaches `192.0.2.1` because the edge redirect rule fires first.

## 2. Configure a Single Redirect Rule
Open **Rules → Redirect Rules → Create rule**:
- **When incoming requests match:** `Hostname equals yourdomain.com` (or `tg.yourdomain.com`).
- **Then:** Static URL redirect → `https://t.me/your_channel_or_bot`
- **Status code:** Use **`302` (Temporary)** instead of `301`!

### Why `302` Beats `301` for Telegram Links
Browsers cache `301 Permanent Redirect` aggressively (often for weeks). If your Telegram handle changes or you later move traffic to a landing page, returning visitors stuck on a cached `301` keep bouncing to the old URL. A `302` gives instant cutover in under a minute.

## 3. Preserving Referral Parameters (`?start=...`)
If you pass campaign tags to a Telegram bot (for example `yourdomain.com/promo` → `https://t.me/your_bot?start=promo`), create separate exact-path rules or use a Dynamic expression mapping the path segment to `?start=`.

Full step-by-step reference: [Redirect a Custom Domain to Telegram via Cloudflare](https://rikidomains.at/en/guides/redirect-domain-to-telegram/).
