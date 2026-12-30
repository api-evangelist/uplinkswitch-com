# UplinkSwitch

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

UplinkSwitch is an AI API gateway: one prepaid API key and one base URL (https://api.uplinkswitch.com/v1) reach chat models from Anthropic, OpenAI, Google, xAI, DeepSeek, Qwen, Kimi, GLM and MiniMax, plus image, video, speech and 3D models, through the OpenAI, Anthropic and Gemini SDK formats. It sells most models below the developers' list prices and adds automatic failover, routing, caching, guardrails, spend caps, an MCP gateway, signed per-request receipts and monthly statements, and a public price index. Tools such as Claude Code and Cursor work by changing the base URL and key.

**Areas:** Company · AI Gateway · Large Language Models · Generative AI · LLM Routing · OpenAI Compatible · Anthropic Compatible · Model Context Protocol

## UplinkSwitch on APIs.io

Everything profiled for UplinkSwitch is published on APIs.io rather than in this repository. Start at the provider page — **[apis.io/providers/uplinkswitch-com/](https://apis.io/providers/uplinkswitch-com/)** — or go straight to one of the APIs or properties below.

### APIs (20)

- [UplinkSwitch Audio API](https://apis.io/apis/uplinkswitch-com/uplinkswitch-com-audio-api/) — Speech to text: transcription and translation into English.
- [UplinkSwitch Balance API](https://apis.io/apis/uplinkswitch-com/uplinkswitch-com-balance-api/) — The account's available balance, read by any of its keys.
- [UplinkSwitch Batch API](https://apis.io/apis/uplinkswitch-com/uplinkswitch-com-batch-api/) — Batch API: upload a JSONL file of requests, run it within 24 hours, download the answers.
- [UplinkSwitch Chat API](https://apis.io/apis/uplinkswitch-com/uplinkswitch-com-chat-api/) — Model requests in the OpenAI, Anthropic and Gemini wire formats.
- [UplinkSwitch Exports API](https://apis.io/apis/uplinkswitch-com/uplinkswitch-com-exports-api/) — Log export: every request, host-free, to your own webhook, Langfuse or any OpenTelemetry (OTLP/HTTP) backend. An admin key or a console sign-in.
- [UplinkSwitch Guardrails API](https://apis.io/apis/uplinkswitch-com/uplinkswitch-com-guardrails-api/) — Opt-in checks on your own traffic: blocked patterns, prompt injection detection and a tool policy, per key or as the organization's default.
- [UplinkSwitch Invoices API](https://apis.io/apis/uplinkswitch-com/uplinkswitch-com-invoices-api/) — Invoices: a PDF per credited top-up, numbered INV-<year>-<n> per organization, with the billing details the organization saved. An admin key or a console…
- [UplinkSwitch Keys API](https://apis.io/apis/uplinkswitch-com/uplinkswitch-com-keys-api/) — The key API: hand out keys that each carry their own prepaid budget, and manage them with an admin key.
- [UplinkSwitch MCP API](https://apis.io/apis/uplinkswitch-com/uplinkswitch-com-mcp-api/) — The organization MCP gateway: your MCP servers behind one endpoint, on your API key.
- [UplinkSwitch Media API](https://apis.io/apis/uplinkswitch-com/uplinkswitch-com-media-api/) — Images, video, speech and 3D.
- [UplinkSwitch Meta API](https://apis.io/apis/uplinkswitch-com/uplinkswitch-com-meta-api/) — This document.
- [UplinkSwitch Models API](https://apis.io/apis/uplinkswitch-com/uplinkswitch-com-models-api/) — What a key can call, and the public catalog with prices.
- [UplinkSwitch Presets API](https://apis.io/apis/uplinkswitch-com/uplinkswitch-com-presets-api/) — Saved presets: a model, fallbacks, params, a system prompt and tools under one name, called as `model: "@preset/<name>"`.
- [UplinkSwitch Pricing API](https://apis.io/apis/uplinkswitch-com/uplinkswitch-com-pricing-api/) — Cost before sending.
- [UplinkSwitch Receipts API](https://apis.io/apis/uplinkswitch-com/uplinkswitch-com-receipts-api/) — What a finished request cost, and the signed proof of it.
- [UplinkSwitch Search API](https://apis.io/apis/uplinkswitch-com/uplinkswitch-com-search-api/) — Web search on its own: the chat tools' web_search as one request, billed per search.
- [UplinkSwitch Sessions API](https://apis.io/apis/uplinkswitch-com/uplinkswitch-com-sessions-api/) — Session traces: requests grouped by the x-session-id they carried, and the usage log as CSV. An admin key or a console sign-in.
- [UplinkSwitch Sign In API](https://apis.io/apis/uplinkswitch-com/uplinkswitch-com-sign-in-api/) — Sign in with UplinkSwitch: an app gets a key for its user through OAuth with PKCE.
- [UplinkSwitch Status API](https://apis.io/apis/uplinkswitch-com/uplinkswitch-com-status-api/) — Public feeds: service status with 90 days of incidents, status emails by subscription, and the daily real-model check.
- [UplinkSwitch Webhooks API](https://apis.io/apis/uplinkswitch-com/uplinkswitch-com-webhooks-api/) — Account-event webhooks: balance.low, balance.empty, key.budget_reached, key.limit_reached, topup.credited, payment.failed, incident.opened and…

### Published properties

Each property below is a page on APIs.io carrying the machine-readable artifact and what it says.

#### AsyncAPI (1)

Event-driven and webhook contracts.

- [Uplinkswitch Com Webhooks](https://apis.io/asyncapis/uplinkswitch-com/uplinkswitch-com-webhooks/)

#### Agentic access (1)

Which operations an agent can call, which act, and which need a human in the loop.

- [UplinkSwitch Agentic Access](https://apis.io/agentic-access/uplinkswitch-com/uplinkswitch-com-agentic-access/)

#### JSON Schema (49)

The data models the API reads and writes.

- [AuthKeyExchange](https://apis.io/schemas/uplinkswitch-com/uplinkswitch-com-auth-key-exchange/)
- [AuthKeyExchanged](https://apis.io/schemas/uplinkswitch-com/uplinkswitch-com-auth-key-exchanged/)
- [Batch](https://apis.io/schemas/uplinkswitch-com/uplinkswitch-com-batch/)
- [BatchFile](https://apis.io/schemas/uplinkswitch-com/uplinkswitch-com-batch-file/)
- [BillingDetails](https://apis.io/schemas/uplinkswitch-com/uplinkswitch-com-billing-details/)
- [Catalog](https://apis.io/schemas/uplinkswitch-com/uplinkswitch-com-catalog/)
- [ChatCompletionRequest](https://apis.io/schemas/uplinkswitch-com/uplinkswitch-com-chat-completion-request/)
- [EstimateRequest](https://apis.io/schemas/uplinkswitch-com/uplinkswitch-com-estimate-request/)
- [EstimateResponse](https://apis.io/schemas/uplinkswitch-com/uplinkswitch-com-estimate-response/)
- [ExportCreate](https://apis.io/schemas/uplinkswitch-com/uplinkswitch-com-export-create/)
- [ExportDestination](https://apis.io/schemas/uplinkswitch-com/uplinkswitch-com-export-destination/)
- [ExportDestinationDetail](https://apis.io/schemas/uplinkswitch-com/uplinkswitch-com-export-destination-detail/)
- [ExportPatch](https://apis.io/schemas/uplinkswitch-com/uplinkswitch-com-export-patch/)
- [Generation](https://apis.io/schemas/uplinkswitch-com/uplinkswitch-com-generation/)
- [GenerationList](https://apis.io/schemas/uplinkswitch-com/uplinkswitch-com-generation-list/)
- [GenerationQuote](https://apis.io/schemas/uplinkswitch-com/uplinkswitch-com-generation-quote/)
- [GenerationRequest](https://apis.io/schemas/uplinkswitch-com/uplinkswitch-com-generation-request/)
- [Guardrails](https://apis.io/schemas/uplinkswitch-com/uplinkswitch-com-guardrails/)
- [GuardrailsEnvelope](https://apis.io/schemas/uplinkswitch-com/uplinkswitch-com-guardrails-envelope/)
- [ImageGenerationRequest](https://apis.io/schemas/uplinkswitch-com/uplinkswitch-com-image-generation-request/)
- [ImageGenerationResponse](https://apis.io/schemas/uplinkswitch-com/uplinkswitch-com-image-generation-response/)
- [Invoice](https://apis.io/schemas/uplinkswitch-com/uplinkswitch-com-invoice/)
- [KeyCreate](https://apis.io/schemas/uplinkswitch-com/uplinkswitch-com-key-create/)
- [KeyPatch](https://apis.io/schemas/uplinkswitch-com/uplinkswitch-com-key-patch/)
- [McpCallList](https://apis.io/schemas/uplinkswitch-com/uplinkswitch-com-mcp-call-list/)
- …and 24 more published on APIs.io

#### JSON-LD (1)

Linked-data contexts for the provider's vocabulary.

- [Uplinkswitch Com Context](https://apis.io/jsonld/uplinkswitch-com/uplinkswitch-com-context/)

#### Overlays (1)

OpenAPI overlays, including conversational phrasing for each operation.

- [UplinkSwitch Openapi Overlay](https://apis.io/overlays/uplinkswitch-com/uplinkswitch-com-openapi-overlay/)

#### Governance rules (1)

Spectral rulesets for the provider's contracts.

- [UplinkSwitch API Rules](https://apis.io/rules/uplinkswitch-com/uplinkswitch-com-rules/)

#### Security (3)

Authentication, trust centre, and vulnerability disclosure.

- [UplinkSwitch Authentication](https://apis.io/security/uplinkswitch-com/uplinkswitch-com-authentication/)
- [UplinkSwitch Domain Security](https://apis.io/security/uplinkswitch-com/uplinkswitch-com-domain-security/)
- [UplinkSwitch Vulnerability Disclosure](https://apis.io/security/uplinkswitch-com/uplinkswitch-com-vulnerability-disclosure/)

#### Plans and pricing (1)

Published plans, tiers and prices.

- [UplinkSwitch Plans Pricing](https://apis.io/plans/uplinkswitch-com/uplinkswitch-com-plans-pricing/)

#### Rate limits (1)

Published request limits.

- [UplinkSwitch Rate Limits](https://apis.io/rate-limits/uplinkswitch-com/uplinkswitch-com-rate-limits/)

## Where to find this API

Links to the company's own pages. This repository publishes no copy of their specifications — the canonical document is theirs and lives at the URLs below.

- [Website](https://uplinkswitch.ai/)
- [Documentation](https://uplinkswitch.ai/guides)
- [Getting started](https://uplinkswitch.ai/what-is-uplinkswitch)
- [Pricing](https://uplinkswitch.ai/pricing-index)
- [Sign up](https://uplinkswitch.ai/console)
- [Support](https://uplinkswitch.ai/support)
- [Changelog](https://uplinkswitch.ai/changelog)
- [Blog](https://uplinkswitch.ai/blog)
- [Trust centre](https://uplinkswitch.ai/trust)
- [Terms of service](https://uplinkswitch.ai/terms)
- [Privacy policy](https://uplinkswitch.ai/privacy)
- [GitHub](https://github.com/uplinkswitch)
- [Status](https://uplinkswitch.ai/status)

## API Evangelist rating

**Kin Score 67.2** — exemplar · rubric 0.45.0 · scored 2026-12-30

| Facet | Score |
|---|---|
| Discoverability | 83.3 |
| Contract quality | 74.3 |
| Contract governance | 22.0 |
| Operational transparency | 78.6 |
| Developer ergonomics | 55.2 |
| Access clarity | 68.1 |

**Agent readiness 45.3** — agent-ready (gated down from agent-native)

| Agent-readiness dimension | Result |
|---|---|
| Spec Presence | yes |
| Agentic Access | derived (partial credit) |
| Reversibility Documented | — |
| MCP Server | documented (partial credit) |
| Auth Clarity | bearer (partial credit) |
| Idempotency | documented (partial credit) |
| Error Semantics | verified |
| OpenAPI Examples | partial |
| Rate Limit Signal | documented (partial credit) |
| Event Surface Described | verified |
| Agent Skills | documented (partial credit) |
| Well Known Catalog | yes |
| Consent Identity | — |
| Agent Card | flavored (partial credit) |
| Dry Run Mode | — |
| Delegated Identity | — |
| Protected Resource Metadata | — |
| Dynamic Client Registration | documented (partial credit) |
| Agentic Commerce | — |
| Pagination Ratio | — |
| Operation Distinctiveness | distinct |
| MCP Tool Quality | na |
| Onboarding Descriptor | — |
| Dns Aid Index | na |
| Markdown Negotiation | na |
| Unattended Agent Grants | na |
| Oss Agent Tooling | na |
| Cli | na |
| Oss License Coverage | na |
| Usage API | yes |
| MCP Registry Listing | na |
| Model Metadata | na |
| Per Operation Cost Declared | na |
| Ratelimit Headers Declared | na |
| Billing Self Service API | na |

**Regulatory alignment 36.2** — AI & Biometrics

The rubric is published at [github.com/api-evangelist/kin-score](https://github.com/api-evangelist/kin-score). The per-check breakdown behind these numbers — which checks were earned, partial or missed — along with score history and how this provider compares to its peers, is available at [apis.io/providers/uplinkswitch-com/](https://apis.io/providers/uplinkswitch-com/).

## How this profile is made

API Evangelist profiles a company's public API surface the way a developer would find it: the website, developer portal and documentation, the specifications it publishes, its public repositories, and its pricing, status and changelog pages. From that it derives the properties above — contracts split per API, workflows, schemas, collections, governance rules, plans and rate limits — and scores them against the published [Kin Score rubric](https://github.com/api-evangelist/kin-score).

The artifacts are published on [APIs.io](https://apis.io), not in this repository. This repository is the public record for UplinkSwitch: the place to say something is wrong, missing or out of date, and to ask for a re-score or a removal.

## Open an issue

- **Something about this listing** — a wrong description, a missing API, a stale artifact or a question about the rating: [open an issue on this repository](https://github.com/api-evangelist/uplinkswitch-com/issues/new).
- **A new API, or one that is not in the catalog yet** — [submit it on APIs.io](https://apis.io/add/).
- **Anything else** — [the APIs.io inbox](https://github.com/api-search/inbox/issues/new) or [info@apievangelist.com](mailto:info@apievangelist.com).
