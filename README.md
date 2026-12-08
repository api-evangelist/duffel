# Duffel

<!-- API-EVANGELIST-PROVENANCE:BEGIN -->
> ### About this repository
>
> **This is not our API.** This repository is an independent, third-party profile of a company's
> **publicly available** API surface, maintained by [API Evangelist](https://apievangelist.com).
> API Evangelist does not operate, host, resell, or support this company's APIs, and is not
> affiliated with or endorsed by the company unless stated on the profile.
>
> **Where the information came from.** Everything here is assembled from material a member of the
> public can reach with a browser and no credentials — the company's own website, developer portal
> and documentation, the specifications it publishes for public use (OpenAPI, AsyncAPI, JSON Schema,
> `apis.json`, `llms.txt` and similar), its public repositories, and its public status, pricing and
> changelog pages. **Nothing here is obtained by breaching a system, defeating an access control, or
> using credentials of any kind.**
>
> **The rating is an independent assessment.** The Kin Score and Agent Readiness rating are
> independently calculated scores of a company's *public* API artifacts, produced by API Evangelist
> against a published rubric. They are not certifications, endorsements, security assessments, or
> audits, and they score published artifacts — not the quality, safety, or security of the software.
>
> **Corrections, re-scores, and removal are free.** No partnership, contract, or purchase is
> required, and you do not need to justify the request.
>
> - **Something wrong?** Open an issue on this repository, or email
>   [info@apievangelist.com](mailto:info@apievangelist.com).
> - **Published something new?** Ask for a re-score and we will re-run the rating.
> - **Want the listing taken down?** Say so and we will honor it. The profile is reduced to your
>   company name, a factual description, and a link to your own site, and the company is recorded as
>   **unrated** — never scored zero for having asked.
>
> **Response times.** Acknowledgement within **one business day**; removal or restriction within
> **two business days**; corrections and re-scores within **five business days**.
>
> **Not from the company, and here with a question?** You are welcome here — we would rather be the
> front line and point you the right way than have a good report go nowhere. What this repository
> can answer is narrow, though, so it is worth knowing who you are actually looking for:
>
> - **A question about how the API works, an account, billing, or a bug in the service** — that is
>   the company's own support, not us. We profile this API; we do not operate it and cannot see
>   your account.
> - **A bug in an open-source project we only catalog** — file it on that project's own repository.
>   This has happened with a real and correct bug report that reached us instead of the people who
>   could fix it, which helped nobody.
> - **Anything about this listing itself** — the description, the tags, the rating, a missing or
>   wrong artifact — is ours. Open an issue here.
> - **Not sure, or something general about API Evangelist or APIs.io** — open an issue on the
>   [APIs.io Inbox](https://github.com/api-search/inbox) and we will route it.
>
> **This repository contains no software, and we will never ask you to download anything.** There is
> no build, release, installer, or binary here — only text and machine-readable API descriptions, so
> there is nothing here that can be "corrupt" or need "repairing". Any issue, comment, or email
> claiming otherwise and offering a download link is not from us and is hostile. Do not follow the
> link; it is a lure. Report it to GitHub and, if you like, tell us at
> [info@apievangelist.com](mailto:info@apievangelist.com) so we can take it down.
>
> **On a security or compliance team?** Email
> [info@apievangelist.com](mailto:info@apievangelist.com) with *security* in the subject line and
> you will get a person, not a form. We will tell you exactly which public URLs this profile was
> built from so your team can see the same surface we did, and we will take the listing down on
> request while you work through it.
>
> Full detail: **[Where this data comes from](https://apievangelist.com/about/where-our-data-comes-from)**
<!-- API-EVANGELIST-PROVENANCE:END -->

Duffel provides a single REST API for selling travel - flights from 300+ airlines, 2M+ hotel properties (Stays), loyalty programmes, and merchant-of-record payments. The Duffel API exposes offer requests, offers, orders, seat maps, order changes and cancellations, payments, and Stays search-to-booking, with webhooks for asynchronous events.

**Areas:** Travel · Flights · Hotels · Booking · Payments

## Duffel on APIs.io

Everything profiled for Duffel is published on APIs.io rather than in this repository. Start at the provider page — **[apis.io/providers/duffel/](https://apis.io/providers/duffel/)** — or go straight to one of the APIs or properties below.

### APIs (10)

- [Duffel Ancillaries API](https://apis.io/apis/duffel/duffel-ancillaries-api/) — The Ancillaries API from Duffel — 2 operation(s) for ancillaries.
- [Duffel Offer Requests API](https://apis.io/apis/duffel/duffel-offer-requests-api/) — Search for flights by creating offer requests.
- [Duffel Offers API](https://apis.io/apis/duffel/duffel-offers-api/) — Flight offers returned for an offer request.
- [Duffel Order Cancellations API](https://apis.io/apis/duffel/duffel-order-cancellations-api/) — Cancel an existing order and preview refunds.
- [Duffel Order Changes API](https://apis.io/apis/duffel/duffel-order-changes-api/) — Modify an existing order.
- [Duffel Orders API](https://apis.io/apis/duffel/duffel-orders-api/) — Create and manage flight orders (bookings).
- [Duffel Payments API](https://apis.io/apis/duffel/duffel-payments-api/) — Pay for held orders.
- [Duffel Seat Maps API](https://apis.io/apis/duffel/duffel-seat-maps-api/) — Seat maps for an offer.
- [Duffel Stays API](https://apis.io/apis/duffel/duffel-stays-api/) — Accommodation search and booking.
- [Duffel Webhooks API](https://apis.io/apis/duffel/duffel-webhooks-api/) — Register endpoints to receive event notifications.

### Published properties

Each property below is a page on APIs.io carrying the machine-readable artifact and what it says.

#### AsyncAPI (1)

Event-driven and webhook contracts.

- [Duffel Webhooks](https://apis.io/asyncapis/duffel/duffel-webhooks/)

#### Agentic access (1)

Which operations an agent can call, which act, and which need a human in the loop.

- [Duffel Agentic Access](https://apis.io/agentic-access/duffel/duffel-agentic-access/)

#### JSON Schema (8)

The data models the API reads and writes.

- [CreateOfferRequest](https://apis.io/schemas/duffel/duffel-create-offer-request/)
- [CreateOrder](https://apis.io/schemas/duffel/duffel-create-order/)
- [CreatePayment](https://apis.io/schemas/duffel/duffel-create-payment/)
- [CreateWebhook](https://apis.io/schemas/duffel/duffel-create-webhook/)
- [OfferRequestResponse](https://apis.io/schemas/duffel/duffel-offer-request-response/)
- [OfferResponse](https://apis.io/schemas/duffel/duffel-offer-response/)
- [OrderResponse](https://apis.io/schemas/duffel/duffel-order-response/)
- [StaysSearch](https://apis.io/schemas/duffel/duffel-stays-search/)

#### JSON-LD (1)

Linked-data contexts for the provider's vocabulary.

- [Duffel Context](https://apis.io/jsonld/duffel/duffel-context/)

#### Collections (11)

Postman and Open Collection request collections.

- [Duffel API](https://apis.io/collections/duffel/open-duffel/)
- [Duffel Ancillaries API](https://apis.io/collections/duffel/open-duffel-ancillaries-api/)
- [Duffel Ancillaries Offer Requests API](https://apis.io/collections/duffel/open-duffel-offer-requests-api/)
- [Duffel Ancillaries Offers API](https://apis.io/collections/duffel/open-duffel-offers-api/)
- [Duffel Ancillaries Order Cancellations API](https://apis.io/collections/duffel/open-duffel-order-cancellations-api/)
- [Duffel Ancillaries Order Changes API](https://apis.io/collections/duffel/open-duffel-order-changes-api/)
- [Duffel Ancillaries Orders API](https://apis.io/collections/duffel/open-duffel-orders-api/)
- [Duffel Ancillaries Payments API](https://apis.io/collections/duffel/open-duffel-payments-api/)
- [Duffel Ancillaries Seat Maps API](https://apis.io/collections/duffel/open-duffel-seat-maps-api/)
- [Duffel Ancillaries Stays API](https://apis.io/collections/duffel/open-duffel-stays-api/)
- [Duffel Ancillaries Webhooks API](https://apis.io/collections/duffel/open-duffel-webhooks-api/)

#### Governance rules (1)

Spectral rulesets for the provider's contracts.

- [Duffel API Rules](https://apis.io/rules/duffel/duffel-rules/)

#### Security (3)

Authentication, trust centre, and vulnerability disclosure.

- [Duffel Authentication](https://apis.io/security/duffel/duffel-authentication/)
- [Duffel Domain Security](https://apis.io/security/duffel/duffel-domain-security/)
- [Duffel Vulnerability Disclosure](https://apis.io/security/duffel/duffel-vulnerability-disclosure/)

#### Plans and pricing (1)

Published plans, tiers and prices.

- [Duffel Plans Pricing](https://apis.io/plans/duffel/duffel-plans-pricing/)

#### Rate limits (1)

Published request limits.

- [Duffel Rate Limits](https://apis.io/rate-limits/duffel/duffel-rate-limits/)

#### FinOps (1)

What the API costs to run, by operation.

- [Duffel Finops](https://apis.io/finops/duffel/duffel-finops/)

## Where to find this API

Links to the company's own pages. This repository publishes no copy of their specifications — the canonical document is theirs and lives at the URLs below.

- [Website](https://duffel.com)
- [Documentation](https://duffel.com/docs)
- [Getting started](https://duffel.com/docs/guides/getting-started-with-flights)
- [Pricing](https://duffel.com/pricing)
- [Support](https://help.duffel.com)
- [Blog](https://duffel.com/blog)
- [Security](https://duffel.com/security)
- [Trust centre](https://trust.duffel.com/)
- [Terms of service](https://duffel.com/terms)
- [Privacy policy](https://duffel.com/privacy-policy)
- [GitHub](https://github.com/duffelhq)

## API Evangelist rating

**Kin Score 29.4** — thin · rubric 0.30.0 · scored 2026-12-05

| Facet | Score |
|---|---|
| Discoverability | 66.1 |
| Contract quality | 49.7 |
| Contract governance | 13.6 |
| Operational transparency | 19.0 |
| Developer ergonomics | 31.0 |
| Access clarity | 6.4 |

**Agent readiness 20.9** — agent-aware

| Agent-readiness dimension | Result |
|---|---|
| Spec Presence | yes |
| Agentic Access | derived (partial credit) |
| Reversibility Documented | documented (partial credit) |
| MCP Server | — |
| Auth Clarity | bearer (partial credit) |
| Idempotency | — |
| Error Semantics | — |
| OpenAPI Examples | — |
| Rate Limit Signal | derived (partial credit) |
| Event Surface Described | — |
| Agent Skills | — |
| Well Known Catalog | — |
| Consent Identity | — |
| Agent Card | — |
| Dry Run Mode | — |
| Delegated Identity | — |
| Protected Resource Metadata | — |
| Dynamic Client Registration | — |
| Agentic Commerce | — |
| Pagination Ratio | na |
| Operation Distinctiveness | distinct |
| MCP Tool Quality | na |
| Onboarding Descriptor | — |
| Dns Aid Index | na |
| Markdown Negotiation | na |
| Unattended Agent Grants | na |

**Regulatory alignment 16.1** — Payments

The rubric is published at [github.com/api-evangelist/kin-score](https://github.com/api-evangelist/kin-score). The per-check breakdown behind these numbers — which checks were earned, partial or missed — along with score history and how this provider compares to its peers, is available at [apis.io/providers/duffel/](https://apis.io/providers/duffel/).

## How this profile is made

API Evangelist profiles a company's public API surface the way a developer would find it: the website, developer portal and documentation, the specifications it publishes, its public repositories, and its pricing, status and changelog pages. From that it derives the properties above — contracts split per API, workflows, schemas, collections, governance rules, plans and rate limits — and scores them against the published [Kin Score rubric](https://github.com/api-evangelist/kin-score).

The artifacts are published on [APIs.io](https://apis.io), not in this repository. This repository is the public record for Duffel: the place to say something is wrong, missing or out of date, and to ask for a re-score or a removal.

## Open an issue

- **Something about this listing** — a wrong description, a missing API, a stale artifact or a question about the rating: [open an issue on this repository](https://github.com/api-evangelist/duffel/issues/new).
- **A new API, or one that is not in the catalog yet** — [submit it on APIs.io](https://apis.io/add/).
- **Anything else** — [the APIs.io inbox](https://github.com/api-search/inbox/issues/new) or [info@apievangelist.com](mailto:info@apievangelist.com).
