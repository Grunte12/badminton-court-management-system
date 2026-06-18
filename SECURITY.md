# Security Notes

This repository is a public portfolio version of a full-stack booking system.

## Secrets

Do not commit real credentials. Use `.env` locally and configure production credentials through your deployment provider or GitHub repository secrets.

Sensitive values include:

- `DATABASE_URL`
- `DB_PASS`
- `SUPABASE_SERVICE_ROLE_KEY`
- `STRIPE_SECRET_KEY`
- `SMTP_USER`
- `SMTP_PASS`

## Provider Access

The app can integrate with Supabase, Stripe, SMTP email providers, and OpenStreetMap. Public reviewers can inspect the architecture and code without needing access to the original provider accounts.

## Historical Credentials

If a credential was ever committed to another repository or shared in a private handoff, rotate or revoke it before using this public version.
