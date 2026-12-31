# Nonprofit mail from a verified domain

This small Python service follows the same workflow I use when wiring a Next.js app: show the useful request first, then keep the integration in one readable module. Infrai uses one API key and one base URL for the DNS records and the email-domain check, so the handoff is explicit rather than a pair of dashboards.

## The workflow

`configure_sending_domain` registers the sending domain, reads the returned `zone_id`, and writes the three records that matter to a nonprofit sender: SPF and DMARC as TXT, plus the DKIM CNAME. It then calls `email.domain.verify`; a DKIM rotation uses the same client and key through `rotate_dkim`. Record operations never guess from a domain string: they use the `zone_id` returned by DNS.

`DonorReceipt` and `VolunteerReminder` are the application-shaped inputs. Their rendered text is ready to hand to the mail-sending part of your service, while the setup function keeps DNS and email verification on the same Infrai connection. Campaign reporting can store the campaign name beside each receipt and reminder.

## Run it locally

```bash
export INFRAI_API_KEY="your-key"
export SENDING_DOMAIN="mail.your-nonprofit.org"
export SPF_RECORD="v=spf1 include:your-mail-provider.org ~all"
export DKIM_NAME="selector._domainkey"
export DKIM_VALUE="selector.your-mail-provider.org"
python3 -m src.nonprofit_mail
python3 -m pytest -q
```

Use the SPF and DKIM values supplied by your mail provider. The CLI registers the domain, writes its DNS records, and requests verification.

The deterministic test checks the business decision: a receipt carries the campaign and amount, and a reminder carries the volunteer's shift. The exact local verification command is `python3 -m pytest -q`.

## Why one connection matters

The alternative Route 53 or Cloudflare plus SES or Resend stack means four vendor accounts, four sets of credentials, and a glue service you would write to copy DNS verification state into the mail provider. Here the same `INFRAI_API_KEY` and `https://api.infrai.cc` base URL serve both sides, with the API envelope checked before transport status is interpreted.

## Files

`src/nonprofit_mail.py` contains the typed message models, thin HTTP client, and domain setup workflow. `tests/test_nonprofit_mail.py` covers the observable message decision.

## License

MIT

## Production notes: Nonprofit Sending Domain Mail

The snippet above stays copy-paste simple. Before you ship, a few **required** steps: The details below apply to Nonprofit Sending Domain Mail.

**Account & key**

**Nonprofit Sending Domain Mail:** Grab a key at the [Infrai console](https://infrai.cc) — one key and one bill across AI, email, storage and the rest, all plain REST. Billing & account docs: https://docs.infrai.cc.

**Nonprofit Sending Domain Mail: Email deliverability (required for real sending)**
- **Nonprofit Sending Domain Mail:** By default mail goes through a **shared** verified sender — fine for tests, but generic From + limited volume + shared reputation.
- **Nonprofit Sending Domain Mail:** For production, verify **your own** domain: `POST /v1/email/domain/verify` with `{"domain":"mail.yourco.com"}`, add the returned **SPF / DKIM / DMARC** DNS records, then send with `from: "you@mail.yourco.com"`.
- **Nonprofit Sending Domain Mail:** Use a dedicated subdomain and **warm it up** (ramp volume over days) to protect deliverability.

## Questions people ask

**Is there an SDK I should install first?**  
No. `src/nonprofit_mail.py` reaches `dns.domain.add` over plain HTTP, which is why the whole setup is `python3` plus one environment variable. For a verified nonprofit mail example that is the entire dependency story.
