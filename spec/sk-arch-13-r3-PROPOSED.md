# SILO KIT — REUSABLE APPLICATION, COMMERCE & INFRASTRUCTURE PLATFORM ARCHITECTURE

**Document ID:** SK-ARCH-13  
**Version:** 13.0 — Revision 3  
**Date:** 2 December 2026  
**Status:** **PROPOSED — FOR ARCHITECTURAL REVIEW; NOT APPROVED**  
**Governance:** BDFL Founder  
**Product principle:** *Vibe it. Silo keeps it safe.*

---

# 1. Document Purpose

This document defines a unified, reusable platform architecture for Silo Kit across three major capability areas:

1. **Application Platform** — identity-aware application capabilities, channels, conversations, memory, context, agents, workflows, evidence, configuration and outbound communications.
2. **Commerce Platform** — reusable commerce capabilities for catalogue, products, pricing, tax, carts, checkout, inventory, reservations, orders, fulfilment, returns and integration with the authoritative financial engine.
3. **Infrastructure Platform** — infrastructure lifecycle, gateways, databases, storage, backups, disaster recovery, observability, networking, deployment, caching and content delivery.

The objective is to make Silo Kit a reusable platform from which independent applications can be assembled without copying core capabilities or allowing application-specific business logic to leak into the platform.

This revision also establishes a **verified-module scaffolding and repository publication requirement**:

> Once the required module set and module boundaries have been verified and approved, every required module must be created as a repository-visible skeletal implementation, with a clear README describing its purpose, responsibilities, boundaries, expected contracts, dependencies and contribution starting point. The skeletons must be pushed to their designated repositories so contributors can see the intended module map and where work should begin.

This is an architecture specification. It does not claim that any module, contract, adapter, repository, test suite or deployment described here has already been implemented.

# 2. Status, Authority and Change Control

## 2.1 Status

SK-ARCH-13 v13.0 Revision 3 is **proposed for architectural review**. It is not approved merely because it is documented here.

Approval of this document does not automatically mean that every module is implemented, tested, secure, production-ready or approved for live financial operations.

## 2.2 Source Governance

| Source | Status | Treatment in this document |
|---|---|---|
| Silo Kit v12 | Locked product vision | Preserved as the original product authority |
| Silo Kit v12.1 and v12.1.2 | Locked engineering refinements | Preserved; this document must not silently replace them |
| Silo Kit v12.2 | Proposed application-platform expansion | Incorporated as a proposal only |
| SK-COM-ARCH-001 v1.0.0 | Proposed Commerce architecture | Incorporated as a proposal only |
| SK-ARCH-13 v13.0 Rev 3 | Proposed unified architecture | Consolidates the proposed direction for review |

Where a proposal conflicts with a locked invariant, the locked invariant prevails unless a formally approved change is made through the applicable version and decision process.

## 2.3 Change-Control Rules

- No locked decision may be silently changed, weakened or removed.
- Each material architectural decision must have an ADR or an explicit decision record.
- Proposed, approved, implemented, tested and production-verified are separate states.
- A module's existence in a repository is not evidence that its contracts or implementation are complete.
- A README or skeleton must not imply production readiness.
- Changes to financial authority, isolation, authorization, auditability, recovery or deployment safety require explicit review.
- Compatibility with earlier Silo Kit versions remains **OPEN** until demonstrated through tests and migration evidence.

# 3. Architectural Objectives

Silo Kit must:

- Provide reusable capabilities that can be adopted by multiple independent applications.
- Preserve strict Person, Persona, Silo and Hub boundaries.
- Keep authorization, audit, financial correctness and tenant isolation under explicit platform authority.
- Expose framework-neutral contracts and provider-neutral ports wherever practical.
- Keep provider-specific behavior inside adapters or declared optional extensions.
- Support multiple channels and application experiences without coupling business domains to a single transport.
- Support commerce without introducing a second financial ledger or wallet authority.
- Support public and private caching without exposing tenant-private or authenticated data through shared caches.
- Support outbound communications, reusable delivery infrastructure and governed templates.
- Support self-hosted and cloud infrastructure through replaceable provider adapters.
- Make module ownership, dependencies, repository boundaries and contribution starting points visible.
- Enable adoption by FAKA iAction, Rankini and a second unrelated adopter to validate genuine reuse.

# 4. Non-Goals and Explicit Exclusions

This architecture does not:

- Make every adopter use every module.
- Require multiple infrastructure providers to be deployed simultaneously.
- Make Redis, Valkey, a CDN or an edge cache an authoritative data store.
- Make `module-channels` responsible for all outbound communications.
- Allow a template engine to execute arbitrary application code.
- Make commerce modules responsible for ledger, wallet, escrow or payment settlement authority.
- Turn the platform into a single monolithic application with shared business tables.
- Permit module discovery to bypass authorization.
- Treat a generated module skeleton as a completed implementation.
- Approve FAKA iAction or Rankini application-specific business rules as Silo Kit core.
- Claim high availability, disaster recovery objectives or production readiness without successful tests and drills.

# 5. Foundational Invariants

The following invariants remain mandatory.

## 5.1 Identity and Isolation

- **PERSON** represents the human or legal actor.
- **PERSONA** represents an actor's active role or presentation in a context.
- **SILO** is the isolation boundary for tenant-owned data and operations.
- A **HUB** is the trusted routing and coordination context; it is not a tenant data store and must not become a place for orders, money or wallets.
- Every tenant-owned operation must be routed through a trusted Silo context.
- A module must not infer tenant identity from untrusted request parameters.
- Tenant-owned records and cache entries must be scoped to the resolved Silo.
- Cross-Silo access must be explicitly authorized and audited.

## 5.2 Core Authority

- Policy is the deny-by-default authorization authority.
- Audit is append-only and tamper-evident.
- The financial engine is the sole authority for Ledger, Wallet, Escrow, payment execution state, verification, reconciliation, refunds, payouts and settlement.
- Wallet balances are derived from Ledger-authoritative financial state; they are not independently editable.
- Financial posting uses atomic double-entry rules.
- Escrow has an explicit state machine.
- Idempotency protects operations that may be retried.
- Domain events and the transactional Outbox provide durable integration.
- Critical decisions must be durable and replayable where required.
- Gate-1 deletion remains a defined platform lifecycle control.
- Immediate revocation applies to money and administrative access.
- Hub-scoped idempotency is preserved.
- Reversal and chargeback recovery are explicit financial concerns.
- Refund, withdrawal and unallocated-funds handling require evidence and reconciliation.

## 5.3 Security and Code Safety

- **Never Raw** remains a platform principle: untrusted input must not flow into sensitive execution contexts without the required validation, encoding, policy and boundary controls.
- Sniffer Dog provides layered detection and security checks; it does not replace Policy or authorization.
- Self-host operator authority is distinct from application and tenant authority.
- Live Agent and Deployment Controller actions require approval gates appropriate to their risk.
- Secrets must not be stored in ordinary application data, logs, cache entries or source code.
- Security controls must be enforced server-side; UI visibility is not authorization.

## 5.4 Module and Import Rules

- Application code lives under `src/MyApp/`.
- The One Import Rule is preserved: application code imports only `silokit/module-core` as its platform entry point.
- Modules communicate through canonical contracts, registered capabilities and supported events, not by reaching into another module's private implementation.
- Framework-neutral contracts remain separate from framework-specific adapters.
- There must be one canonical owner for each contract.
- Module Registry, Adapter Registry and Capability Registry are distinct concerns.
- Module discovery never grants permission to invoke a capability.

# 6. High-Level Architecture

The platform is structured into three architectural layers.

## 6.1 Core Authority Layer

The core layer provides the trusted platform boundary:

- Identity and Person/Persona/Silo context.
- Trusted Hub-to-Silo routing.
- Policy and authorization.
- Audit.
- Module, adapter and capability registries.
- Transaction and idempotency primitives.
- Domain event and Outbox infrastructure.
- Database access enforcement and tenant routing.
- Capability invocation and platform boundary enforcement.
- Recovery and critical-decision durability.

Core owns platform authority. It must not absorb every application domain.

## 6.2 Reusable Module Layer

Modules implement bounded capabilities and own their domain behavior and data. Each module:

- Has a documented purpose and explicit ownership.
- Exposes contracts rather than private internals.
- Declares dependencies and required capabilities.
- Enforces Silo boundaries.
- Emits documented domain events.
- Uses Policy for authorization and Audit for required evidence.
- Does not create competing platform authorities.

## 6.3 Adapter and Runtime Layer

Adapters connect contracts to concrete providers, frameworks, channels and infrastructure:

- Redis and Valkey.
- Fastly, Cloudflare, CloudFront and Nginx.
- Email, SMS, WhatsApp, Telegram, push and voice providers.
- Cloud and hosting providers.
- Database engines and object storage.
- Payment, tax, identity and other external services.

Provider-specific behavior must remain behind adapter interfaces where practical. Optional provider features must be declared as capabilities rather than assumed to exist everywhere.

# 7. Registries and Discovery

## 7.1 Module Registry

Records installed modules, versions, declared contracts, dependencies, lifecycle state and compatibility.

## 7.2 Adapter Registry

Records available adapter implementations, supported capabilities, configuration requirements, health and compatibility.

## 7.3 Capability Registry and Discovery

Exposes discoverable operations and their contract descriptions. Discovery is descriptive, not an authorization grant. Every invocation must still pass Policy, identity, Silo and audit requirements.

## 7.4 Registry Integrity

- Registry changes are authorized and audited.
- A module cannot self-authorize privileged capabilities by editing its own declaration.
- Version and compatibility metadata must be validated.
- Missing, incompatible or unhealthy adapters must fail safely.
- Runtime selection must not silently fall back to an adapter with weaker security or data guarantees.

# 8. Application Platform

## 8.1 `module-channels` — Inbound Interaction Channels

**Purpose:** Receive and normalize inbound interactions from supported channels.

Responsibilities:

- Channel connection lifecycle and inbound webhooks.
- Inbound message normalization.
- Channel identity and session association.
- Transport-specific verification and signature validation.
- Inbound attachments and metadata handling.
- Channel delivery receipts where applicable.
- Mapping inbound events into application conversation or workflow contracts.

Boundaries:

- Does not own outbound communication orchestration.
- Does not own application business decisions.
- Does not grant access to a Silo based only on a channel identifier.
- Does not own conversation memory or agent reasoning.

## 8.2 `module-conversation`

**Purpose:** Manage conversation threads, messages, participants and conversation lifecycle.

Responsibilities:

- Conversation and message records.
- Participant and channel association.
- Conversation state and retention policy integration.
- Message ordering and idempotent ingestion.
- Conversation events and retrieval contracts.

Boundaries:

- Does not independently authorize access.
- Does not become the long-term memory authority.
- Does not send outbound communications directly through provider-specific SDKs.

## 8.3 `module-memory`

**Purpose:** Manage governed, durable memory associated with approved Person, Persona, Silo or application scopes.

Responsibilities:

- Memory records, provenance and lifecycle.
- Scope-aware retrieval and update.
- Retention, correction and deletion workflows.
- Memory access audit and policy enforcement.
- Memory classification and source references.

Boundaries:

- Memory is not a substitute for authoritative business records.
- Memory retrieval must respect Silo and authorization boundaries.
- Sensitive information must follow applicable policy and retention rules.

## 8.4 `module-context`

**Purpose:** Assemble bounded context for applications, agents and workflows.

Responsibilities:

- Context composition from authorized sources.
- Context provenance and freshness metadata.
- Scope and token-budget controls.
- Source ranking and filtering.
- Context snapshots where durable replay is required.

Boundaries:

- Context assembly does not grant data access.
- Source permissions remain authoritative.
- Context must not silently merge data across Silos.

## 8.5 `module-agent`

**Purpose:** Provide governed agent execution and capability invocation.

Responsibilities:

- Agent definitions and lifecycle.
- Tool/capability invocation through registries.
- Approval gates and human handoff.
- Execution limits, budgets and policy checks.
- Traceable inputs, outputs and decisions.
- Safe failure and interruption.

Boundaries:

- Agents do not bypass Policy.
- Agents do not directly mutate another module's private tables.
- High-risk actions require explicit approval.
- An agent is not itself a source of truth for financial or operational state.

## 8.6 `module-workflow`

**Purpose:** Provide general application workflow orchestration.

Responsibilities:

- Workflow definitions and versioning.
- Durable workflow state.
- Step execution, retries and compensation.
- Human approval steps.
- Workflow observability and replay.

Workflow ownership boundaries:

- `module-workflow`: general application workflows.
- `module-deploy`: software deployment and migration lifecycle.
- `module-infrastructure`: infrastructure resource lifecycle.
- `module-disaster-recovery`: recovery orchestration.
- `module-ecommerce`: commerce domain workflows.
- Financial engine: financial state transitions.

These are bounded owners, not competing generic workflow engines.

## 8.7 `module-evidence`

**Purpose:** Store and associate evidence required to support decisions, compliance, disputes and operational actions.

Responsibilities:

- Evidence references and metadata.
- Provenance, timestamps and integrity information.
- Evidence retention and access controls.
- Links to audit events and domain records.
- Evidence lifecycle and export contracts.

Boundaries:

- Evidence storage does not replace the authoritative record in the owning domain.
- Evidence access is policy-controlled and audited.

## 8.8 `module-configuration`

**Purpose:** Manage versioned, scoped application and platform configuration.

Responsibilities:

- Configuration schemas and validation.
- Global, application and Silo-scoped configuration.
- Secret references (not secret-value duplication).
- Change history, approvals and rollout.
- Configuration versioning and rollback.

Boundaries:

- Configuration cannot weaken core security invariants.
- Secrets belong in a dedicated secret-management system.
- Configuration changes affecting privileged behavior require appropriate authorization and audit.

## 8.9 `module-communications` — Outbound Communication Orchestration

**Purpose:** Provide a reusable, provider-neutral service for sending, scheduling, tracking and governing outbound communications.

It is deliberately separate from `module-channels`: inbound channel interaction and outbound communication delivery are related but distinct responsibilities.

Responsibilities:

- Outbound communication requests and durable delivery jobs.
- Provider routing and adapter selection.
- Email, SMS, WhatsApp, Telegram, push, voice, in-app notification and webhook delivery, subject to adapter availability.
- Scheduling, retries, rate limits and delivery windows.
- Idempotency and duplicate suppression.
- Provider callbacks, delivery receipts and status reconciliation.
- Communication history and delivery evidence.
- Recipient preferences, consent and suppression enforcement.
- Transactional, operational and marketing communication classification.
- Locale, timezone and recipient-specific delivery preferences.
- Delivery reporting and operational metrics.

Communication categories:

1. **Transactional:** receipts, order confirmations, payment or account notices and other messages required to complete a user-requested transaction or service.
2. **Operational:** service status, security, infrastructure, maintenance and operational notices.
3. **Marketing:** promotional or campaign communications requiring applicable consent, opt-out and suppression controls.

The category must be explicit on every communication request. Marketing must not be disguised as transactional. Consent and suppression rules must be evaluated before dispatch, and relevant decisions must be recorded.

### 8.9.1 Communication Templates

Templates are an initial bounded domain within `module-communications`, not a separate module at this stage.

Template capabilities:

- HTML and plain-text email.
- SMS and messaging-channel templates.
- Push and in-app notification templates.
- Locale and language variants.
- Versioning and immutable published versions.
- Typed variable schemas and required-variable validation.
- Conditional sections using a constrained template language.
- Preview, test-send and rendering validation.
- Draft, review, approval, publication, retirement and rollback lifecycle.
- Application branding and controlled inheritance.
- Per-channel length and formatting validation.
- Template ownership and access controls.
- Template usage and delivery traceability.

Security requirements:

- No arbitrary code execution.
- No unrestricted template access to runtime objects, secrets or database services.
- Escaped output by default, with explicitly governed safe-format exceptions.
- Typed variables and schema validation.
- Approval for production publication where required.
- Secrets and credentials must never be template variables.
- Rendering must be deterministic for a given published version and input payload.

Ownership:

- Silo Kit owns platform security and platform infrastructure alert templates.
- Commerce integration supplies commerce event data and default transactional template contracts; the adopting application owns its customer-facing wording and brand.
- FAKA owns creator, seller and marketplace-specific communications and branding.
- Rankini owns marshal, rank, passenger and Rankini-specific communication content.
- Each application owns its marketing campaigns and marketing templates.
- The shared engine, provider adapters, delivery lifecycle and common template runtime belong to Silo Kit.

A template's existence does not authorize a communication. The communication request must still pass recipient, consent, suppression, Silo, Policy and classification checks.

# 9. Commerce Platform

## 9.1 `module-ecommerce`

**Purpose:** Provide reusable commerce domain capabilities while delegating all financial authority to the platform financial engine.

Logical domains:

- Catalogue.
- Product.
- Category.
- Pricing.
- Tax.
- Cart.
- Checkout.
- Inventory.
- Reservation.
- Order.
- Fulfilment.
- Returns.
- Financial integration.
- Commerce events and recovery.

The logical domains may initially be implemented within one module/repository boundary if that is the verified implementation plan. Their contracts and state ownership must nevertheless remain explicit.

## 9.2 Financial Authority Boundary

The financial engine remains the sole authority for:

- Ledger posting.
- Wallet balances.
- Escrow.
- Payment execution state.
- Payment verification and reconciliation.
- Refund execution and posting.
- Payouts and settlement.
- Financial reversals and chargeback recovery.

`module-ecommerce` may request financial operations and consume financial events, but it must not create a competing ledger, wallet, escrow or payment authority.

## 9.3 Independent State Machines

Separate state machines are required for:

- Cart.
- Checkout.
- Order.
- Payment orchestration reference.
- Inventory reservation.
- Fulfilment.
- Return.
- Refund request and financial refund execution.

A commerce state must not be inferred solely from a related entity's state.

## 9.4 Checkout and Distributed Operations

Checkout may span the commerce database and external providers. It therefore requires:

- Durable orchestration.
- Transactional Outbox.
- Idempotency keys.
- Explicit timeouts.
- Retry policy.
- Compensation where safe.
- Late-result handling.
- Reconciliation.
- Evidence for irreversible transitions.

No distributed transaction assumption may be made across an external provider and the local database.

## 9.5 Inventory

- One authoritative inventory aggregate per defined stock scope.
- Concurrency-safe reservation and release.
- Reserved quantity is not independently editable.
- Negative inventory is disabled by default.
- Inventory availability shown from cache must be revalidated during checkout.
- Late payment and reservation expiry behavior must be explicitly handled.

## 9.6 Reservations and Payment Races

- Reservation and payment transitions must support a single-winner outcome.
- Late payment after reservation expiry must have a defined resolution.
- Duplicate provider callbacks must be idempotent.
- Reservation state and financial state must not be collapsed into one state machine.

## 9.7 Pricing and Tax Snapshots

Order/checkout snapshots must preserve:

- Currency.
- Price basis.
- Quantity.
- Discounts and their basis.
- Shipping or service charges.
- Tax jurisdiction.
- Tax rate and treatment.
- Tax calculation basis.
- Precision and rounding method.
- Effective dates and supporting evidence where applicable.

Tax adapters must declare supported jurisdictions, treatments, precision, rounding and evidence semantics.

## 9.8 Returns and Refunds

Return approval, receipt, inspection, stock disposition and financial refund are separate transitions. A return must not automatically imply that a refund has been executed. Refund execution remains under the financial engine.

## 9.9 Initial Commerce Defaults Proposed for Validation

- PostgreSQL-first.
- One seller per cart.
- Negative inventory disabled.
- Configurable reservation period, initially five minutes as a proposed default.
- SKU uniqueness scope to be confirmed; proposed initial scope is within a Silo.
- Guest checkout deferred.
- Multi-seller carts, advanced warehouse management, advanced promotions and service commerce deferred until separately specified.

These are proposed defaults, not immutable platform truths.

# 10. Infrastructure Platform

## 10.1 `module-infrastructure`

**Purpose:** Model and orchestrate infrastructure resources and their lifecycle.

Responsibilities:

- Resource inventory and desired state.
- Provisioning and deprovisioning orchestration.
- Infrastructure capability declarations.
- Provider-neutral resource contracts.
- Infrastructure lifecycle events.
- Operator-facing resource status.

Boundaries:

- Does not own software deployment/migration lifecycle.
- Does not own disaster-recovery policy or recovery execution.
- Does not bypass operator authority or approval gates.

## 10.2 `module-gateway`

**Purpose:** Provide gateway and ingress abstractions for application and tenant traffic.

Responsibilities:

- Route and upstream configuration contracts.
- Gateway policy integration.
- Configuration generation and validation.
- Safe publication and reload.
- Health checks and last-known-good rollback.
- Route and gateway observability.

Provider- or product-specific gateway configuration stays in adapters.

## 10.3 `module-database`

**Purpose:** Provide database provisioning, routing and lifecycle integration.

Responsibilities:

- Database resource contracts.
- Connection and routing metadata.
- Migration coordination interfaces.
- Health and capacity metadata.
- Backup integration.
- Provider-specific database adapters.

It must not bypass the platform's tenant routing and access enforcement.

## 10.4 `module-storage`

**Purpose:** Provide provider-neutral object and file storage capabilities.

Responsibilities:

- Object and file storage contracts.
- Upload/download authorization integration.
- Metadata and lifecycle.
- Retention and deletion policy integration.
- Storage adapter selection.
- Integrity metadata and evidence references.

S3-compatible object storage is a supported adapter direction, not a hard-coded assumption in domain modules.

## 10.5 `module-backup`

**Purpose:** Coordinate backup creation, retention, verification and restore-point inventory.

Responsibilities:

- Backup policy and schedules.
- Database and object-storage backup coordination.
- Encryption and key-reference requirements.
- Backup integrity verification.
- Restore-point catalogues.
- Retention and deletion.
- Restore testing evidence.

Encryption keys must be recoverable independently of the server being backed up. Key material must not exist only on the source server or only in a repository. Use an appropriately secured, access-controlled and independently recoverable key-management or secret-management mechanism, with tested recovery procedures. Git may store encrypted configuration or references, but not plaintext decryption keys.

## 10.6 `module-disaster-recovery`

**Purpose:** Coordinate disaster-recovery planning, readiness and recovery execution.

Responsibilities:

- Recovery plans and runbooks.
- Dependency and recovery-order modelling.
- RPO/RTO targets and evidence.
- Recovery orchestration and approval.
- Failover/failback workflows.
- Recovery drills and results.
- Control-plane and data-plane recovery coordination.

Control Plane and Data Plane require separate recovery plans, with explicit dependencies between them. Recovery of the Control Plane must not assume the failed server or its local key material is available.

## 10.7 `module-observability`

**Purpose:** Provide common observability contracts and integrations.

Responsibilities:

- Structured logs.
- Metrics.
- Traces.
- Health and readiness.
- Correlation and trace identifiers.
- Alert routing integration.
- Retention and access controls.
- Operational dashboards and evidence.

Sensitive values, credentials, tokens and private content must not be emitted into telemetry.

## 10.8 `module-networking`

**Purpose:** Model and integrate network resources and policies.

Responsibilities:

- Network and subnet abstractions.
- Firewall and security-group integrations.
- DNS and certificate lifecycle integration.
- Private/public network boundaries.
- Connectivity health.
- Provider-neutral networking contracts.

## 10.9 `module-deploy`

**Purpose:** Own software deployment and migration lifecycle.

Responsibilities:

- Build and release orchestration.
- Artifact and version tracking.
- Environment promotion.
- Migration execution and validation.
- Approval gates.
- Deployment health checks.
- Rollback and release evidence.

Migration ownership remains with `module-deploy`. Infrastructure provisioning is owned by `module-infrastructure`; recovery is owned by `module-disaster-recovery`.

## 10.10 `module-cache` — Cache Abstraction and Policy

**Purpose:** Provide a provider-neutral caching capability for application, commerce and infrastructure consumers, with explicit public/private classification and invalidation semantics.

Responsibilities:

- Cache get, set, delete and invalidate contracts.
- TTL and expiration policies.
- Namespaces and tenant-aware key construction.
- Cache tags and grouped invalidation.
- Versioned cache keys.
- Cache warming.
- Stampede protection and request coalescing.
- Stale-while-revalidate and stale-if-error where policy permits.
- Cache metrics, hit/miss rates and diagnostics.
- Provider adapter selection.
- Cache policy metadata and security classification.

Initial adapter directions:

- Redis.
- Valkey.
- In-process cache for suitable local use.
- Optional reverse-proxy or edge cache integration through the content-delivery capability.

Cache rules:

- Cache is never authoritative for business state.
- A cache miss must not change business correctness.
- A stale cache entry must not authorize an operation.
- Financial balances, ledger entries and escrow state must always be read or verified through their authoritative financial interfaces.
- Inventory displayed from cache must be revalidated at checkout.
- Order state and payment state must not be decided from cached values.
- Cache keys must include the required Silo and authorization scope.
- Sensitive/private values must not be written to a shared cache without explicit policy, isolation and encryption controls.
- Cache failures must degrade safely according to the consuming domain's policy.

## 10.11 `module-content-delivery` — CDN and Edge Delivery

**Purpose:** Coordinate public content delivery and edge caching through provider-neutral contracts and adapters.

Responsibilities:

- CDN and edge-provider integration.
- Public content caching policy.
- Cache purge and invalidation.
- Surrogate keys/tags where supported.
- Static asset and image delivery integration.
- Compression and content encoding configuration.
- Geographic delivery and edge health metadata.
- Cache-control policy generation.
- Provider capability discovery.
- Optional edge security capabilities, declared separately from core delivery behavior.

Initial adapter directions:

- Fastly.
- Cloudflare.
- AWS CloudFront.
- Nginx/reverse-proxy delivery.

### Public/private boundary

- Public creator storefront pages, public catalogues, public product imagery, public landing pages and versioned static assets may be edge-cacheable where the application explicitly declares them public.
- Authenticated dashboards, tenant administration, private conversations, memory, private files and user-specific pages must be private and must not be stored in a shared public cache.
- Financial and account-sensitive information must use strict no-store or explicitly approved private-cache semantics.
- Credentials, tokens and authorization-bearing responses must never be treated as public cacheable content.
- `Authorization`, cookies, Silo identity and other relevant request dimensions must be handled correctly in cache policy and cache keys.
- A response must not become public merely because it is technically cacheable.
- Public cache eligibility must be explicit and default to denied.

### Invalidation

- Domain changes emit durable events through the Outbox.
- Consumers map those events to cache tags, keys or surrogate keys.
- For example, a product update may invalidate product detail, category listing and public storefront representations.
- Purge operations must be idempotent, observable and retryable.
- Where provider purge is delayed or unavailable, versioned keys and bounded TTLs provide a safe fallback.
- Cache invalidation failure must not silently cause private data exposure or financial inconsistency.

`module-cache` owns cache abstractions and cache policy primitives. `module-content-delivery` owns CDN/edge delivery and provider-specific purge operations. The modules integrate through contracts and must not duplicate ownership.

# 11. Public and Private Cache Classification Model

Every cacheable resource must declare a classification before caching is enabled.

| Classification | Example | Default treatment |
|---|---|---|
| Public immutable | Fingerprinted JS/CSS/image assets | Long-lived edge cache with versioned URLs |
| Public mutable | Public storefront or catalogue page | Explicit public policy, bounded TTL and event-driven invalidation |
| Silo-private | Tenant-specific catalogue draft or seller dashboard data | Private Silo-scoped cache only |
| User-private | User profile, personal preferences | Private identity-scoped cache |
| Sensitive | Conversations, memory, private files | No shared public cache; strict access and retention controls |
| Financial-authoritative | Ledger, wallet, escrow, payment state | Do not use cache as authority; read/verify authoritative source |
| Security material | Credentials, tokens, keys | Never ordinary cache |

The cache policy must specify:

- Classification.
- Owner module.
- Silo scope.
- User/Persona scope if applicable.
- TTL and stale policy.
- Invalidation trigger.
- Permitted cache tiers.
- Whether encryption is required.
- Whether the value may be logged or traced.
- Failure behavior.

The default for unknown classifications is **not cacheable**.

# 12. Communications and Template Lifecycle

## 12.1 Delivery Flow

A standard outbound communication flow is:

1. An owning application or domain emits a communication request or domain event.
2. The request is persisted through a durable Outbox or equivalent durable queue boundary.
3. `module-communications` validates the request schema, Silo scope, recipient, communication category and idempotency key.
4. Policy and recipient preference/consent/suppression checks are evaluated.
5. The template resolver selects an approved, published template version and locale.
6. The renderer validates typed variables and produces the channel payload.
7. Provider routing selects a compatible adapter based on declared capabilities and configured policy.
8. The adapter submits the message.
9. Provider callbacks or receipts update delivery status through idempotent reconciliation.
10. Delivery evidence and operational metrics are recorded.
11. Retry, fallback or escalation follows the configured policy; no retry may bypass consent or create duplicate sends.

## 12.2 Delivery States

The exact state machine must be specified in the module contract, but it must distinguish at least:

- Requested.
- Accepted for processing.
- Suppressed or rejected.
- Queued.
- Submitted to provider.
- Provider accepted.
- Delivered, where provider evidence exists.
- Failed.
- Retry scheduled.
- Expired or cancelled.

“Provider accepted” must not be represented as “delivered”. Provider callback semantics and evidence quality must be preserved.

## 12.3 Provider Routing

Provider adapters declare:

- Supported channels.
- Supported message types and payload limits.
- Delivery receipt semantics.
- Idempotency support, if any.
- Rate limits and throughput.
- Regional availability.
- Webhook/callback verification.
- Data residency or processing constraints where known.
- Optional features.

Routing policy must not silently select a provider that violates the message's security, privacy, residency or delivery requirements.

## 12.4 Consent and Suppression

- Consent must be scoped to the relevant recipient, channel, purpose and application where required.
- Marketing opt-out and suppression must be enforced before dispatch.
- Transactional and operational classification must be accurate and not used to evade marketing consent.
- Suppression checks must be re-evaluated at dispatch time, not only when the message is queued.
- Consent changes and suppression decisions must be auditable.
- Provider-specific unsubscribe and complaint signals must be reconciled.
- Legal requirements vary by jurisdiction and must be configured and reviewed for the target deployment; this architecture is not legal advice.

# 13. Cross-Module Events and Integration

Modules integrate through canonical contracts, domain events and the transactional Outbox.

Examples:

- Product updated → invalidate product and storefront cache tags.
- Category changed → invalidate affected public catalogue representations.
- Order placed → request transactional communication.
- Payment verified → notify commerce workflow; financial authority remains with financial engine.
- Return approved → initiate the appropriate fulfilment/inspection workflow; refund remains separate.
- Infrastructure health degraded → operational communication request.
- Backup verification failed → alert and evidence event.
- Deployment completed → publish release and observability events.

Event requirements:

- Versioned schemas.
- Stable event identifiers.
- Silo and correlation context.
- Idempotent consumers.
- Explicit event ownership.
- Retry and dead-letter handling.
- Durable publication through Outbox for critical events.
- No secrets or unnecessary private content in event payloads.
- Event replay must not repeat irreversible actions without idempotency and state checks.

# 14. Provider-Neutral Integration Architecture

All external service APIs should be accessed through provider-neutral ports and service-specific adapters wherever practical.

- Domain modules depend on contracts, not provider SDKs.
- Adapters declare supported capabilities and limitations.
- Provider-specific features are optional extensions.
- Provider selection is configuration- and policy-driven.
- Adapter replacement must not require rewriting core business logic.
- Conformance tests validate adapters against canonical contracts.
- An adapter must not weaken security or correctness semantics to fit a provider.

Initial examples:

- Cache: Redis, Valkey.
- CDN/edge: Fastly, Cloudflare, CloudFront, Nginx.
- Object storage: S3-compatible providers.
- Communications: provider adapters for email, SMS, WhatsApp, Telegram, push and voice.
- Infrastructure: OVHcloud initially for FAKA, with future portability through adapters.
- Database: PostgreSQL-first direction, with provider-specific operations behind infrastructure/database adapters.

Provider neutrality is a portability requirement, not a requirement to operate multiple providers at launch.

# 15. Data Ownership and Persistence

Every module must document:

- Its authoritative records.
- Its derived/read-model records.
- Silo ownership and partitioning.
- Retention and deletion rules.
- Transaction boundaries.
- Event publication and consumption.
- Cache classification and invalidation.
- Backup and restore requirements.
- Data migration ownership.
- Sensitive-data classification.

General rules:

- A module owns its domain data.
- Another module may not write directly to its private tables.
- Shared database infrastructure does not imply shared domain ownership.
- Cross-module reads use supported query contracts, projections or events.
- Cache is derived and disposable.
- Financial data remains under financial-engine authority.
- Audit and evidence retention must be considered in deletion workflows.
- Database choice and ORM assumptions must not leak into framework-neutral contracts.

# 16. Security, Privacy and Authorization

All modules must integrate with platform security.

Minimum requirements:

- Deny-by-default Policy checks.
- Trusted Silo context.
- Server-side authorization.
- Least privilege.
- Secrets outside source code and ordinary cache.
- Encryption in transit and at rest where appropriate.
- Audit of privileged and sensitive operations.
- Rate limits and abuse controls.
- Input validation and output encoding.
- Safe error handling.
- Secure webhook verification.
- Idempotent external callbacks.
- Retention and deletion enforcement.
- No sensitive data in logs, traces, metrics or public cache.
- Tenant isolation tests.
- Provider data-processing and residency requirements documented where relevant.

Communications-specific requirements:

- Consent and suppression.
- Template sandboxing and typed variables.
- Provider callback verification.
- Delivery audit trail.
- No arbitrary code execution in templates.

Cache/content-delivery-specific requirements:

- Explicit public eligibility.
- Private cache scope enforcement.
- Correct cache keys and headers.
- No authenticated response leakage to shared CDN.
- Purge/invalidation authorization.
- Safe defaults for unknown classifications.

# 17. Deployment, Infrastructure and Disaster Recovery

## 17.1 Deployment

`module-deploy` owns software build/release/deployment and migration lifecycle. Deployment must include:

- Versioned artifacts.
- Environment-specific configuration.
- Approval gates.
- Pre-deployment validation.
- Migration planning and execution.
- Health checks.
- Safe rollout.
- Rollback or forward-recovery plan.
- Deployment evidence.

## 17.2 Infrastructure Lifecycle

`module-infrastructure` owns resource lifecycle. It must not become an alternate software deployment engine.

## 17.3 Disaster Recovery

`module-disaster-recovery` owns recovery orchestration and plans. Both Control Plane and Data Plane need their own recovery strategy and tested dependencies.

For FAKA's initial architecture:

- Server 01 hosts public Nginx gateway and the initial Data Plane.
- Server 02 hosts private Control Plane and initial MySQL primary.
- Off-server backups are required.
- This is an initial non-HA deployment, not a highly available design.
- Control Plane owns tenant registry, placement, provisioning, migrations and routing manifest.
- Data Plane handles public tenant-facing requests.
- Nginx configuration is generated and versioned, schema-validated, checked with `nginx -t`, atomically published, safely reloaded and rolled back to last-known-good configuration on failure.
- Public requests must not perform a Control Plane database lookup on every request.
- Shared MySQL may be used initially with separated schemas/databases and credentials as defined by the FAKA architecture.
- Redis/Valkey may support cache and coordination, but not authoritative placement, financial records or balances.
- Initial recovery targets to validate by drills: RPO ≤15 minutes and RTO ≤4 hours. These are targets, not achieved guarantees.

Backup encryption keys must remain recoverable if the source server is lost. A redeployment must not depend on a key stored only on that server. Key recovery must be independent, access-controlled, audited and tested. Do not put plaintext key material in Git or ordinary deployment secrets merely to make redeployment convenient.

# 18. Repository Architecture and Module Boundaries

Repository boundaries must make ownership clear without creating unnecessary fragmentation.

**Proposed repository map (subject to verification and approval):**

| Repository / location | Responsibility |
|---|---|
| `silokit/contracts` | Canonical domain schemas, events, state machines and conformance definitions |
| `silokit/module-core-contracts` | Framework-neutral platform interfaces |
| `silokit/module-core` | Platform entry point and core authority |
| `silokit/module-security` | Security integrations and Sniffer Dog |
| `silokit/module-ecommerce` | Commerce domain capability |
| `silokit/module-channels` | Inbound channel adapters and normalization |
| `silokit/module-conversation` | Conversation domain |
| `silokit/module-memory` | Governed memory |
| `silokit/module-context` | Context assembly |
| `silokit/module-agent` | Agent execution and capability invocation |
| `silokit/module-workflow` | General application workflows |
| `silokit/module-evidence` | Evidence management |
| `silokit/module-configuration` | Scoped configuration |
| `silokit/module-communications` | Outbound delivery and templates |
| `silokit/module-infrastructure` | Infrastructure resource lifecycle |
| `silokit/module-gateway` | Gateway and ingress abstraction |
| `silokit/module-database` | Database lifecycle integration |
| `silokit/module-storage` | Object/file storage abstraction |
| `silokit/module-backup` | Backup lifecycle |
| `silokit/module-disaster-recovery` | Recovery orchestration |
| `silokit/module-observability` | Logs, metrics, traces and health |
| `silokit/module-networking` | Network lifecycle integration |
| `silokit/module-deploy` | Software deployment and migration lifecycle |
| `silokit/module-cache` | Cache contracts and provider adapters |
| `silokit/module-content-delivery` | CDN and edge delivery adapters |

The final repository topology must be verified before creation. A logical module does not automatically require a separate repository if the approved ownership and release model supports a monorepo or grouped repository. Conversely, repository grouping must not erase module contracts or ownership boundaries.

Application repositories retain application-specific business logic. FAKA iAction and Rankini are adopters, not the owners of shared Silo Kit platform modules.

# 19. Verified-Module Scaffolding and Repository Publication Requirement

This section is a mandatory delivery requirement for the approved module plan.

## 19.1 Verification Gate Before Scaffolding

Before creating module skeletons, the architecture team must verify and approve:

- The complete required module inventory.
- Module names and canonical identifiers.
- Module purpose and bounded responsibility.
- Ownership and repository destination.
- Contract ownership.
- Dependencies and dependency direction.
- Public interfaces and capability declarations.
- Event ownership and schemas.
- Data ownership and Silo boundaries.
- Adapter boundaries.
- Security and Policy requirements.
- Test and conformance expectations.
- Whether the module is required for the first platform milestone or is deferred.

Do not create an unverified list of speculative modules and present it as the approved platform structure. If the module inventory changes during verification, update the architecture and decision records first.

## 19.2 Mandatory Skeleton Creation

Once the module inventory and required module boundaries have been verified and approved, **all required modules in the approved scope must be created with a skeletal frame**.

A skeleton is a repository-visible starting point, not a completed implementation. It must be intentionally small, buildable where feasible, and clearly marked as scaffold/planned where functionality is not yet implemented.

At minimum, each module skeleton must contain:

```text
module-name/
├── README.md
├── docs/
│   ├── architecture.md
│   └── decisions/
├── contracts/                 # only if this module owns contracts
├── src/                       # minimal namespace/bootstrap structure
├── tests/
│   ├── Unit/
│   ├── Integration/
│   └── Contract/
├── examples/                  # optional, where useful
├── .gitignore
└── composer.json               # where the module is PHP/Composer-based
```

The exact layout may vary by module language and repository conventions. Do not create empty directories merely for appearance; include a minimal tracked placeholder or omit the directory until it has meaningful content.

## 19.3 Required README for Every Module

Every module repository or independently discoverable module directory must contain a `README.md` that explains, at minimum:

1. **What the module is:** its platform purpose and the problem it is intended to solve.
2. **What it must achieve:** concrete responsibilities and expected outcomes.
3. **What it owns:** domain records, state, contracts, events and lifecycle.
4. **What it does not own:** explicit boundaries and prohibited responsibilities.
5. **Who consumes it:** expected application modules and adopters.
6. **Dependencies:** required platform contracts, modules and adapters.
7. **Public interfaces:** intended contracts/capabilities, clearly marked proposed or approved.
8. **Events:** events published and consumed, including schema references.
9. **Security:** Policy, Silo, data classification and audit expectations.
10. **Persistence:** data ownership, database assumptions and migration ownership.
11. **Testing:** unit, integration, contract, isolation and conformance expectations.
12. **Current status:** scaffolded, in design, in development, implemented, verified or production-approved.
13. **Contribution starting point:** the first useful tasks a contributor can take, links to issues/ADRs and local development/test instructions.
14. **Open questions:** unresolved decisions and assumptions.

The README must not claim functionality that is not implemented. Use a status banner such as:

> **Status: SCAFFOLD — interfaces and implementation are not yet complete. See the architecture and open decisions before contributing.**

## 19.4 Contributor Starting Guidance

Each README must include a concrete **Where to start** section. Examples:

- Read the module's purpose, boundaries and ADRs.
- Review the canonical contracts before implementing code.
- Add or refine contract tests before provider-specific implementation.
- Implement the smallest vertical slice.
- Add Silo-isolation and Policy tests.
- Add adapter conformance tests where applicable.
- Document new events and migration behavior.
- Do not introduce direct dependencies on another module's private implementation.
- Do not add provider SDK usage to domain code.
- Open an ADR before changing an approved boundary.

The module maintainers must seed a small, prioritized issue list (for example: contract definition, skeleton build, unit tests, integration adapter, observability). Issues must distinguish foundational work from optional enhancements.

## 19.5 Push and Publication Requirement

After the skeletons and READMEs pass the agreed repository checks:

- Commit them to the designated repositories.
- Push them to the agreed remote repositories and default development branch.
- Ensure repositories are discoverable by contributors with the intended access.
- Link each module from a central module catalogue/index.
- Include the canonical architecture document and relevant ADR references.
- Publish a module status and dependency map.
- Record commit hashes, repository URLs, branch names and publication date in the implementation tracker.

A local directory, unpushed branch or generated archive does not satisfy this requirement. A repository existing without the README and contributor starting guidance does not satisfy it either.

## 19.6 Scaffold Acceptance Criteria

A module scaffold is accepted only when:

- Its name and ownership match the approved inventory.
- Its README satisfies the required content above.
- Its status is truthful.
- Its dependency direction is documented.
- Its contract ownership is unambiguous.
- It includes a minimal coherent project structure.
- Automated baseline checks pass where applicable.
- No secrets or credentials are committed.
- It is pushed to the designated remote.
- It is linked from the central module catalogue.
- Contributors can identify a safe first task without reverse-engineering the architecture.

## 19.7 Implementation Must Follow Scaffolding

After publication, implementation proceeds through the module's approved milestones. A scaffold must not be mistaken for delivery. Each module progresses through explicit states:

`PROPOSED → VERIFIED → SCAFFOLDED → IN DEVELOPMENT → IMPLEMENTED → TESTED/CONFORMANT → APPROVED FOR RELEASE`

Production approval is a separate gate where applicable. A module may be deferred or retired through a documented decision; it must not be silently deleted from the architecture or repository catalogue.

# 20. Module Dependency and Interaction Rules

- Core contracts and core authority are foundational dependencies.
- Modules may depend on core contracts and declared module contracts.
- A module must not depend on another module's internal classes or tables.
- Adapters depend on contracts; domain modules do not depend directly on provider SDKs.
- `module-communications` may consume domain events but does not own the source business domain.
- `module-content-delivery` may use cache contracts but does not own application content.
- `module-cache` does not own CDN configuration or public content semantics by itself.
- Commerce consumes financial-engine contracts; it does not reimplement the financial engine.
- Workflows coordinate module capabilities but do not usurp domain state ownership.
- The Registry discovers modules and capabilities but does not authorize their use.

A dependency graph must be generated and checked for cycles as part of architecture validation.

# 21. Observability and Operational Requirements

Every module must define:

- Health and readiness behavior.
- Structured log fields and redaction.
- Metrics and alert conditions.
- Trace/correlation propagation.
- Silo-safe diagnostics.
- Retry and failure visibility.
- Operational runbooks.
- Backup/restore expectations where stateful.
- Capacity and rate-limit considerations.

Additional metrics:

- Cache hit/miss/eviction and invalidation lag.
- CDN hit ratio, purge success/failure and edge errors.
- Communication queue depth, send latency, provider acceptance, delivery/failure rates, suppression counts and callback lag.
- Commerce checkout conversion and failure reasons, inventory reservation expiry and reconciliation backlog.
- Backup verification and recovery drill outcomes.

Metrics must not expose private message bodies, credentials, tokens or sensitive tenant data.

# 22. Testing and Conformance Strategy

## 22.1 Platform Tests

- Person/Persona/Silo boundary tests.
- Hub-to-Silo routing tests.
- Policy deny-by-default tests.
- Audit integrity tests.
- Registry integrity and capability authorization tests.
- Idempotency and Outbox reliability tests.
- Cross-Silo access prevention tests.
- Secret leakage tests.

## 22.2 Module Tests

Each module requires:

- Unit tests.
- Integration tests.
- Contract tests.
- Failure-mode tests.
- Authorization and Silo-isolation tests.
- Migration and data lifecycle tests where applicable.
- Observability checks.

## 22.3 Cache and Content Delivery Tests

- Public resource can be cached only when explicitly declared public.
- Private Silo A content cannot be served to Silo B.
- User-private content cannot leak across identities.
- Authenticated responses cannot be stored in shared public CDN cache.
- Cache key dimensions are tested.
- Invalidation events reliably purge or version affected content.
- Purge retries are idempotent.
- Cache outage does not compromise financial correctness.
- Inventory is revalidated at checkout.
- Unknown cache classification defaults to not cacheable.

## 22.4 Communications Tests

- Consent and suppression checks are enforced at dispatch time.
- Marketing opt-out prevents delivery.
- Transactional classification cannot be abused to send marketing.
- Duplicate events do not create duplicate sends where idempotency is supported.
- Provider callback signatures are verified.
- Provider acceptance is not confused with delivery.
- Retries do not bypass suppression or consent.
- Template variables are schema-validated and escaped.
- Templates cannot execute arbitrary code.
- Published template versions are immutable and traceable.
- Cross-Silo recipients and template access are prevented.

## 22.5 Commerce and Financial Integration Tests

- Double-entry integrity remains in financial engine.
- Commerce cannot mutate wallet or ledger state directly.
- Checkout and payment callbacks are idempotent.
- Reservation/payment races have a single-winner outcome.
- Inventory concurrency and expiry are tested.
- Return and refund transitions remain distinct.
- Reconciliation catches missing or late provider results.

## 22.6 Adapter Conformance

Every provider adapter must pass canonical contract conformance tests and declare unsupported capabilities. An adapter that cannot meet a required semantic guarantee must fail conformance rather than silently weakening the contract.

# 23. Adoption Strategy

## 23.1 First Adopters

- FAKA iAction.
- Rankini.

These are reference adopters, not proof by themselves that every module is reusable.

## 23.2 Second Unrelated Adopter

A second unrelated application must be used to test whether module boundaries are genuinely reusable. It should not share the same commerce model, business workflow or deployment assumptions by default.

## 23.3 Adoption Sequence

1. Verify and approve the module inventory and architecture boundaries.
2. Create and publish all required module skeletons and READMEs.
3. Establish canonical contracts and conformance tests.
4. Implement the core authority and security foundations.
5. Implement the minimum reusable module vertical slices.
6. Integrate FAKA iAction and Rankini through public contracts.
7. Validate cache and communication patterns in real adopter workflows.
8. Integrate a second unrelated adopter.
9. Review reuse friction and revise through ADRs and versioned changes.
10. Approve production use only after security, recovery, operational and acceptance gates pass.

## 23.4 FAKA Boundaries

FAKA-specific storefront experience, creator URLs/profiles, seller onboarding, marketplace strategy, delivery network, notifications content, commercial model and other marketplace-specific rules remain in FAKA application repositories unless separately approved as reusable platform capabilities.

FAKA repositories remain distinct:

- `faka-control-plane`
- `faka-data-plane`
- `faka-infrastructure`

Their separate responsibilities and documents must be preserved. This unified Silo Kit architecture does not collapse them into one repository or one runtime.

## 23.5 Rankini Boundaries

Rankini-specific taxi-rank operations, marshals, rank trust, passenger workflows, RankEats, RankShopping, RankLogistics, Rankini commercial rules and local payment configuration remain Rankini-owned. Rankini consumes shared capabilities through contracts.

# 24. Risks and Mitigations

| Risk | Consequence | Mitigation |
|---|---|---|
| Premature module creation | Unstable or duplicated boundaries | Verify and approve inventory before scaffolding |
| Skeleton mistaken for implementation | False delivery confidence | Explicit scaffold status and lifecycle states |
| Private cache leakage | Cross-tenant data exposure | Classification, Silo-scoped keys, deny-by-default public caching and tests |
| Stale cache used for decisions | Incorrect commerce or financial behavior | Authoritative reads/revalidation for critical state |
| CDN purge failure | Stale public content | Durable events, retries, versioned keys and bounded TTL |
| Communications provider coupling | Expensive provider replacement | Provider-neutral contracts and adapters |
| Duplicate outbound messages | User harm and operational noise | Durable Outbox, idempotency and callback reconciliation |
| Marketing sent without valid consent | Legal and trust exposure | Consent/suppression enforcement at dispatch |
| Unsafe templates | Code execution or data leakage | Typed variables, sandboxed rendering and output escaping |
| Commerce duplicates financial authority | Ledger inconsistency | Financial engine remains sole authority |
| Module dependency cycles | Release and maintenance coupling | Dependency graph validation and contract boundaries |
| Over-fragmented repositories | Contributor and release overhead | Verify grouping strategy before repository creation |
| Under-documented modules | Contributors cannot safely begin | Mandatory README and contributor starting guidance |
| Key loss during disaster | Backups cannot be decrypted | Independent key recovery and tested restore procedure |
| Provider-specific assumptions | Lock-in | Capability-declared adapters and conformance tests |

# 25. Proposed Architecture Decision Records

The following ADRs must be created or completed during verification. Their inclusion here does not mean they are approved.

| ADR | Decision topic | Required outcome |
|---|---|---|
| SK-ADR-001 | Core authority and module boundary | Confirm platform authority and module interaction rules |
| SK-ADR-002 | Person/Persona/Silo/Hub routing | Confirm identity and isolation model |
| SK-ADR-003 | Contract ownership and One Import Rule | Confirm canonical contract locations and import enforcement |
| SK-ADR-004 | Module Registry and capability discovery | Confirm registration, versioning and invocation |
| SK-ADR-005 | Commerce and financial authority | Confirm financial engine boundary |
| SK-ADR-006 | Provider-neutral adapters | Confirm port/adapter and capability declaration model |
| SK-ADR-007 | Cache abstraction | Confirm cache contracts, namespaces, TTL and invalidation semantics |
| SK-ADR-008 | Public/private cache policy | Confirm classification, Silo isolation, CDN eligibility and security defaults |
| SK-ADR-009 | Content delivery providers | Confirm Fastly/Cloudflare/CloudFront/Nginx adapter scope |
| SK-ADR-010 | Outbound communications | Confirm delivery orchestration, provider routing, events and delivery states |
| SK-ADR-011 | Communication template ownership | Confirm template domain, lifecycle, ownership and rendering constraints |
| SK-ADR-012 | Consent and suppression | Confirm consent scope, marketing controls and dispatch-time enforcement |
| SK-ADR-013 | Module repository topology | Confirm separate repositories versus grouped repositories |
| SK-ADR-014 | Verified-module scaffolding | Confirm inventory gate, skeleton standard, README and push requirement |
| SK-ADR-015 | Data ownership and Silo isolation | Confirm persistence, retention and access boundaries |
| SK-ADR-016 | Backup key recovery | Confirm independent key-management and restore evidence |
| SK-ADR-017 | Control Plane and Data Plane recovery | Confirm recovery dependencies, RPO/RTO targets and drills |
| SK-ADR-018 | Adoption and compatibility | Confirm adopter sequence and compatibility evidence |

# 26. Verification and Acceptance Criteria for This Architecture

Before this architecture can be approved, reviewers must confirm:

1. All source documents and locked invariants have been reconciled without silent changes.
2. Every proposed module has a clear purpose, owner and boundary.
3. Inbound channels and outbound communications are separately owned.
4. Template ownership and lifecycle are explicit.
5. Cache and content delivery responsibilities are separated and integrated.
6. Public/private cache classification and Silo isolation are testable.
7. Financial authority remains singular and explicit.
8. Commerce state machines and financial integration are independently defined.
9. Infrastructure, deployment and disaster-recovery ownership do not overlap.
10. Provider-neutral ports and adapter capability declarations are consistent.
11. Repository topology and contract ownership are agreed.
12. Dependency graph has no prohibited cycles.
13. Security, audit, privacy and retention requirements are sufficiently specified.
14. Module inventory is verified and approved before skeleton creation.
15. Every required module is scaffolded with a truthful README.
16. Skeleton repositories are pushed to the designated remotes and linked from the module catalogue.
17. Contributor starting tasks and open decisions are visible.
18. Baseline contract, isolation and security tests are defined.
19. FAKA and Rankini integration boundaries are preserved.
20. A second unrelated adopter is identified for reuse validation.
21. Disaster-recovery and backup-key recovery procedures are testable.
22. No production-readiness claim is made without implementation and evidence.

# 27. Approval Record

| Field | Value |
|---|---|
| Document | SK-ARCH-13 |
| Version | 13.0 Revision 3 |
| Status | Proposed — for architectural review |
| Product authority | BDFL Founder |
| Architecture approval | Pending |
| Module inventory approval | Pending |
| Repository topology approval | Pending |
| Implementation authorization | Pending |
| Production approval | Not granted |

### Approval Checklist

- [ ] Source and invariant review complete.
- [ ] Application Platform boundaries approved.
- [ ] Commerce Platform boundaries approved.
- [ ] Infrastructure Platform boundaries approved.
- [ ] Cache and content-delivery model approved.
- [ ] Communications and template model approved.
- [ ] Security, privacy and financial boundaries approved.
- [ ] Repository topology and contract ownership approved.
- [ ] Module inventory verified and approved.
- [ ] Required module skeletons created.
- [ ] Required module READMEs reviewed.
- [ ] Skeletons pushed to designated repositories.
- [ ] Module catalogue and dependency map published.
- [ ] Implementation plan approved.

---

# Appendix A — Minimum Module README Template

Every module's README should follow this structure and be adapted to its domain.

```markdown
# <Module Name>

**Module ID:** <canonical-module-id>  
**Status:** SCAFFOLD — NOT PRODUCTION READY  
**Owner:** <team/maintainer or TBD>  
**Architecture:** SK-ARCH-13 v13.0 Rev 3 (proposed; subject to approval)

## 1. Purpose
What this module is and why the platform needs it.

## 2. What this module must achieve
Concrete outcomes and responsibilities.

## 3. Scope and ownership
What data, state, contracts, events and lifecycle this module owns.

## 4. Non-responsibilities
What this module must not own or implement.

## 5. Consumers
Applications and modules expected to use it.

## 6. Dependencies
Required contracts, modules, adapters and platform capabilities.

## 7. Public contracts and capabilities
List interfaces and capability identifiers. Mark each as proposed,
approved, implemented or not yet available.

## 8. Events
Events published and consumed, with schema references.

## 9. Security and isolation
Policy requirements, Silo scope, audit expectations and data classification.

## 10. Persistence and lifecycle
Authoritative records, migrations, retention, deletion and backup requirements.

## 11. Testing and conformance
Unit, integration, contract, isolation and adapter tests.

## 12. Development status
What exists, what is missing and what has been verified.

## 13. Where to start
Ordered contributor tasks, local setup, test commands and relevant issues.

## 14. Open decisions
Unresolved questions and links to ADRs.
```

# Appendix B — Module Status Vocabulary

| Status | Meaning |
|---|---|
| PROPOSED | Suggested capability; not yet verified |
| VERIFIED | Purpose, boundaries, ownership and dependencies reviewed |
| APPROVED | Authorized for the defined scope |
| SCAFFOLDED | Repository-visible skeleton and README published |
| IN DEVELOPMENT | Implementation work underway |
| IMPLEMENTED | Required functionality exists, but may not yet be verified |
| TESTED/CONFORMANT | Required tests and contract conformance pass |
| APPROVED FOR RELEASE | Release gate passed for a defined version and scope |
| PRODUCTION-APPROVED | Operational, security, recovery and production gates passed |
| DEFERRED | Deliberately postponed by recorded decision |
| RETIRED | No longer supported; migration and removal plan recorded |

# Appendix C — Core Principles to Preserve

- Vibe it. Silo keeps it safe.
- Person, Persona and Silo are distinct.
- Hub is trusted routing, not a money or order store.
- Policy is deny-by-default and remains the authorization authority.
- Audit is append-only and tamper-evident.
- Ledger is authoritative; Wallet derives from Ledger.
- Escrow is explicit and state-machine driven.
- Outbox and idempotency protect durable integration.
- Modules own their domains and expose contracts.
- Adapters isolate providers.
- Cache is disposable and never authoritative.
- Public content delivery is opt-in; private content is private by default.
- Inbound channels and outbound communications have separate ownership.
- Templates are governed, typed and non-executable.
- Financial correctness is never delegated to cache, commerce UI or an agent.
- A scaffold is a contribution starting point, not an implementation claim.
- Required module skeletons and READMEs must be published to repositories after module verification and approval.
