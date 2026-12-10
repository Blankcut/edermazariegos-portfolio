<!-- Managed by Blank Cut: written by `blankcut init` and refreshed by `blankcut sync`. Edits to this file are overwritten. -->

# Sending email — `blankcut email`

An app sends email from its own domain in one of two ways. Both cover the app's **Supabase Auth
emails** (sign-in links, invitations, password resets from the managed database), whose settings
are not reachable any other way.

## Through Blank Cut — no email account of your own

```bash
blankcut email setup <domain> --app <APP> --auth --from noreply@<domain> --name "<Brand>"
blankcut email setup <domain> --app <APP> --secret RESEND_API_KEY
blankcut email status <domain> --app <APP>
```

- The domain must be in the organization on Blank Cut with its DNS on Blank Cut
  (`blankcut domains status <domain>`; `blankcut domains transfer dns` moves the DNS of a domain
  registered elsewhere). The email records (DKIM, SPF, and a monitor-only DMARC policy if there is
  none) are written for you. Without the DNS on Blank Cut, use your own provider (below).
- The command waits for the email provider to verify the domain (usually a few minutes, up to
  `--wait`). Running it again is always safe: it picks up where it stopped and changes nothing that
  is already in place.
- `--auth` sends the app's Supabase Auth emails from `--from` as `--name`, at most `--rate-limit`
  an hour (30 by default).
- `--secret KEY` puts a sending key in the app's secret `KEY`, for the email the app sends itself
  with the Resend SDK or API (`new Resend(process.env.RESEND_API_KEY)`). `KEY` must be declared in
  `.env.example` on `main` first, like any secret, and the app reads it after its next deploy.
  The sending address in code must be at the set-up domain.
- The key can only send, and only from that domain. Nobody sees it, the agent included; `--rotate`
  replaces it.
- DNS records, SMTP settings or a secret that already hold something Blank Cut did not set are
  never overwritten without `--replace`. Overwriting another provider's DKIM record stops that
  provider sending from the domain, so ask the person before passing `--replace`.

## The client's own provider

For an email account the client already manages (their own Resend account, Postmark, SES):

```bash
blankcut email smtp --app <APP>                       # what Supabase Auth sends through now
printf '%s' "$SMTP_KEY" | blankcut email smtp set --app <APP> --host smtp.resend.com --port 465 \
  --user resend --from noreply@<domain> --name "<Brand>" --password-stdin
```

The password (for Resend, an API key restricted to the domain) is read from stdin, from
`BLANKCUT_SMTP_PASSWORD`, or from a prompt that does not echo; it goes to Supabase and nowhere
else. For email the app sends itself through that provider, set its key with
`blankcut secrets set` like any other secret.

A domain can be verified with only one Resend account at a time. If `email setup` answers that the
domain is set up in another account, use that account through `email smtp set`, or ask the Blank
Cut team about moving it.

Rules for agents:

- **The SMTP password is the person's to supply.** Have them run `email smtp set` themselves (it
  asks without echoing), or pipe it from their own shell. Never ask for it in the conversation and
  never write it to a file.
- **Never pass `--replace` without the person's go-ahead**: it can stop another email provider
  sending from the domain.
- Supabase's built-in email is for testing only (a few emails an hour). An app that invites or
  signs in real users needs one of the two setups above.
