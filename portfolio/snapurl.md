# SnapURL — self-hostable SaaS and cloud architecture

[Application](https://app.snapurl.in/) · [Source repository](https://github.com/DhananjayThomble/URL-Shortener-App)

## Problem

Link management platforms need more than a redirect endpoint: branded domains, analytics, dynamic QR codes, permissions and integrations must work together. Self-hosters also need control over infrastructure and data.

## Solution

SnapURL is an MIT-licensed link management application with branded short links, custom slugs, expiry, password protection, smart routing, dynamic QR codes, cookieless analytics, conversion events, link-in-bio pages, team roles, scoped API keys, webhooks and a Manifest V3 Chrome extension.

## Architecture

```mermaid
flowchart TD
  UI[Next.js dashboard] --> API[NestJS / Fastify API]
  EXT[Chrome extension] --> API
  Visitor --> RED[Fastify redirect service]
  API --> Domain[Shared domain logic and contracts]
  RED --> Domain
  API --> PG[(PostgreSQL)]
  RED --> Resolver[Link resolver adapter]
  RED --> Sink[Click sink adapter]
  Resolver --> PG
  Resolver --> DDB[(DynamoDB - AWS profile)]
  Sink --> PG
  Sink --> SQS[SQS - AWS profile]
  SQS --> Worker[Background worker]
  Worker --> PG
```

The diagram is a simplified logical view; alternatives are selected by deployment profile.

| Layer | Implementation |
| --- | --- |
| Dashboard | Next.js, React, Tailwind CSS, TanStack Query |
| API and redirect | NestJS, Fastify, TypeScript |
| Shared logic | Zod contracts, domain package |
| Data and infrastructure | PostgreSQL, Drizzle, Redis, DynamoDB, SQS, Lambda, CloudFront, CDK |
| Delivery | Docker Compose, Helm, GitHub Actions |

## Engineering decisions

- Separate the latency-sensitive redirect service from dashboard operations.
- Reuse routing logic and payload contracts across application boundaries.
- Use ports and adapters to select storage, caching and event delivery by environment instead of rewriting application logic.
- Support a single-node self-hosted reference profile, a horizontally scaled Helm profile and an AWS-native serverless profile.
- Keep analytics privacy-focused without tracking cookies or storing visitor IP addresses, as documented in the project README.

## Testing and delivery

The repository documents type checking, builds, automated tests, database migrations, API and redirect smoke tests, self-hosting verification and deployment workflows. The architecture also documents remaining limitations, including the single implemented analytics-reader adapter. These checks are described from the repository; this case study is not a fresh benchmark or certification.

## Client relevance

SaaS MVP development, modular TypeScript backends, REST APIs, browser extensions, analytics pipelines, self-hosting, cloud deployment and infrastructure-as-code.

## Evidence

- [Product documentation](https://github.com/DhananjayThomble/URL-Shortener-App/blob/main/README.md)
- [Architecture and deployment profiles](https://github.com/DhananjayThomble/URL-Shortener-App/blob/main/docs/ARCHITECTURE.md)
- [Self-hosting guide](https://github.com/DhananjayThomble/URL-Shortener-App/blob/main/SELF-HOSTING.md)
- [Verification workflow](https://github.com/DhananjayThomble/URL-Shortener-App/blob/main/.github/workflows/verify.yml)

[Back to portfolio](README.md)
