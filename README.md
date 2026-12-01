# mta-sts.mttbrbr.com

Hosts the [MTA-STS](https://datatracker.ietf.org/doc/html/rfc8461) policy for `mttbrbr.com`
on GitHub Pages (deploy from branch `main`, root folder).

The policy is served at <https://mta-sts.mttbrbr.com/.well-known/mta-sts.txt>. It tells
sending mail servers to deliver to the Zoho EU MX hosts only over TLS with a valid certificate.

- `.well-known/mta-sts.txt` – the policy (CRLF line endings, kept by `.gitattributes`)
- `.nojekyll` – stops Jekyll from ignoring `.well-known`
- `CNAME` – custom domain for GitHub Pages

## Switching from `testing` to `enforce`

1. Check the TLS-RPT reports (sent to the `rua` address in `_smtp._tls`) for a while and make
   sure none of them report failures.
2. In `.well-known/mta-sts.txt` change `mode: testing` to `mode: enforce`. You can also raise
   `max_age`, for example to `604800` (1 week). Keep the CRLF line endings.
3. Commit and push to `main`.
4. Update the `id` in the DNS TXT record `_mta-sts.mttbrbr.com` to a new value, for example
   today's date as `YYYYMMDD`: `v=STSv1; id=20270115`. Senders only fetch the policy again
   when the `id` changes.

Every change to the policy needs a new `id`. If the MX hosts change, update the `mx:` lines
before you change the DNS MX records.
