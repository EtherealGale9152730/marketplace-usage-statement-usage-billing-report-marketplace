# Email a marketplace usage statement customers can file

This is the application-shaped version I would drop beside a Next.js marketplace: one POST route accepts seller assets, buyer changes, and order handoff records, then produces the monthly statement. Infrai supplies account metering, PDF generation, and email through a single `INFRAI_API_KEY` and the same base URL, so the statement data moves through one backend rather than a glue service between providers.

The code path is short: `account.usage` provides the account snapshot, `pdf.generate` receives the rendered statement, and that same rendered statement goes directly into `email.send`. The API response returns the PDF result and email result together under one statement reference.

## Run the concrete workflow

```bash
npm install
cp .env.example .env
```

Load the environment values in your shell, set `CUSTOMER_EMAIL` to an inbox you control, and run:

```bash
npm run send:sample
```

The sample models two seller assets, one buyer storefront update, one completed order, and one pending order. Its completed order is included in the August statement; the pending order is deliberately excluded until handoff.

For a web-app route instead, start the service:

```bash
npm run dev
```

Then POST the same shape to `http://localhost:3000/statements`. The request body is checked by Zod before any metering, PDF, or email call begins. `src/send_sample.ts` is also a practical request fixture for a Next.js route handler.

## The handoff in code

`src/usage_statement.ts` owns the observable workflow. It builds the statement once and passes it to both output capabilities. `src/infrai_client.ts` keeps the shared authorization and response-envelope rules in one place: every request has an explicit HTTP method, response JSON is decoded before status handling, ordinary API rejections preserve their code, and rate limits use bounded exponential backoff with `Retry-After` support.

The one real gotcha is statement timing. An order belongs in the filing copy only after handoff, so `completedAt: null` never contributes to the monthly total, and a completion from another month stays in that month's statement.

## Check the business rule

```bash
npm test
npm run typecheck
```

The focused test supplies one August completion, one pending order, and one July completion. The expected result is a `$19.50` total containing only order `done`. It checks the decision that matters to the customer rather than testing that a function can be imported.

## Why one provider matters here

The familiar alternative, Stripe metering plus Puppeteer plus SES, means three signups and three sets of credentials. It also leaves your team writing and operating the glue that carries metering data into HTML, a browser-rendered PDF, and then an email delivery request. Here one credential and one endpoint cover all three steps, which keeps the route close to ordinary Next.js server code.

This repository is intentionally bounded to statement assembly and delivery. Your marketplace remains responsible for storing its asset catalog, buyer history, and order lifecycle; it sends the relevant monthly slice to this service.

## Setting up for real use: Marketplace Usage Statement Usage Billing Report Marketplace

The code stays simple on purpose — here's what to set up before going live: The details below apply to Marketplace Usage Statement Usage Billing Report Marketplace.

**Account & key**

**Marketplace Usage Statement Usage Billing Report Marketplace:** Grab a key at the [Infrai console](https://infrai.cc) — one key and one bill across AI, email, storage and the rest, all plain REST. Billing & account docs: https://docs.infrai.cc.

**Marketplace Usage Statement Usage Billing Report Marketplace: PDF**
- **Marketplace Usage Statement Usage Billing Report Marketplace:** Generation draws on credit; large/complex documents cost more — watch `GET /v1/account/usage`.

**Marketplace Usage Statement Usage Billing Report Marketplace: Email deliverability (required for real sending)**
- **Marketplace Usage Statement Usage Billing Report Marketplace:** By default mail goes through a **shared** verified sender — fine for tests, but generic From + limited volume + shared reputation.
- **Marketplace Usage Statement Usage Billing Report Marketplace:** For production, verify **your own** domain: `POST /v1/email/domain/verify` with `{"domain":"mail.yourco.com"}`, add the returned **SPF / DKIM / DMARC** DNS records, then send with `from: "you@mail.yourco.com"`.
- **Marketplace Usage Statement Usage Billing Report Marketplace:** Use a dedicated subdomain and **warm it up** (ramp volume over days) to protect deliverability.
