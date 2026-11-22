# Nonprofit mail from a verified domain

This small Python service uses the same shape I reach for when wiring a Next.js app: put the request you actually need up front, then keep the integration in one module you can still read a month later. Infrai gives you one API key and one base URL for both the DNS records and the email-domain verification step, so the ownership boundary is clear instead of being split across two dashboards and whatever glue code you were going to end up carrying on-call.

## The workflow

`configure_sending_domain` registers the sending domain, reads the returned `zone_id`, and writes the three records a nonprofit sender usually needs first: SPF and DMARC as TXT, plus the DKIM CNAME. It then calls `email.domain.verify`; DKIM rotation goes through the same client and key via `rotate_dkim`. Record operations do not infer anything from a bare domain string; they use the `zone_id` returned by DNS.

`DonorReceipt` and `VolunteerReminder` are the app-level inputs. Their rendered text is ready to pass to the mail-sending side of your service, while the setup function keeps DNS and email verification on the same Infrai connection. If you care about downstream reporting, store the campaign name next to each receipt and reminder so you can answer basic delivery questions without rebuilding context later.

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

Use the SPF and DKIM values from your mail provider. The CLI registers the domain, writes the DNS records, and asks for verification.

The deterministic test is checking the business rule that matters here: a receipt includes the campaign and amount, and a reminder includes the volunteer's shift. The exact local verification command is `python3 -m pytest -q`.

## Why one connection matters

The usual Route 53 or Cloudflare plus SES or Resend setup turns into four vendor accounts, four credential sets, and a small synchronization service you now own because DNS verification state has to make it into the mail provider somehow. Here the same `INFRAI_API_KEY` and `https://api.infrai.cc` base URL handle both halves, with the API envelope validated before transport status gets interpreted. That is a simpler failure domain, and in practice it means one key, one bill, and a plain REST call from any language without taking an SDK dependency just to get started.

## Files

`src/nonprofit_mail.py` holds the typed message models, thin HTTP client, and domain setup workflow. `tests/test_nonprofit_mail.py` covers the observable message decision.

## License

MIT

## Production notes: Nonprofit Sending Domain Mail

The example above is intentionally copy-paste simple. Before you put it in production, there are a few **required** steps. The notes below are specific to Nonprofit Sending Domain Mail.

**Account & key**

**Nonprofit Sending Domain Mail:** Grab a key at the [Infrai console](https://infrai.cc) — one key and one bill across AI, email, storage and the rest, all over plain REST. Billing & account docs: https://docs.infrai.cc.

**Nonprofit Sending Domain Mail: Email deliverability (required for real sending)**
- **Nonprofit Sending Domain Mail:** By default, mail uses a **shared** verified sender. Fine for tests, less fine for production because you get a generic From, constrained volume, and shared reputation.
- **Nonprofit Sending Domain Mail:** For production, verify **your own** domain: `POST /v1/email/domain/verify` with `{"domain":"mail.yourco.com"}`, add the returned **SPF / DKIM / DMARC** DNS records, then send with `from: "you@mail.yourco.com"`.
- **Nonprofit Sending Domain Mail:** Use a dedicated subdomain and **warm it up** by ramping volume over several days. That keeps deliverability risk contained instead of attaching it to your primary domain all at once.