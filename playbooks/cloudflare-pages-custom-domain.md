# Playbook: Custom Domain on Cloudflare Pages

A concise checklist for attaching an apex domain (`example.com`) and `www` subdomain to a Cloudflare Pages project without broken TLS or redirect loops.

## 1. Delegate Authoritative Nameservers
1. Add your domain as a zone in Cloudflare first so Cloudflare assigns your exact two authoritative nameservers (`*.ns.cloudflare.com`).
2. Disable DNSSEC at the old registrar before swapping NS records; re-enable only after propagation finishes.
3. Update the NS pair at your domain registrar and wait until Cloudflare marks the zone **Active** (typically 5–30 minutes, up to 24 hours).

## 2. Attach Both Apex and `www` in Pages
1. Open **Workers & Pages → your project → Custom domains → Set up a custom domain**.
2. Add the apex domain (`example.com`). Because the zone lives in Cloudflare DNS, Pages automatically creates a flattened apex `CNAME` pointing to `<project>.pages.dev`.
3. Add `www.example.com` as a second custom domain (or configure a single Bulk/Dynamic Redirect rule from `www` to apex so both URLs never index separately).

## 3. SSL/TLS & Mandatory-HTTPS TLDs
- Set **SSL/TLS encryption mode** to **Full (strict)** — never leave it on *Flexible* (causes redirect loops and weakens transport security).
- If your domain uses `.app` or `.dev`, browsers enforce HTTPS via the built-in HSTS preload list; wait until Cloudflare displays **Active certificate** before sharing links publicly.

## 4. Quick Verification Checklist
- [ ] Both `https://example.com` and `https://www.example.com` return `200` (or clean `301` to the canonical host).
- [ ] HTTP requests redirect cleanly to HTTPS (`Always Use HTTPS` enabled).
- [ ] `*.pages.dev` preview branches send `X-Robots-Tag: noindex` so search engines only index the custom domain.

Full walkthrough with screenshots and edge cases: [Connect a Custom Domain to Cloudflare Pages](https://rikidomains.at/en/guides/custom-domain-cloudflare-pages/).
