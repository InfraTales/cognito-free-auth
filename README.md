# cognito-free-auth

Sign-in for up to 10,000 monthly active users at $0, with Amazon Cognito on the Essentials plan, and a small notes API on an AWS Lambda function URL that checks every Cognito token itself.

This is the code for the InfraTales article "Sign-in for 10,000 users at $0 with Amazon Cognito" on AWS Builder Center.

## Architecture

![Cognito sign-in, tokens, and JWT checks in a Lambda function URL](docs/architecture.png)

## What you get

| Piece | What it does |
|---|---|
| Cognito user pool, Essentials plan | Email sign-up, managed login, passkeys, TOTP MFA required, no SMS anywhere |
| App client | Public client with no secret. Code grant with PKCE for managed login, `USER_AUTH` and SRP for SDK sign-in |
| Tokens | 15-minute access and ID tokens, 30-day refresh tokens with rotation, revocation on |
| Lambda function URL | Node.js 24 on arm64, capped at 2 parallel copies. Verifies access tokens with `aws-jwt-verify`, caches the signing keys, returns only the caller's notes |
| DynamoDB table | Notes keyed by the token's `sub`. Provisioned at 5 read and 5 write units, inside the always-free 25 and 25 |

## Try it without an AWS account

You need Node.js 24 and npm. Docker is only for the DynamoDB Local tests.

```bash
npm ci
npm run check
```

`npm run check` type-checks, lints, bundles the function, runs the unit and CDK template tests, and synthesizes the stack with cdk-nag. The token tests sign JWTs with keys made during the test and serve the public keys from a local HTTPS server, so they run the real `aws-jwt-verify` code with no Cognito involved.

To run the handler against a real DynamoDB engine:

```bash
docker run -d --rm -p 8014:8000 amazon/dynamodb-local:3.3.2
AWS_ENDPOINT_URL_DYNAMODB=http://localhost:8014 npm run test:int
```

## Deploy

You need a CDK-bootstrapped account. Pick a domain prefix that no other account in the Region uses, and list your app's URLs:

```bash
npm run bundle
npx cdk deploy -c domainPrefix=my-notes-4821 -c appUrls=https://app.example.com/,http://localhost:5173/
npm run smoke
```

The smoke test creates a throwaway user, sets up TOTP MFA for it, calls the API with its access token, checks that the API refuses its ID token, and deletes the user. That user counts as one monthly active user.

## Cost, and what breaks the $0

The $0 holds inside specific bounds, priced in us-east-1 from the AWS Price List
API checked on 2026-10-15: Cognito Essentials is free up to 10,000 monthly
active users per account or AWS organization, the Lambda stays inside its
always-free requests/compute, and the DynamoDB table is provisioned at 5/5
inside the always-free 25/25. It stops being $0 if you pass 10,000 MAU
($0.015 per extra MAU on Essentials), switch to the Plus plan for threat
protection ($0.020 per MAU, no free tier), send SMS for MFA or recovery, use
machine-to-machine token requests, or turn on DynamoDB point-in-time recovery.
[docs/cost.md](docs/cost.md) has the full table — re-check prices before
relying on them, since free-tier terms can change.

## When not to use this

- You expect more than 10,000 monthly active users, or need threat protection,
  SMS MFA, or machine-to-machine tokens — each starts a bill (above).
- You need point-in-time recovery on the notes table from day one; it is off
  here only to keep the stack at $0.
- Common failure modes — a user getting 401s, refresh tokens stopping,
  verification email not arriving — are covered in
  [docs/runbook.md](docs/runbook.md).

## Part of the $0-on-AWS series

Six InfraTales repos that each stay inside an AWS always-free allowance, with the
settings that would start a bill called out:

- [lambda-always-free-api](https://github.com/InfraTales/lambda-always-free-api)
- [dynamodb-always-free-design](https://github.com/InfraTales/dynamodb-always-free-design)
- **cognito-free-auth** (this repo)
- [aws-zero-spend-guardrails](https://github.com/InfraTales/aws-zero-spend-guardrails)
- [free-scheduled-workflows](https://github.com/InfraTales/free-scheduled-workflows)
- [free-tier-observability](https://github.com/InfraTales/free-tier-observability)

The allowances are per account/Region and shared, so running several of these in
one account means adding their usage together — each repo's `docs/cost.md` states
what it consumes.

## Clean up

The user pool and the table have deletion protection, so `npm run destroy` leaves them in place on purpose. [docs/runbook.md](docs/runbook.md) has the steps to remove them.

## More

- [docs/security.md](docs/security.md): what each setting protects against, and what it doesn't
- [docs/cost.md](docs/cost.md): what stays free, and the settings that start a bill
- [docs/runbook.md](docs/runbook.md): deploy, rotate, debug and remove

Licensed MIT-0. Created by [Rahul Ladumor](https://rahulladumor.com) / [InfraTales](https://github.com/InfraTales), with no affiliation to AWS. More writing at [rahulladumor.com](https://rahulladumor.com).
