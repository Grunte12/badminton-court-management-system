# Badminton Court Management System

A full-stack booking and venue management system for badminton courts. The app includes a Node.js/Express API, PostgreSQL/Supabase data layer, Supabase Auth, Stripe payment flows, SMTP waitlist notifications, multilingual static pages, and a Jest test suite for core API and service behavior.

This public repository is a clean portfolio version created from the active full-stack codebase. Runtime credentials are intentionally excluded and should be configured through local `.env` files, GitHub Actions secrets, or deployment-provider environment variables.

## Product Scope

- Court discovery with search by name, price, distance, and availability status
- Court detail pages with map, schedule, booking flow, equipment rental, and reviews
- Supabase-backed authentication and profile management
- Role-aware admin operations for court status and user management
- Booking lifecycle with payment handling, cancellation, refunds, and waitlist support
- Review submission with rating aggregation
- Email notification workflow for waitlist availability
- English, Thai, and Chinese locale files for user-facing text

## Architecture

```mermaid
flowchart LR
  Browser["Static HTML/CSS/JS frontend"] --> Express["Express API"]
  Express --> SupabaseAuth["Supabase Auth"]
  Express --> Postgres["PostgreSQL / Supabase DB"]
  Express --> Stripe["Stripe Payments"]
  Express --> SMTP["SMTP Email"]
  Express --> OSM["OpenStreetMap Nominatim"]
```

## Tech Stack

- Node.js and Express
- PostgreSQL with `pg`
- Supabase Auth and Supabase JS client
- Stripe Payment Intents, Checkout Sessions, refunds, and saved-card flows
- Nodemailer SMTP notifications
- Helmet, CORS, and dotenv
- Vanilla HTML/CSS/JavaScript frontend
- Leaflet maps with OpenStreetMap tiles
- Jest and Supertest

## API Areas

| Area | Routes | Purpose |
| --- | --- | --- |
| Auth | `routes/auth.js` | Register, login, profile, admin user controls |
| Courts | `routes/courts.js` | Court listing, detail, search, availability, admin status updates |
| Bookings | `routes/bookings.js` | Create bookings, payment-aware booking lifecycle, cancellations |
| Waitlist | `routes/waitlist.js` | Join waitlists and notify users when slots open |
| Reviews | `routes/reviews.js` | Create and fetch court reviews |
| Payments | `routes/payments.js` | Stripe customer, saved cards, setup intents, and payment intents |

## Local Setup

```bash
npm ci
cp .env.example .env
npm start
```

Open `http://localhost:8080`.

For database setup, review `database/schema.sql` and run it against your own PostgreSQL or Supabase project before starting the app.

## Environment Variables

Use `.env.example` as the source of truth for required configuration. Real values should live outside source control:

- Local development: `.env`
- GitHub Actions: repository secrets
- Hosted deployment: platform environment variables

Important variables include:

- `DATABASE_URL` or `DB_USER` / `DB_HOST` / `DB_NAME` / `DB_PASS` / `DB_PORT`
- `SUPABASE_URL`
- `SUPABASE_ANON_KEY`
- `SUPABASE_SERVICE_ROLE_KEY`
- `STRIPE_PUBLISHABLE_KEY`
- `STRIPE_SECRET_KEY`
- `SMTP_HOST`
- `SMTP_PORT`
- `SMTP_USER`
- `SMTP_PASS`

## Quality Checks

```bash
npm test
npm audit --omit=dev
```

The test suite mocks Supabase, Stripe, and database access where appropriate, so it can validate controller and service behavior without calling live providers.

## Public Repo Security Notes

- No production `.env` file is included
- No service-role key, database password, SMTP credential, or Stripe secret is committed
- `.env.example` contains placeholders only
- Provider credentials should be rotated if they were ever committed in an older private repository or shared elsewhere
- The public repository starts from a clean Git history so old private commits are not exposed

## Future Improvements

- Add deployment-specific documentation for Render, Railway, or Supabase Edge deployment
- Add an API reference generated from route definitions
- Replace some static frontend scripts with a more modular frontend build
- Add end-to-end browser tests for booking and admin flows
- Add server-side rate limiting around auth, booking, and payment endpoints
