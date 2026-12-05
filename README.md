# NOIRE Backend

A Next.js and TypeScript API for looking up Korean stock quotes and handling AI chat and classification requests. The quote endpoint shows how to turn a six-digit ticker into a price, trading volume, and daily change using Korea Investment & Securities (KIS).

## Try the quote endpoint locally

With Node.js 24 and npm installed, run:

```sh
git clone https://github.com/NOIREKJ/NOIRE_backend.git
cd NOIRE_backend
npm ci
SUPABASE_URL=http://127.0.0.1:54321 SUPABASE_SERVICE_ROLE_KEY=local-placeholder npm run dev
```

In another terminal, make a request without a user session:

```sh
curl -i http://localhost:3000/api/kis/quote/005930
```

Expect HTTP 401 and `{"error":"Missing Authorization header"}`. This exercises the route locally without contacting a brokerage or signing in. The placeholder settings above are sufficient for this check.

## Request a quote from a configured instance

The server verifies the user's Supabase access token, looks up that user's linked KIS credentials, and requests price and instrument details from KIS. On success the response includes `ticker`, `name`, `currentPrice`, `change`, `changeRate`, `volume`, `high`, `low`, and `open`. The name can be empty if instrument details are unavailable.

Supply these server-side settings in an untracked local environment file or your deployment environment:

| Variable | Purpose |
| --- | --- |
| `SUPABASE_URL` | URL of your Supabase project |
| `SUPABASE_SERVICE_ROLE_KEY` | Server-side key for verifying users and accessing stored credentials |
| `ENCRYPTION_MASTER_KEY` | Base64-encoded 32-byte key used to encrypt and decrypt KIS application credentials |
| `GEMINI_API_KEY` | API key for the AI routes |

A live lookup requires a configured Supabase project with the `kis_credentials` table, a signed-in user, and a linked KIS application for that user. The repository currently ships without a database migration. On a configured instance, set `SUPABASE_ACCESS_TOKEN` in your local shell to the user's session access token and run:

```sh
curl -i -H "Authorization: Bearer ${SUPABASE_ACCESS_TOKEN}" \
  http://localhost:3000/api/kis/quote/005930
```

An authenticated request with an invalid ticker returns HTTP 400. A valid ticker with no linked credentials returns HTTP 400 with the code `KIS_NOT_CONNECTED`.

## Where to start reading

- [Quote handler](app/api/kis/quote/%5Bticker%5D/route.ts) validates input and maps the two KIS responses to one JSON object.
- [KIS authentication](app/lib/kisAuth.ts) selects the paper or live environment and manages access tokens.
- [User authentication](app/lib/auth.ts) validates the bearer token before the handler reads user-specific data.

When reporting a setup issue, include the endpoint, HTTP status, and the first step that failed. Use sample data and remove tokens, credentials, and account details.

## License

[MIT](LICENSE) © 2026 NOIREKJ.
