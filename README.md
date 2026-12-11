# Qobuz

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

Qobuz is a French hi-res audio streaming and download platform founded in 2007 and operated by Xandrie SA. It offers lossless FLAC streaming up to 24-bit/192 kHz and a hi-res download store covering over 100 million tracks across all genres. The Qobuz REST API (v0.2) is a partner-only interface that enables third-party applications — hi-fi hardware manufacturers, DAPs, music players, and streaming integrators — to search the catalog, retrieve album and artist metadata, generate authenticated streaming URLs, manage user playlists and favorites, and process purchases from the hi-res download store. API access requires contacting Qobuz directly at api@qobuz.com to obtain an app_id and app_secret. Consumer subscription plans (Studio Solo, Studio Duo, Studio Family, Sublime) provide the underlying access entitlement; partners and integrators are subject to the Qobuz API Terms of Use governed by French law. The service is deployed across France, Germany, and Canada infrastructure nodes monitored via a public status page.

**Areas:** Music Streaming · Hi-Res Audio · FLAC · Lossless Audio · Music Downloads · Catalog Search · Streaming URLs · Music Metadata · Audiophile · France · Music

## Qobuz on APIs.io

Everything profiled for Qobuz is published on APIs.io rather than in this repository. Start at the provider page — **[apis.io/providers/qobuz/](https://apis.io/providers/qobuz/)** — or go straight to one of the APIs or properties below.

### APIs (6)

- [Qobuz Albums API](https://apis.io/apis/qobuz/qobuz-albums-api/) — Album metadata retrieval and search
- [Qobuz Artists API](https://apis.io/apis/qobuz/qobuz-artists-api/) — Artist metadata retrieval and search
- [Qobuz Authentication API](https://apis.io/apis/qobuz/qobuz-authentication-api/) — User login and session management
- [Qobuz Playlists API](https://apis.io/apis/qobuz/qobuz-playlists-api/) — Playlist retrieval and search
- [Qobuz Search API](https://apis.io/apis/qobuz/qobuz-search-api/) — Cross-catalog search across all content types
- [Qobuz Tracks API](https://apis.io/apis/qobuz/qobuz-tracks-api/) — Track metadata, streaming, and download URL generation

### Published properties

Each property below is a page on APIs.io carrying the machine-readable artifact and what it says.

#### Agentic access (1)

Which operations an agent can call, which act, and which need a human in the loop.

- [Qobuz Agentic Access](https://apis.io/agentic-access/qobuz/qobuz-agentic-access/)

#### JSON Schema (16)

The data models the API reads and writes.

- [Album](https://apis.io/schemas/qobuz/album/)
- [Artist](https://apis.io/schemas/qobuz/artist/)
- [FileUrl](https://apis.io/schemas/qobuz/file-url/)
- [Album](https://apis.io/schemas/qobuz/qobuz-album/)
- [AlbumList](https://apis.io/schemas/qobuz/qobuz-album-list/)
- [Artist](https://apis.io/schemas/qobuz/qobuz-artist/)
- [ArtistList](https://apis.io/schemas/qobuz/qobuz-artist-list/)
- [FileUrl](https://apis.io/schemas/qobuz/qobuz-file-url/)
- [LoginResponse](https://apis.io/schemas/qobuz/qobuz-login-response/)
- [Playlist](https://apis.io/schemas/qobuz/qobuz-playlist/)
- [PlaylistList](https://apis.io/schemas/qobuz/qobuz-playlist-list/)
- [SearchResults](https://apis.io/schemas/qobuz/qobuz-search-results/)
- [Track](https://apis.io/schemas/qobuz/qobuz-track/)
- [TrackList](https://apis.io/schemas/qobuz/qobuz-track-list/)
- [UserFavorites](https://apis.io/schemas/qobuz/qobuz-user-favorites/)
- [Track](https://apis.io/schemas/qobuz/track/)

#### JSON-LD (1)

Linked-data contexts for the provider's vocabulary.

- [Qobuz Context](https://apis.io/jsonld/qobuz/qobuz-context/)

#### Vocabulary (1)

The provider's domain terms, defined.

- [Qobuz API Vocabulary](https://apis.io/vocabularies/qobuz/qobuz-vocabulary/)

#### Examples (4)

Example requests and responses.

- [Album Get Response](https://apis.io/examples/qobuz/album-get-response/)
- [Track Get Response](https://apis.io/examples/qobuz/track-get-response/)
- [Track Getfileurl Response](https://apis.io/examples/qobuz/track-getfileurl-response/)
- [User Login Response](https://apis.io/examples/qobuz/user-login-response/)

#### Collections (12)

Postman and Open Collection request collections.

- [Qobuz Music Albums API](https://apis.io/collections/qobuz/open-qobuz-albums-api/)
- [Qobuz Music Albums Artists API](https://apis.io/collections/qobuz/open-qobuz-artists-api/)
- [Qobuz Music Albums Authentication API](https://apis.io/collections/qobuz/open-qobuz-authentication-api/)
- [Qobuz Music Albums Playlists API](https://apis.io/collections/qobuz/open-qobuz-playlists-api/)
- [Qobuz Music Albums Search API](https://apis.io/collections/qobuz/open-qobuz-search-api/)
- [Qobuz Music Albums Tracks API](https://apis.io/collections/qobuz/open-qobuz-tracks-api/)
- [Qobuz Music Albums API](https://apis.io/collections/qobuz/postman-qobuz-albums-api/)
- [Qobuz Music Albums Artists API](https://apis.io/collections/qobuz/postman-qobuz-artists-api/)
- [Qobuz Music Albums Authentication API](https://apis.io/collections/qobuz/postman-qobuz-authentication-api/)
- [Qobuz Music Albums Playlists API](https://apis.io/collections/qobuz/postman-qobuz-playlists-api/)
- [Qobuz Music Albums Search API](https://apis.io/collections/qobuz/postman-qobuz-search-api/)
- [Qobuz Music Albums Tracks API](https://apis.io/collections/qobuz/postman-qobuz-tracks-api/)

#### Governance rules (2)

Spectral rulesets for the provider's contracts.

- [Qobuz — jsonschema rules](https://apis.io/rules/qobuz/qobuz-jsonschema-spectral-rules/)
- [Qobuz API Rules](https://apis.io/rules/qobuz/qobuz-rules/)

#### Security (2)

Authentication, trust centre, and vulnerability disclosure.

- [Qobuz Authentication](https://apis.io/security/qobuz/qobuz-authentication/)
- [Qobuz Domain Security](https://apis.io/security/qobuz/qobuz-domain-security/)

#### Plans and pricing (1)

Published plans, tiers and prices.

- [Qobuz Plans Pricing](https://apis.io/plans/qobuz/qobuz-plans-pricing/)

#### Rate limits (1)

Published request limits.

- [Qobuz Rate Limits](https://apis.io/rate-limits/qobuz/qobuz-rate-limits/)

#### FinOps (1)

What the API costs to run, by operation.

- [Qobuz Finops](https://apis.io/finops/qobuz/qobuz-finops/)

## Where to find this API

Links to the company's own pages. This repository publishes no copy of their specifications — the canonical document is theirs and lives at the URLs below.

- [Website](https://www.qobuz.com/)
- [Documentation](https://github.com/DJDoubleD/QobuzApiSharp)
- [Pricing](https://www.qobuz.com/us-en/music/streaming/offers)
- [Blog](https://www.qobuz.com/us-en/magazine)
- [Terms of service](http://static.qobuz.com/apps/api/QobuzAPI-TermsofUse.pdf)
- [Status](https://status.qobuz.com/)

## API Evangelist rating

**Kin Score 42.9** — developing · rubric 0.30.0 · scored 2026-12-05

| Facet | Score |
|---|---|
| Discoverability | 66.1 |
| Contract quality | 65.5 |
| Contract governance | 9.8 |
| Operational transparency | 26.2 |
| Developer ergonomics | 34.5 |
| Access clarity | 42.6 |

**Agent readiness 36.5** — agent-ready

| Agent-readiness dimension | Result |
|---|---|
| Spec Presence | yes |
| Agentic Access | derived (partial credit) |
| Reversibility Documented | na |
| MCP Server | — |
| Auth Clarity | bearer (partial credit) |
| Idempotency | na |
| Error Semantics | verified |
| OpenAPI Examples | verified |
| Rate Limit Signal | derived (partial credit) |
| Event Surface Described | — |
| Agent Skills | — |
| Well Known Catalog | — |
| Consent Identity | — |
| Agent Card | — |
| Dry Run Mode | na |
| Delegated Identity | — |
| Protected Resource Metadata | — |
| Dynamic Client Registration | — |
| Agentic Commerce | — |
| Pagination Ratio | paginated |
| Operation Distinctiveness | distinct |
| MCP Tool Quality | na |
| Onboarding Descriptor | — |
| Dns Aid Index | na |
| Markdown Negotiation | na |
| Unattended Agent Grants | na |

**Regulatory alignment 14.7** — Horizontal (data, software, accessibility, platform)

The rubric is published at [github.com/api-evangelist/kin-score](https://github.com/api-evangelist/kin-score). The per-check breakdown behind these numbers — which checks were earned, partial or missed — along with score history and how this provider compares to its peers, is available at [apis.io/providers/qobuz/](https://apis.io/providers/qobuz/).

## How this profile is made

API Evangelist profiles a company's public API surface the way a developer would find it: the website, developer portal and documentation, the specifications it publishes, its public repositories, and its pricing, status and changelog pages. From that it derives the properties above — contracts split per API, workflows, schemas, collections, governance rules, plans and rate limits — and scores them against the published [Kin Score rubric](https://github.com/api-evangelist/kin-score).

The artifacts are published on [APIs.io](https://apis.io), not in this repository. This repository is the public record for Qobuz: the place to say something is wrong, missing or out of date, and to ask for a re-score or a removal.

## Open an issue

- **Something about this listing** — a wrong description, a missing API, a stale artifact or a question about the rating: [open an issue on this repository](https://github.com/api-evangelist/qobuz/issues/new).
- **A new API, or one that is not in the catalog yet** — [submit it on APIs.io](https://apis.io/add/).
- **Anything else** — [the APIs.io inbox](https://github.com/api-search/inbox/issues/new) or [info@apievangelist.com](mailto:info@apievangelist.com).
