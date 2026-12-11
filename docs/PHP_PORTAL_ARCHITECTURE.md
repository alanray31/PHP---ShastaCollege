# PHP academic review portal architecture

## Hosting decision

The Be-Fierce production site is static S3 behind a CloudFront distribution
that is not managed by the repository's Terraform. PHP cannot execute from the
S3 origin. Changing the live distribution to add a `/professor/` behavior
would require an import or manual distribution change and could affect the
existing site.

The additive design uses `https://review.be-fierce.com/` as a regional API
Gateway HTTP API custom domain backed by a dedicated Bref PHP 8.4 FPM Lambda.
It uses the existing Be-Fierce Terraform backend and deployment workflow. The
existing Windows PHP lab is not modified or used as an origin. The Cognito
domain prefix must be confirmed available before planning.

## Authentication and authorization

- Separate Cognito user pool; the existing family/customer pool is unchanged.
- Admin-created accounts only; no public registration.
- Verified email usernames and required TOTP MFA.
- Cognito authorization-code flow with PKCE and state checking.
- API Gateway JWT authorizer protects every `/api/*` route.
- PHP also requires verified email and the `ShastaCollege-Professors` group.
- Tokens are held only in JavaScript memory; the PKCE verifier is temporary
  `sessionStorage` state, not an authentication token.
- Logout clears local tokens and requests Cognito refresh-token revocation.
  Access tokens are limited to five minutes because API Gateway does not
  immediately revoke already-issued JWTs.

User creation, address verification, group membership, and invitation delivery
are not automated by Terraform. Do not create the professor users until their
addresses are verified and the plan is approved.

## Data access

The portal reads an allowlisted source-index generated from public repositories.
Each file is pinned to a full commit ID and SHA-256 digest; the server fetches
only from `raw.githubusercontent.com` using fixed repository mappings. It
rejects arbitrary paths, files larger than 256 KiB, redirects, and content
whose digest differs from the index. The browser displays source with
`textContent`, never as executable markup.

The portal does not query AWS resources or read Terraform state. The Lambda
execution role has only log-stream and log-event write actions scoped to its
own log group. Health checks make fixed HTTPS requests to the two public sites;
CloudWatch metrics are explicitly not connected.

## Security headers and operational limits

The application returns HTTPS-only HSTS, CSP, `nosniff`, no-referrer,
frame-denial, no-store, and restrictive permissions headers. API Gateway
routes are read-only GETs, rate-limited, and use short timeouts. Source
fetching has a strict timeout and response-size bound.

## Incremental cost estimate

Planning estimate: **less than US$1/month** for up to 10,000 API requests,
two monthly active professors, less than 100 MB of logs, an already-existing
Route 53 hosted zone, and no SMS MFA. Cognito Lite/Essentials has a published
10,000-MAU free tier; API Gateway and Lambda charges depend on account free-tier
eligibility and aggregate account usage. The estimate excludes unusual
outbound data transfer, additional traffic, and any newly required hosted zone
(currently priced at US$0.50/month for the first 25 standard zones).

This is a budgetary estimate, not a quote. Recalculate in the AWS Pricing
Calculator before approval using actual request volume and account usage:
[API Gateway](https://aws.amazon.com/api-gateway/pricing/),
[Lambda](https://aws.amazon.com/lambda/pricing/),
[Cognito](https://aws.amazon.com/cognito/pricing/),
[CloudWatch](https://aws.amazon.com/cloudwatch/pricing/), and
[Route 53](https://aws.amazon.com/route53/pricing/).
