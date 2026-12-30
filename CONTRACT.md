# Policy public contract

| Item | Definition |
|---|---|
| Identity | Policy, foundation capability, service subtype |
| Package | `@nuxt-layers/policy` |
| Compatibility | 1; target contract 1.0.0-target |
| Status | Documentation proposal; no package, implementation, release or acceptance established. |

This contract and the approved *Conceptual design* in [RESOURCES.md](RESOURCES.md) are the canonical rebuild records. The numbered design sections below govern observable behaviour; the typed interface in §8 specifies target names and wire shapes. The existing Booking-facing proposal is retained as §10, not a second implementation or operational contract. No private import or source inspection is required. Provider reconciliation limits are explicit in §9.

## 1. Purpose and ownership

Policy gives authorised account and organisational authorities a consistent way to define, revise, scope, activate, discover and explain governed rules. Domain capabilities use it to determine which declared policy applies and what that policy says about supplied, typed facts. This supports operational conditions and required procedures without embedding approval rules in IAM, Configuration or each consuming domain.

Policy owns policy records and immutable revisions, explicit scope associations, applicability and precedence resolution, bounded rule evaluation, simulation, policy-change evidence references, management queries and its own public events. Account or organisation authorities own and govern their records. A domain owner defines the meaning of a policy definition, its accepted facts, operators and outcomes, and remains responsible for the operation that consumes an evaluation.

| Responsibility | Owner |
|---|---|
| Accounts, tenants, groups, memberships, human and workload identity, assurance and access decisions | Identity, Authentication and Authorisation through the IAM suite |
| Policy record custody, revision, scope, resolution and deterministic evaluation | Policy, acting for the named governing authority |
| Fact truth, policy-definition meaning, business invariants and final domain outcome | The domain capability that owns the operation |
| Procedure definitions, execution, participants, approvals and completion | Workflow |
| Legal duty, jurisdictional applicability and qualified constraints | Legal Compliance and the relevant qualified authority |
| Consent, purpose, rights and specialist retention instructions | Privacy |
| Published policy documents and notices | Publisher and Content Editor |
| Accountable evidence custody | Audit |
| Application-specific routes, provider selection and composition | Host application |

Policy is a capability classified as foundation. It is usable headlessly; an optional reusable workspace supports policy administrators. It is not a legal adviser, permissions engine, procedure engine, configuration store, document publisher, universal business-rule interpreter or host orchestrator. A policy outcome never grants access or proves that a domain operation succeeded. Policy association, inheritance and scope never imply membership, ownership or permission.

Apply ADR-0002, ADR-0003, ADR-0005, ADR-0006, ADR-0009, ADR-0011, ADR-0012, ADR-0016, ADR-0017, ADR-0018, ADR-0019 and ADR-0022, and the Architecture, Identity and Access, Security, Privacy, Presentation, Information and Persistence standards. ADR-0018 governs policy authority and its boundary; this design does not change an accepted decision.

## 2. Functional design and lifecycle

### 2.1 Definitions and rules

A domain owner contributes a versioned PolicyDefinition as a declarative composition contribution. The host registers all trusted definitions in one batch at initialisation. Its retention class identifies the retention trigger, bounded period or completion event, archive/disposal action and treatment of qualified legal holds; a missing or invalid class prevents activation, and indefinite retention requires an explicit qualified basis. It identifies the owner and version; supported scopes; each fact name, type, required status and bound; permitted operators; named outcomes; the definition’s scope precedence and combination rule; procedure-requirement identifiers; and a retention class. The definition states its interpretation and whether absence is expected or signals missing coverage; it cannot choose the consuming operation’s outcome. The consuming domain defines what each result means for its operation. Policy validates and snapshots the exact definition version used by each revision. It does not call domain code to interpret facts or calculate outcomes. A missing or incompatible definition makes the policy unavailable for evaluation; a new definition version does not silently reinterpret existing revisions.

A fact is a boolean, bounded string, finite integer/decimal, UTC instant, opaque identifier, declared enum value or bounded set of declared enum values; nested objects and unconstrained free text are not accepted. String length, numeric range and set cardinality are declared by the definition. A rule is a bounded expression tree of conjunction, disjunction, negation and typed field comparisons using only the operators declared by its definition: equality/inequality and set membership, with ordered comparison only for numeric or temporal values and containment only for declared sets. Comparisons are type-exact; there is no coercion, arbitrary code, script, regular expression, SQL, network access or callback. Each rule consists of a stable rule ID, integer priority, predicate, declared outcome and zero or more declared procedure requirement IDs with typed parameters bounded by the definition. Predicates consist of literal typed operands or named fact references; each comparison has exactly two compatible operands, negation one child, conjunction/disjunction one to 16 children. Rules are evaluated in descending priority; all highest-priority matches are considered. A higher or equal priority unknown prevents a resolved outcome unless the definition's combination table proves the same outcome and requirements for every possible match. No match is confirmed absence only when the definition permits absence, otherwise indeterminate. The definition declares an exhaustive outcome compatibility table (including the combination of required procedures); duplicates are collapsed by requirement ID and parameter equality; contradictory parameters are indeterminate. A lower-priority match cannot erase a higher-priority requirement. A definition’s explicit precedence and combination rule determines resolution. Equally ranked conflicting applicable rules produce an indeterminate result unless the definition explicitly defines a safe combination. Policy never assumes that the most restrictive, least restrictive or latest-created rule wins. Evaluation work is linear in the bounded expression and fact counts; timeout or resource exhaustion returns unavailable without a partial outcome.

Missing facts are unknown, not false or empty. Evaluation uses three-valued logic: false dominates conjunction, true dominates disjunction, and negation preserves unknown. An unknown required fact, invalid expression, unsupported definition or unresolved conflict cannot produce a positive domain outcome. An evaluation may return a definition-declared outcome only when the required facts and governing revisions are valid. “No applicable policy” is distinct from “policy unavailable”, “invalid”, “superseded”, “not yet effective” and “indeterminate”. The consuming domain decides what confirmed absence means for its operation; it must not treat unknown or unavailable as permission.

The fixed safety ceilings (including the aggregate budgets and rate limits in §7) are 256 expression nodes per revision, nesting depth 16, 64 KiB of rule data, 128 fact fields and 64 KiB of normalised fact data per evaluation. List pages default to 25 and cannot exceed 100 records. Exceeding a limit rejects the operation before partial evaluation. These limits are part of the public contract and cannot be weakened by a tenant.

### 2.2 Records, scope and precedence

A policy is created as a draft against one registered definition. Each revision uses deterministic canonical encoding of typed values, sorted object keys, canonical UTC milliseconds and exact finite decimals (no floating rounding); digest covers definition ID/version and snapshot, bindings, effective interval, rule IDs/priorities, expressions and outcomes under the eligible Cryptographic profile. Numeric values are limited to 18 significant digits and six decimal places; strings are Unicode NFC and case-sensitive; digest mismatch rejects activation or qualification. The server lists eligible definitions and their field descriptions through listDefinitions; registration is installation-startup only, rejects duplicate IDs/versions with differing semantics and publishes a validated immutable definition catalogue. The definition includes non-empty display title and description keys, semantic version, permitted governing authority kinds, exact legal scope combinations, allowed source operations, rule and fact schema, named outcomes, precedence/combination table and allowed procedure parameter schemas. A definition cannot be used for an unrelated source operation. Policy owns a built-in policy-governance definition limited to operations on its governed records; it accepts operation, existing and proposed revision references, binding scope and change category (create, amend, activate, withdraw, discard, import or share). Its outcomes are no-procedure, require-procedure or hold; the default is confirmed no-procedure only where the applicable governing authority's registered coverage permits absence. Security, IAM authority and independent audit remain mandatory. Establish applicability against the previous effective policy and qualified mandatory constraints; a candidate may not authorise its own activation. A legitimate authority may initialise the first policy without inventing an approval where no condition exists. Any required unknown constraint blocks the command. An authorised owner may revise the draft, validate it, simulate it against explicitly supplied facts, activate an eligible revision or withdraw the policy. Validation checks definition compatibility, field/operator types, limits, scope, effective interval, retention class, outcome references and procedure references. It does not assert that facts are true, law is satisfied or the domain operation is valid. Simulation has no policy-state, activation, event-publication or enforcement effect. A privileged simulation creates only a minimal Audit access assertion; it never persists facts. Its response is labelled simulation and does not reuse a live evaluation result.

Each binding names an exact installation, account, tenant, organisation, group, person, resource or activity scope accepted by the definition. A public activity or resource may have a policy, but public applicability does not imply public disclosure; a trusted domain workload evaluates on behalf of its public-facing operation. Explicit receiving bindings are authorised individually by the governing owner and receiving authority through IAM; a tenant administrator cannot bind another tenant unilaterally. Binding changes are revision changes, never mutable edits to a live rule. Tenant and organisation identifiers are separate. No ancestry, parentage, account membership, group tree or tenant hierarchy is traversed to find policies. Inheritance is considered only through explicit, authorised policy bindings and only as declared by the definition. Shared use requires an explicit binding by the governing authority and successful authorisation in the receiving context. A client-supplied scope is a selector, never proof of authority.

At registration, the definition declares a complete ordering or combination rule for its eligible scope types. Resolution uses only those declared associations. A tie without an explicit combination rule is indeterminate. Policy does not introduce a global precedence between personal, organisational, tenant and platform scopes. Platform-wide definitions and records require host-designated platform authority and cannot weaken mandatory architecture or security controls.

### 2.3 Effective policy and procedures

Each immutable revision has a half-open UTC effective interval, starting at effectiveFrom and ending at effectiveUntil when present. Policy obtains current time from Clock; clients cannot set the time of a live evaluation. Historical or future evaluation is simulation only, requires the same protected scope checks and is clearly marked non-authoritative. Scheduled effective periods take effect by time resolution; no background activation job is required.

An amendment creates a new inactive revision with a monotonically increasing number and prior revision reference. A record has a monotonically increasing command revision (including binding, cancellation, activation and withdrawal) distinct from immutable content revision numbers. Draft → validated → approved-for-effectiveness (scheduled or effective by time) → superseded, withdrawn or expired. Validation is a query; approved-for-effectiveness requires revalidation of the same digest at activation, so validated is a derived finding, not a persisted transition. Only one scheduled successor is permitted per record. Activation of a future revision preserves the current effective predecessor until the successor starts; there is no automatic revival when a successor expires or is withdrawn. Immediate activation starts no earlier than committed qualified time; reject backdated effectiveness and overlapping unrelated approved intervals. At a successor's start the predecessor becomes superseded by derivation, without rewriting its original interval or content. Withdrawal terminates current applicability and cancels any scheduled successor; an authorised cancellation may cancel only a pending scheduled successor while preserving the current effective revision. Unreferenced inactive drafts may be discarded, preserving a bounded disposition receipt. No mutation of an immutable rule or binding snapshot, including correction. A late scheduler cannot alter applicability: current resolution derives interval boundaries and withdrawal from committed state. Policy reports exact definition, content and record revisions used.

When an applicable policy requires a procedure, evaluation returns the declared procedure requirement and its binding conditions. The consuming domain starts and enforces that procedure through Workflow and verifies completion before committing its own operation, including on direct HTTP and typed calls. Workflow owns pending procedure state; Policy does not represent it as an approval case or treat it as permission.

For Policy's own governed changes, the host binds the Workflow approval-outcome interface (getOutcome) as an independently available read-only qualification port, not a package import or management callback. It receives the exact source operation, actor and resource scope, command ID, proposal digest, previous effective policy and requirement references, expected subject revision and case reference. It returns qualified approved, rejected, pending, invalid (stale, expired, revoked, contested, superseded or mismatched), or unavailable, with the bound route revision, completion reference, current qualification and validity instant. Only a current qualified approval satisfying every applicable procedure is eligible; an unbound receipt, signed assertion alone or earlier completion is insufficient. Re-evaluate the previous governing policy before finalisation and independently verify the Workflow qualification and unchanged binding, current IAM, time and record revision. Consume a completion reference once for its exact command. If governing revisions change, continue only when the qualified transition explicitly preserves the same requirement and binding; otherwise obtain a fresh procedure. No call may await the amendment whose evidence is being checked. Workflow's verification of Policy uses the independent read/evaluation interface below; it never calls a Policy mutation. No access grant or business outcome is implied. Missing evidence or incompatible qualification refuses the governed change without affecting independent reads.

Policy writes are idempotent by command identifier, scoped to installation, authorised actor/workload and operation. Before durable mutation, store the normalised consequential input digest, expected record revision and operation identity; replay identical consequential inputs returns the previously recorded authorised outcome or permits current qualification evidence reconciliation for a non-effective pending procedure, while different consequential input conflicts. getCommandReceipt allows the initiating actor or explicitly delegated operator to reconcile uncertainty without resubmitting a new command ID. Audit delivery and pending candidate finalisation are separate transactions; never hold a database lock across a provider call. Before finalisation recheck the reserved revision, current authority, governance, time, procedure qualification and restrictions; reject obsolete candidates without changing effective state. Record a failed/cancelled intent where required. An acknowledged audit intent proves custody, not successful mutation; commit a separate final-outcome assertion and relay it durably. No effective transition may be visible until its required authorisation/intent receipt is accepted. An outstanding final-outcome delivery is visible as evidence lag, not an invented audit receipt. Revision-changing commands require the expected current revision; stale writes return a conflict and never overwrite a concurrent amendment. The record update and Policy outbox entry are one owner transaction. Active changes requiring independent audit remain pending and are not effective until Audit acknowledges the evidence; retries use the same event identifier. If Audit is unavailable, the command reports pending or unavailable truthfully, preserves the outbox and the prior effective policy, and permits reconciliation without duplicate mutation. An audit failure is not success.

### 2.4 Information model and persistence

### 2.4 Information ownership and public projections

Policy owns records, immutable revisions and binding snapshots, command receipts, custodial dispositions and committed event outbox. The public projections in §8 are not storage schemas. 
Actor identity, authentication material and organisation profiles are not copied into Policy records. Audit owns actor/action evidence; Policy stores only an opaque evidence reference. Names, contact details, credentials and raw evaluation facts are not policy fields. Definitions are domain-owned declarative contributions; their exact version is snapshotted with a revision for interpretation, not to transfer semantic authority.

All reads and writes constrain installation, owner and tenant context in the server query and authorisation resource. Database row policies are defence in depth, not the access boundary. Each operation is atomic within Policy’s database. There is no cross-schema foreign key, cross-store transaction or direct SQL into another artefact. Restores and migrations preserve immutable revisions, digests and outbox identities; reconciliation never invents an actor, policy or completion receipt.

Policy does not retain evaluation facts or ordinary evaluation results. An owning domain may record its own applied outcome with the revision reference. Policy-history retention follows the revision’s mandatory retention class; a definition without a valid class cannot be activated. A qualified privacy or legal custodial instruction may restrict, release restriction, hold, release hold, correct, export, archive or erase scoped policy data. Corrections create a new inactive revision except restriction/hold metadata; an active hold blocks disposal, not lawful evidence retention. A release identifies the exact existing restriction/hold and requires equal or superior qualified authority. Qualified expiry never implies a hold has been released. At startup and every hour an owner maintenance task processes at most 100 eligible disposition records per run, checking current time, authority, active hold and retention eligibility; unknown obligations block disposal. It persists checkpoints and exposes status to the operator; interrupted work resumes the same instruction, with no silent deletion. On restore reconcile current restrictions, holds, erasure records and event/command watermarks before promotion. If lawful residual records cannot be retained, the qualified disposition governs removal; old copies must not resurrect erased policy data. Policy exposes a custodian interface for those instructions and records their source and result. It does not query Privacy or Legal Compliance to infer applicability during evaluation or ordinary requests. For irreversible archive/erase and retention maintenance, use the independently composed Legal Compliance fenced admission protocol in §9. Policy owns the local preservation/disposal fence, scope, actual commitment and receipt. Erasure removes owned content and scope links as instructed while preserving only independently justified evidence references and audit records. Backup expiry and restoration follow the host’s infrastructure policy.

### 2.5 Queries, reporting and portability

Policy supports scoped filtering by definition, authority, scope, status, effective interval and review due date; bounded literal case-insensitive search of authorised title/reference only, stable cursor pagination and sort by effective time, title or updated time then policyId. Filters are ANDed, multi-select values ORed within one field; time interval filters use overlap. Cursors bind caller, scope, sort, filter and query watermark, expire after ten minutes and recheck current authorisation. If the watermark changes, report stale cursor and restart; no historical snapshot is implied. Reports count each policy once within its requested grouping and label the half-open UTC period, as-of and coverage. It supports direct lookup and revision history without unrestricted full-text search. Management reports provide authorised counts of drafts, active, scheduled, withdrawn and review-due records by permitted definition and scope. Evaluation facts and outcomes are not aggregated because they are not retained.

Export produces a versioned JSON bundle containing selected revisions, definition snapshots, bindings, digests and provenance references. It omits secrets, personal facts and Audit evidence. Import validates every item against a currently registered definition, remaps identities and creates drafts only. It cannot transfer authority, tenant access, active state, procedure completion or audit evidence. The destination owner must review and activate the imported draft under its own permissions and procedures.

### 2.6 Events, operations and temporal behaviour

Policy owns a transactional outbox and publishes policy.record.created, policy.revision.proposed, policy.revision.activated, policy.record.withdrawn, policy.binding.changed, policy.schedule.cancelled, policy.revision.discarded, policy.import.staged and policy.custodial-instruction.applied after the corresponding owner transaction and required evidence acceptance. Events use schemaVersion 1 and carry eventId, source policy, event type, policyId, record revision, owner/scope references, committedAt, correlation/causal command ID and an outcome code; they never carry rules, fact values or sensitive reasons. Delivery is at least once, consumers deduplicate by eventId, and ordering is per policy revision. Consumers retrieve authorised current detail through Policy’s public interface. Failed delivery is retried from the outbox; no event delivery is reported as a Policy commit.

Effective time is an RFC 3339 UTC instant. Validity is start-inclusive and end-exclusive. Clock uncertainty, malformed instants or an unavailable authoritative clock prevent live resolution. A time-zone choice in the workspace is a display/input concern; the stored instant and evaluation semantics remain unambiguous.

Effective periods are resolved at request time; review due dates are queryable. Policy contributes one bounded maintenance task for evidence relay, event handoff and retention/disposition reconciliation. Run on readiness and at most every 60 seconds for pending delivery; retention scan hourly. Process up to 100 claims per batch with an owner-local lease and version fence; no overlaps per claim. Retry transient failures with exponential backoff capped at five minutes, jitter and 20 attempts before recording exhaustion; authorised reconcilePendingEvidence/retryMaintenance may resume the same claim after correcting its cause. Unknown receipt is replayed by original ID, never treated as absent. Cancellation stops new claims, not committed changes; missed triggers scan current due work. No Scheduler package is required; a host may bind its scheduler to the task. Expose oldest pending age, exhausted count and last successful scan. Outbox capacity is bounded; refuse new evidence-dependent work if durable admission cannot be assured.

### 2.7 Installation and operation

At initialisation, Policy verifies its owner-scoped database connection and migrations, loads registered definitions and checks mandatory providers. It reports ready only when all mandatory core services are available; optional presentation and event delivery are reported separately. It creates no default policies or authority. Shutdown stops new work, commits or rolls back in-flight owner transactions and leaves undelivered outbox items durable. Policy owns maintenance handlers, not a separate worker deployment; host scheduling and shutdown invoke the documented contribution. No hidden background process.

## 3. Public interfaces

All operations are server-side, framework-independent typed operations. They accept a resolved caller and trusted installation context from the host, not client-supplied identity, assurance or tenant claims. Every response includes a contract version, request/correlation identifier and explicit result certainty. A command result is committed, pending_evidence, refused or unknown, with commandId and exact resource/revision references. An evaluation result is resolved, no_applicable_policy, not_yet_effective, expired, superseded, indeterminate, invalid or unavailable; only resolved carries a definition-declared outcome. Results include evaluation time, revision/digest references, explicit winning scope, safe reason keys, required procedure references and validity boundary, never fact values. Cursor tokens are opaque, scoped and short-lived. Mutations carry commandId; revision mutations also carry expectedRevision. Repeating a commandId with identical consequential input returns its recorded outcome or reconciles separately verified prerequisite evidence; reuse with different consequential input is rejected.

### 3.1 Typed operations and HTTP mapping

The HTTP adapter exposes the same validation, permissions, preconditions and outcomes as the typed interface. Routes are relative to /api/policy/v1. Server-only composition operations are not public HTTP resources; the host exposes only selected protected surfaces. Scope is an explicit typed selector with installation from trusted context; identifiers are 1–128 ASCII token characters except owned UUIDs. Reject unknown fields, duplicated keys and ambiguous selectors. Command bodies require a UUID commandId and, for existing resources, expected record revision; HTTP Idempotency-Key/If-Match may supply the same values but conflicting values are invalid. GET operations never mutate business state; required access evidence is captured independently. Query results include asOf, coverage and nextCursor where paged. Contract schema v1 uses additive compatible evolution; reject unsupported major versions and preserve old immutable interpretation.

| Typed operation | Method and path | Permission | Input → output |
|---|---|---|---|
| registerDefinitions | Composition contribution; no HTTP route | policy.definition:register, installation scope | Domain-owned versioned definition → validated registered definition reference; only trusted composition may call it. |
| listDefinitions | GET /definitions | policy.definition:view | exact authorised scope, optional owner/definition filter and cursor → compatible definition summaries/schema, permitted scope and facts; never disclose ineligible definitions. |
| getRevision | GET /policies/{policyId}/revisions/{revision} | policy.content:view | exact scope, policyId and revision → authorised immutable rule and binding snapshot, digest and provenance. |
| getCommandReceipt | GET /commands/{commandId} | policy.command:view | exact scope and commandId → current recorded receipt or undisclosable/not found; no inferred rollback. |
| cancelScheduled | POST /policies/{policyId}/cancel-scheduled | policy:activate | commandId, expectedRevision, scheduled revision and reason, required qualified procedure → cancellation receipt; current policy unchanged. |
| discardDraft | DELETE /policies/{policyId}/revisions/{revision} | policy:amend | commandId, expectedRevision and reason, applicable procedure → disposition receipt for unreferenced inactive draft only. |
| createPolicy | POST /policies | policy:create | commandId, definitionId/version, governing scope, title/description, binding set, first rule set/effective interval, reason code → created draft and revision reference. |
| listPolicies | GET /policies | policy.metadata:view | permitted definition/scope/status/time filters, search, sort, cursor, limit → authorised metadata page and next cursor. |
| getPolicy | GET /policies/{policyId} | policy.content:view | policyId and exact scope → permitted record and current rule revision. |
| listRevisions | GET /policies/{policyId}/revisions | policy.history:view | policyId, scope and cursor → immutable revision metadata and audit evidence references. |
| revisePolicy | POST /policies/{policyId}/revisions | policy:amend | commandId, expectedRevision, base revision ID, full replacement title/description, rule/binding set, definition version, effective interval, optional reviewDueAt and reason code → new inactive draft revision. |
| validatePolicy | POST /policies/{policyId}/revisions/{revision}/validate | policy:validate | policyId, revision and scope → validation findings, compatibility and content digest; no state change. |
| simulatePolicy | POST /policies/{policyId}/revisions/{revision}/simulate | policy:simulate | candidate revision, authorised scope, typed facts and optional historical instant → explicitly non-authoritative evaluation with no persisted facts. |
| resolvePolicy | GET /resolve | policy:evaluate | definitionId and exact requested scope → effective revision references, no-policy or qualified unavailable/indeterminate status. |
| evaluatePolicy | POST /evaluate | policy:evaluate | definitionId, exact scope, typed facts and domain operation reference → transient result, reason keys and required procedure conditions. |
| activatePolicy | POST /policies/{policyId}/activate | policy:activate | commandId, expectedRevision, candidate revision and any required qualified Workflow case/completion reference → activated revision or truthful refused/pending result. |
| withdrawPolicy | POST /policies/{policyId}/withdraw | policy:withdraw | commandId, expectedRevision, reason and any required qualified Workflow case/completion reference → committed withdrawal and effective boundary. |
| exportPolicy | GET /policies/{policyId}/export | policy:export | policyId, revision selection and scope → bounded versioned JSON bundle by default, or explicit metadata CSV/JSON projection (§11). |
| importPolicy | POST /imports | policy:import | commandId, bundle, new authorised owner scope and reason → validated inactive draft references. |
| reconcilePendingEvidence | POST /evidence/reconcile | policy.evidence:reconcile | bounded event IDs or permitted scope → delivery/receipt status; never fabricates evidence or repeats a distinct mutation. |
| applyCustodialInstruction | POST /custodial-instructions | policy.custodian:manage | source-authenticated instruction ID, exact scoped subject/resource, action, retention/hold basis and issuer evidence → applied, restricted, refused or unknown disposition. |
| getManagementReport | GET /reports | policy.report:view | allowed scope, definition and period filters → fresh scoped counts and freshness time. |
| getRepresentation | Composition server-only; no HTTP | policy:evaluate and policy.content:view | exact scope, definition and source operation → bounded validated snapshot of applicable revisions/bindings, definition schema, qualified asOf and earliest validity boundary; requires authority to disclose representation content. |
| evaluateRepresentation | Pure server-only; no HTTP | Not an authority operation; authorised source must obtain representation first | validated snapshot, exact typed facts, evaluation instant and operation → deterministic non-authoritative calculation; no storage, IAM, clock or network call. Does not confirm currentness or grant access. |
| qualifyEvaluation | Composition server-only; no HTTP | policy:evaluate | trusted source operation, exact binding/definition/requirements, current facts and prior evaluation references → current qualified result, transition (unchanged, replace, withdrawn or unknown), references and validity boundary; no mutation or Workflow call. |
| retryMaintenance | Composition server-only; no HTTP | policy.evidence:reconcile | bounded claim/instruction IDs and scope → attempt and status receipts; maintenance cannot override governance or disposition. |
| getReadiness | GET /health | policy.operations:view | no caller-controlled scope → redacted readiness and dependency availability, without credentials or policy content. |

The independent evaluation path supports IAM and Workflow without reciprocal management dependency: a trusted host may provide the current authorised representation to a source that uses the pure evaluator, but only Policy's live scoped query/qualification (or the independently established current representation with rechecked owner revision, scope and qualified time) establishes currentness. The source rechecks authority, policy validity and its own record revision immediately before committing; a validity deadline is only an upper bound and does not guarantee non-revocation. No distributed atomicity is claimed. Governance changes which must exclude a concurrent source commit require the source owner's appropriate revision fence; unresolved currentness blocks favourable execution. No source facts are fetched by Policy. For any governed mutation, the typed command envelope accepts the current qualified Workflow case/completion reference where applicable. If procedure is required, return a safe non-effective pending-evidence receipt with reason procedure-required (distinct from audit pending), carrying the exact command ID, proposal digest, source operation, scope, previous policy/requirement references and expected revision needed for Workflow admission, subject to disclosure authority. Reconcile the same immutable command and consequential input digest when adding current qualification evidence; evidence reference is a separately verified prerequisite, not part of the consequential input fingerprint. Changing consequential inputs requires a new command and, where required, fresh procedure. No approval route is initiated automatically or inferred from the client's display. The user-facing editor binds the definition's supported fields and source operation; required command reason codes are validated stable owner-defined tokens, never unrestricted free text. Every protected operation maps to the listed server-side permission and an exact resource. API authentication, CSRF protection where applicable, rate limits, request-size limits and resource checks are enforced before returning protected information. Hiding a control or applying route middleware is not authorisation. Direct calls cannot skip definition validation, resource scope, optimistic revision checks, procedure evidence, audit gating or custodial restrictions. Lists never become an unscoped discovery endpoint.

Successful commands return committed only when the owner transaction is known. Audit-gated changes distinguish committed, pending evidence, refused and unknown; a timeout is not success and callers reconcile by commandId. Invalid inputs map to 400/422, unauthenticated to 401, forbidden to 403 or safe non-disclosing 404, stale revision/idempotency conflict to 409, bounded rate/size limits to 429/413, and provider unavailability or uncertain completion to 503/202 with a reconciliation reference. A simulation or evaluation outcome is a typed result, not an HTTP error.

### 3.2 Permissions

Authorisation is resource- and scope-specific. Each decision checks installation, account standing, active membership where relevant, tenant isolation, requested policy binding, action, current delegation and assurance. No permission implies another, and no role name or group/tenant hierarchy is built into Policy. The host assigns roles and grants through Authorisation. Apply OWASP ASVS 5.0 Level 2 and relevant Level 3 controls for privileged administration, scoped APIs, tenant isolation, data stores and abuse resistance. Sensitive mutations follow Authentication’s current recency and step-up rules; privileged platform administration uses phishing-resistant authentication as required by the Security Standard. Policy sets no separate assurance threshold.

| Permission | Permitted operation |
|---|---|
| policy.definition:register | Register a domain definition during trusted composition only. |
| policy.definition:view | Discover permitted definition schemas. |
| policy.command:view | Read own or delegated command receipt. |
| policy.metadata:view | List permitted policy metadata. |
| policy.content:view | Read permitted rule content. |
| policy.history:view | Read revision and evidence references. |
| policy:create, policy:amend | Create drafts, propose scoped revisions or discard unreferenced inactive drafts. |
| policy:validate, policy:simulate | Validate or simulate a selected revision. |
| policy:evaluate | Resolve or evaluate only within the caller’s or workload’s authorised scope. |
| policy:activate, policy:withdraw | Change effective policy state or cancel a scheduled successor after all required conditions. |
| policy:export, policy:import | Export permitted bundles or stage imported drafts. |
| policy.evidence:reconcile | Reconcile Policy’s own pending evidence outbox and bounded maintenance claims. |
| policy.custodian:manage | Apply a qualified, source-authenticated custodial instruction. |
| policy.report:view | Read scoped aggregate management reports. |
| policy.operations:view | Read redacted operational readiness. |

Privileged authority changes, platform-wide policy, scope sharing and activation require current server-side authority and the assurance required by the governing authentication and security policy. Policy does not decide assurance thresholds or create platform administrator roles.

### 3.3 Errors

Policy owns stable lower-case dotted codes compatible with Error Normalisation schema 1. The code suffix maps to the stable message key policy.errors.<suffix>. Parameters are omitted by default; an approved schema field path may be supplied, never its value. Categories and retry advice use the shared schema.

| Code | Category | Condition and retry advice |
|---|---|---|
| policy.request.invalid | invalid | Malformed or contradictory request; correct it before retry. |
| policy.definition.unknown | not_found | Definition is not registered; retry only after trusted composition changes. |
| policy.definition.unavailable | unavailable | Required definition version is temporarily unavailable; conditional retry. |
| policy.rule.invalid | invalid | Rule type, operator or reference violates its definition; correct before retry. |
| policy.limit.exceeded | invalid | A fixed request or rule limit is exceeded; retry only with a smaller request. |
| policy.record.not_found | not_found | Record or revision is absent within the authorised scope; no retry. |
| policy.scope.invalid | invalid | Scope is malformed or unsupported by the definition; correct before retry. |
| policy.scope.denied | forbidden | Caller lacks authority for the selected scope; no retry without authority. |
| policy.policy.ambiguous | conflict | Eligible policies have no declared resolution; correct the policy set before retry. |
| policy.clock.unavailable | unavailable | Qualified time is unavailable; conditional retry. |
| policy.revision.conflict | conflict | expectedRevision is stale; retrieve current state before a new command. |
| policy.revision.invalid_transition | conflict | Revision is ineligible for this lifecycle transition; no retry until corrected. |
| policy.procedure.required | conflict | Attempted finalisation lacks the required current qualified Workflow outcome; reconcile the existing non-effective procedure-pending receipt after completion. Initial authorised procedure preparation is a pending result, not this error. |
| policy.procedure.invalid | forbidden | Completion is untrusted, unbound, replayed or incompatible; do not reuse it. |
| policy.procedure.expired | conflict | Completion qualification or issuer authority is expired, contested or revoked; obtain current evidence. |
| policy.audit.pending | unavailable | Evidence delivery is pending and effective state is unchanged; reconcile by commandId. |
| policy.audit.unavailable | unavailable | Audit could not accept required evidence; conditional retry with the same eventId. |
| policy.evidence.unknown | unavailable | Completion or custodial evidence cannot be verified; no state change. |
| policy.idempotency.conflict | conflict | commandId was reused with different input; do not retry with that identifier. |
| policy.privacy.restricted | forbidden | Qualified restriction or hold prevents disclosure or disposition; no retry until authority changes it. |
| policy.import.invalid | invalid | Bundle or definition version is invalid; correct before retry. |
| policy.cursor.invalid | invalid | Cursor is malformed, expired or bound to another scope; restart the query. |
| policy.rate_limited | throttled | Scoped request rate is exceeded; retry after the bounded server delay. |
| policy.storage.unavailable | unavailable | Owner persistence is unavailable; conditional retry. |
| policy.crypto.unavailable | unavailable | Required digest/signature service or profile is unavailable; conditional retry. |
| policy.iam.unavailable | unavailable | Caller or access decision cannot be established; conditional retry. |
| policy.assurance.insufficient | forbidden | Required current assurance is absent; retry only after approved step-up authentication. |

No-policy and indeterminate are typed evaluation results, not errors; neither is silently converted to an allow decision. Validation errors use safe field paths and message keys and never echo supplied values. Unknown, malformed or incompatible errors produce the shared generic safe projection. Raw exceptions, rules, facts, secrets, stack traces and provider messages are never returned. Retry advice is conditional unless Policy can establish that the operation did not commit and the same idempotency key is safe. Error Normalisation projections reveal neither record existence outside scope nor provider detail.

## 4. Roles, permissions and data protection

The trusted caller and assurance come from the host’s IAM suite. Policy asks Authorisation for a current decision on each protected operation, scoped to the precise record or binding. A client-provided tenant, group, person, owner or platform scope is never trusted. Register the complete §3.2 permission catalogue through the IAM suite with Authorisation's resource:action syntax. The exact resource type is the portion before the colon (policy or its declared sub-resource); supply trusted owning-group and tenant for tenant resources, actual personal group for personal records and explicit installation scope for platform resources. Definitions and commands inherit the record's true authorized scope, never creator ownership. All permissions are non-public/non-guest and non-delegable by default; explicitly scoped sharing requires a qualified IAM grant and both authorities. View effect applies to definition, metadata, content, history, command and report view; evaluate, validate and simulate are view effect, other permissions change effect except operations:view. Risk is medium for definition/metadata/command/report view and evaluate/validate; high for content/history view, simulate, create/amend, export/import, activate/withdraw and evidence reconciliation; critical for installation governance, definition registration, custodial management and operator state. For platform-wide use require separately issued installation authority and critical assurance even where ordinary scope risk is lower. Registration confers no grant. Missing identity, stale assurance, ambiguous access, unavailable IAM or changed membership fails closed. Reads, evaluation, mutation, export and custodial operations are separately authorised.

Every record is bound to one installation and governing account/authority. Tenant scope is explicit and enforced in every query; organisation identity is a separate relation. Policy has no anonymous policy-management or evaluation interface. Public notices and legal-policy documents are published through Publisher; Policy exposes only authorised structured policy data. Cross-tenant or cross-organisation sharing requires an explicit owner-authorised binding, receiving-context authorisation and an attributable event. Moving a person, ending membership or changing a parent group never moves policy ownership or grants access.

Policy facts are untrusted input even when supplied by a domain capability. Validate their structure and declared type, process them only for the requested evaluation, and discard them on completion. Do not include them in caches, logs, errors, audit assertions, events or metrics. Policy content and results are confidential to their governing authority and authorised consumers. No browser cache may retain protected policy content across session or context changes.

The host-supplied PostgreSQL owner connection is separate from migration and diagnostic roles. Policy applies prepared parameterised queries and owner-scope filters; tenant-specific composite keys and row-level policies add containment. It does not use a shared schema, public tables, arbitrary SQL or a cross-tenant superuser runtime role. Requests and expression sizes are bounded to prevent resource exhaustion. Repeated validation/evaluation and exports are rate-limited within the authenticated resource scope.

Mandatory architecture and security invariants cannot be represented as tenant-overridable rules. Policy definitions reject outcomes that purport to grant permissions, bypass security controls or assert legal compliance. Legal uncertainty and mandatory constraints remain with Legal Compliance and the domain owner; a missing required constraint is not treated as satisfied. Holds and privacy instructions affect disclosure, export, retention and erasure only through qualified owner-authenticated custodial instructions. Policy makes no legal determination.

### Accountability, logging and audit

Audit owns the durable evidence, integrity and retention of Policy events. Policy submits attributable evidence for policy.record.created, policy.revision.proposed, policy.revision.activated, policy.record.withdrawn, policy.binding.changed, policy.content.viewed, policy.simulation.executed, policy.export.created, policy.custodial-instruction.applied, policy.evidence.reconciled, policy.access.denied, policy.revision.discarded, policy.schedule.cancelled, policy.import.staged and policy.command.intent and policy.command.outcome. Source event codes are registered version 1 with Audit. Use its submit contract: sourceEventId, type, version, targetType/targetId, outcome, occurrenceTime, observationTime, correlation and optional sourceSequence, with authenticated producer and qualified scope; accepted retained receipt is custody only. Where the Audit schema cannot carry an extra reference, retain it in the source's protected command record rather than injecting arbitrary fields. Each assertion links the authenticated producer and actor/workload via the Audit trusted context, action and exact policy/revision through target identifiers, scope through the trusted context, command through correlation and qualified time/outcome. Reason and evidence references remain in the scoped source record where not supported by Audit schema. It contains no rules, facts, secrets or free text. Policy audits rule-content/history and representation disclosure before returning the content; metadata lists need only their authorised query. Routine domain evaluation is not duplicated in Policy Audit; the consuming domain records its own applied outcome with the returned revision references. If required Audit intake is unavailable, protected content is not disclosed and a previously uncommitted governed change remains pending, never effective. Final-outcome evidence for an already committed operation stays pending for reconciliation; do not undo a committed outcome or claim custody.

When Logging is composed, Policy emits structured codes policy.command.rejected, policy.audit.pending, policy.dependency.unavailable, policy.evaluation.indeterminate, policy.storage.failure and policy.outbox.retry_failed at appropriate warning/error levels. Records contain bounded duration, event code, correlation/command ID, provider class and result category only; identifiers are opaque and facts, rule values, user content, secrets and raw errors are excluded. Redacted counts and durations may be sent to Observability without high-cardinality scope, actor or policy labels. Logging or telemetry failure never changes a committed result.

## 5. Dependencies and composition

Policy is an owner of PostgreSQL persistence, not an infrastructure provider. A host supplies its scoped PostgreSQL connection and runs Policy’s migrations and lifecycle within the selected installation. No database schema, migration, credential, network or operator interface is shared with another capability. The infrastructure contract remains the source for provider availability, secure connection allocation, backup, restore and operations.

| Provider or contribution | Requirement and reason | Behaviour when unavailable |
|---|---|---|
| IAM suite via iam-integration: caller-resolution and access-decision-port | Required for caller, standing, assurance and every protected operation. No direct private dependency on Identity, Authentication or Authorisation. | Refuse protected operation; never infer a caller or permit access. |
| Clock: current-time | Required for live effectiveness, expiry and audit timestamps. | Refuse live resolution and time-sensitive mutations; historical simulation remains explicitly non-authoritative only if its required evidence is available. |
| UUID Generator: generate-uuid | Required for owned policy, revision, command and outbox identifiers. | Refuse creation; do not invent a weaker identity. |
| Cryptographic: content-digests, cryptographic-profiles and digital-signatures | Required for canonical revision commitments and independently verifiable representations; signatures only where the selected qualified evidence profile requires them. | No activation without a verified eligible digest/profile; reject evidence requiring a signature when verification fails. |
| Audit: evidence-intake | Required for accountable changes, protected rule-content/history disclosure, simulation and export. Policy owns the durable pending outbox and will not report an unaudited effective change or disclose protected content without its required receipt. | Preserve pending evidence; do not activate or expose a result whose required evidence has not been accepted. |
| Error Normalisation: normalise-error | Required for safe public error projection. | Use only the specified generic safe fallback; never expose raw errors. |
| Workflow: approval-outcome (getOutcome) and procedure-requirement-evidence | Host-bound independent read-only qualification for Policy's procedure-gated commands; Policy contributes current evidence to Workflow's separate verification path. No direct package dependency or reciprocal management call. | Refuse affected change; independent reads continue. |
| Privacy and Legal Compliance | Policy exposes a scoped custodial interface and accepts qualified, source-authenticated instructions; their authorities call Policy through its public interface. Independently bound Legal Compliance hold-instruction reservation/admission is conditionally required for irreversible disposal. | No inbound custodial operation is inferred. Refuse irreversible work without current admission and local fence; independent operations continue. |
| Message Queue: message-handoff | Optional delivery of Policy’s committed events through its own outbox. | Retain and retry outbox events; direct policy reads and evaluation remain correct. |
| Logging: diagnostic-intake; Observability: signal-intake | Optional redacted diagnostics and operational signals. | Core results remain unchanged; no facts, rules or secrets are emitted. |
| Theme Manager: effective-theme; UI: component-library | Optional reusable Policy workspace. | Headless APIs remain available; no unthemed reusable screens are exposed. |

Policy has no Configuration dependency: governed policy records are Policy-owned information, not technical settings. No end-user technical setting is necessary. Host composition selects trusted definition registry, scoped persistence, qualified provider ports and optional delivery/presentation; these are required typed composition inputs, not tenant preferences. Safety ceilings and definition schema are versioned, non-overridable public behaviour. The host may impose tighter request rate and resource ceilings, never weaken security or change rule meaning. Missing or invalid mandatory composition input prevents the affected mode becoming ready; no secret or issuer credential belongs in policy records. Use Infrastructure's owner migration/runtime allocation and PostgreSQL 18 baseline; no additional provider. One composition operation registers ports, permissions, definitions, resources and maintenance with the applicable 50-line capability-specific host budget. It has no Scheduler dependency because effective periods resolve using Clock; the host calls the exported bounded maintenance contribution. It uses no external system or provider-specific rule language. It has no required Search or external cache dependency; authorised filtering is implemented within its own data boundary, and only immutable compiled rule plans may be cached in process by exact revision and definition version. Effective selections and evaluation results are never served from a stale cache. No cache entry crosses installation or scope.

The optional report-source, help, internationalisation, event, maintenance and presentation contributions are public contributions, not reverse dependencies. Domain owners supply definitions and facts through typed public contracts; Policy does not import their private code or call them back. These boundaries keep the actual runtime dependency graph acyclic.

## 6. Presentation, help and internationalisation

### 6.1 Workspace and independent consumption

Provide an optional, complete, independently mountable Policy workspace and individually mountable Catalogue, Detail, Revision editor, Revision comparison, Simulation, Reports and Operations screens. Use the same public Vue screen components for default routes and embedding, not two implementations. A host may suppress default pages independently of component availability or omit presentation entirely without disabling the headless service or explicitly selected HTTP adapter. The host supplies authenticated context, active authorised scope, effective theme, locale and navigation placement through the documented composition contract; a scope selector never confers authority. Policy owns screen state, its typed client, data retrieval, validation, domain interaction, safe outcomes and cleanup. Public component inputs select context, policy/revision or initial permitted filters; emitted navigation/selection intents and configurable destinations allow host embedding without taking over its router or shell. No consumer-written Policy wrapper, local rule evaluator, API adapter or duplicate store is required. Missing Theme Manager effective theme or UI contract disables presentation, not headless functionality. Document component entry points, inputs/events, default page registration, independent screen embedding and minimal composition in root CONTRACT.md under ADR-0012.

Follow the Presentation Standard §2.1–2.2, shared UI design patterns and the accepted Configuration and Logging workspace references. Use a restrained, elegant administration workspace focused on understanding **which rule applies, why it applies, and what happens next**. Apply the host's semantic typography, surface, border, radius, spacing, focus and status tokens, not a separate palette. Use a rounded workspace with consistent heading/toolbar alignment, grouped surfaces, light visual separation and predictable spacing. Reserve accent emphasis for the single primary task per view; secondary and danger actions have distinct visual treatments. Use icon-led labelled links with neutral selected surface and bottom indicator for section navigation; links show current location, buttons indicate in-place selection, and passive badges are never clickable. Status wording, not colour, establishes meaning: ordinary drafts/archived history neutral, effective success, scheduled information, validation/conflict warning, failed/unavailable error, awaiting decision attention. Pending evidence, unknown and restricted are separate labelled conditions, never favourable merely because a badge is coloured.

### 6.2 Visual structure and adaptive behaviour

At the top show a task-specific heading, short explanatory subtitle only when needed, active authorised context label and host-owned Help at the shared top-right. Do not reveal names or protected references in browser title/URL; use opaque IDs, no filter facts in URL. Section navigation contains Catalogue, Reports and Operations when authorised; Detail, editor, comparison and simulation are task destinations with contextual back navigation preserving authorised list state. If Catalogue is unavailable open the first permitted destination (including direct creation if definition discovery and create are permitted); deny if none is authorised. Show a single primary "Create policy" action where authorised, not a generic dashboard of shortcuts. On detail, make the effective revision and the next eligible action prominent; secondary actions remain grouped by purpose, dangerous actions separately labelled and confirmed.

Adapt by available component container, not viewport alone. At generous widths use a main content area and contextual secondary panel (approximately 2:1) when the task benefits from comparison, validation or impact preview. At medium widths keep the main content readable and move secondary information below or into an explicit labelled collapsible region. At narrow widths use one column with a compact, wrapping navigation, inline expandable filters and labelled cards instead of forcing the table across the page. Use the shared semantic table where row comparison matters; any unavoidable two-dimensional scroll is confined to a labelled keyboard-operable region. Preserve one logical DOM order and equivalent actions; no duplicate interactive DOM. Keep text measure readable, allow long labels and opaque digests to wrap, show essential status/date text at all sizes and let action groups wrap below records. Do not require hover, dragging, precise pointer gestures or colour perception. Optional drag reorder must have keyboard/button equivalents; reordering display alone never changes rule priority. Use standard shared UI primitives, accessible focus, stable headings, visible error summaries, meaningful accessible names, reduced motion, forced colours, localised expansion and RTL. Target touch controls at least 44 × 44 CSS pixels; no sticky toolbar obscures focused content. Use semantic headings, one main landmark at the page level (embedded parts use labelled regions), and live announcements for qualified result changes.

### 6.3 Screen catalogue and authorised journeys

Routes below are default presentation destinations under the host's Policies entry; hosts may place the same components elsewhere. All permissions are exact §3.1–3.2 grants, scoped and rechecked for every disclosure/action. No new HTTP operation or permission is implied by a tab, local control, navigation link or optional report panel.

| View and default route | Layout, information and actions | Public operations and permissions |
|---|---|---|
| Catalogue — /policies | Heading, current scope, optional authorised summary of effective/scheduled/draft/review-due counts, search/filter toolbar and grouped record list. Show title, definition, scope, lifecycle state, effective interval, review date and revision where permitted; clickable title opens detail, row contextual actions only with applicable authority. Search bounded title/reference; filters definition, authority/scope, status and time; date controls expose time zone; visible active filters, clear individual/reset all, supported stable sort, cursor next/previous with bounded page size and observation time. Do not display summary counts if report access absent. Empty catalogue offers Create when permitted; no matches offers clearing filters. | listPolicies (policy.metadata:view); optional getManagementReport (policy.report:view); detail navigation getPolicy (policy.content:view); creation opens definition picker, not an immediate mutation. |
| Policy detail — /policies/:id | Top summary shows title, current applicability, governing authority and exact scope, definition/version, effective/review dates, current and scheduled successor if any. Main section presents plain-language rules in declared priority order; each rule displays stable ID, readable condition, outcome and required procedures. Separate explicit binding/precedence panel lists each authorised target, scope type and declared precedence/combination; never imply inherited access or undisclosed bindings. History section has revision rows with lifecycle, qualified date, digest summary and safe provenance/evidence references; copy opaque references only when permitted. Show full digests on demand and links to Workflow/Audit only through those owners' authorised destinations. Current, scheduled, draft, discarded, superseded, expired and withdrawn remain distinct. | getPolicy and getRevision (policy.content:view), listRevisions (policy.history:view). Open editor, comparison or simulation using their permissions; activation, withdrawal, scheduled cancellation and draft discard use the actions below. |
| Definition picker / new policy — /policies/new | Step 1 Identity: searchable authorised definition catalogue showing owner, version, meaning, permitted scopes, source operations and retention constraint; select an exact version and show source meaning before continuing. Step 2 Scope: governing authority, title, description, permitted explicit bindings with type/target selectors and definition-supplied precedence explanation. Step 3 Rules and timing: use the Revision editor below. Step 4 Review and save: show changes, scope, interval, reason-code selector and any required prior-policy procedure. Save draft is primary; no activate-in-one-click. Back/Next preserves local inputs within the same authorised context; no claim that draft exists before committed receipt. | listDefinitions (policy.definition:view), createPolicy (policy:create); after successful save navigate to the returned revision and use validatePolicy (policy:validate) if granted. Context selections use only host-authorised IAM context, never unrestricted directories. |
| Revision editor — /policies/:id/revise | Show baseline revision, definition/version and live-versus-draft distinction in header. An explicit local section sequence covers details and scope, rules, effective period/review date, review and Save draft. Load existing immutable snapshot, preserve baseline and use full replacement semantics. Offer constrained rule creation, duplication into a new local rule ID, removal with confirmation if populated and explicit priority edit. The definition is the authority: present only permitted typed facts, compatible operator and operand controls, outcomes and procedure IDs/parameters; inactive or incompatible definition is a visible refusal, not a silently migrated rule. Use readable nested condition groups (all/any/not), visible indent and connector labels, and accessible Add condition/group, Remove and Move controls where appropriate, never free-form executable text. Each row has fact or literal operand, typed operator and required compatible operand; use booleans, declared enums/sets, bounded text/identifiers, exact decimals/integers and localised time entry with canonical UTC preview. Display rule, nesting and byte limits, show why a control is disabled, and prevent malformed groups before save. Do not auto-invent priority, bindings, procedure arguments or default outcome. Separate immutable definition constraints from editable values. Preserve corrupt or failed input for correction only within the same authorised context; validate saved revision through the server, not a local decision. | getRevision (policy.content:view), listDefinitions (policy.definition:view), revisePolicy (policy:amend), validatePolicy (policy:validate). Same expected record revision and stable command ID for reconciliation; no overwriting newer revision. |
| Revision comparison — /policies/:id/revisions/:revision | Show baseline and selected revision headers with explicit effective/draft history; side-by-side aligned fields/rules/bindings with added, removed, changed and unchanged labels. At narrow widths stack before/after pairs rather than two entire documents; unchanged groups may collapse, but no changed condition, priority, scope, date, outcome or procedure is hidden. Same stable rule IDs establish correspondence; unmatched IDs show removal/addition, not inferred identity. Display authoritative digest and source definition version; difference rendering is informational, not an impact or authority prediction. | getRevision (policy.content:view) for each independently permitted revision; listRevisions (policy.history:view) to choose comparison target. No alternate revision is disclosed on partial grant. |
| Simulation — /policies/:id/revisions/:revision/simulate | Prominent "Simulation — not a live decision" on input and result. Show exact candidate/definition/revision, permitted scope and selected hypothetical time; schema-derived fact entry grouped by required/optional and type. Distinguish missing from false, zero and empty; never infer values. Run simulation explicitly, reset clears transient facts and results. Result panel shows authoritative returned status, outcome if resolved, relevant permitted revision references, safe explanation/reason keys and required procedural conditions; no applicability, unknown, unavailable and conflict are visually distinct. Show matched rule IDs only if returned and permitted; no locally inferred trace. On wide views form and result sit beside one another; narrow views follow in logical order. Read-only validation is available separately; show findings by field/rule and navigate to editable draft when authorised. No persisted facts, local history or exported simulation data. | getRevision (policy.content:view), validatePolicy (policy:validate), simulatePolicy (policy:simulate). Reset/local navigation is not a mutation. |
| Effective change review — within detail/revision | Explicit action-labelled review panel or dialogue: activate now or schedule only according to saved revision interval; changing dates requires a new draft, never an activation override. Show current and candidate revision, exact authorised affected scope, local time zone and canonical UTC boundary, prior/successor treatment, reason and whether evidence/assurance is required. Withdraw explains termination and cancellation of any scheduled successor; cancel scheduled explains preservation of current predecessor; discard identifies only eligible unreferenced inactive draft. Confirm using specific action wording, not "OK". If procedure applies, use Workflow's owner journey: submit the Policy-issued bound request using Workflow requestApproval (workflow.case.request), navigate to the permitted case using getCase (workflow.case.read) and observe qualified outcome through getOutcome (workflow.outcome.read) where the caller holds the relevant grant. The host's separately trusted qualification port remains authoritative for Policy finalisation; the UI cannot assert approval. Show case reference and current qualified status only where permitted; no local vote or inferred approval. Return to source command and recheck receipt/current qualification. | validatePolicy (policy:validate) where authorised; activatePolicy and cancelScheduled (policy:activate), withdrawPolicy (policy:withdraw), discardDraft (policy:amend); getCommandReceipt (policy.command:view) when available. Workflow owns request/approval and outcome, not Policy. |
| Portability — within Catalogue/detail | Import shows selected bounded JSON bundle, destination scope, explicitly mapped bindings and source provenance, size/item limits and inactive-draft consequence; no implicit activation or authority transfer. Submit selected bundle once; show item-specific safe validation findings or created draft references. Export lets the authorised user select revision(s), scope and destination as applicable; show data sensitivity and explicit confirmation, successful authenticated retrieval only. Cancel file selection/download safely; no public link, client cache or cross-scope clipboard operation. | importPolicy (policy:import), exportPolicy (policy:export); listDefinitions (policy.definition:view) or getRevision (policy.content:view) only for independently permitted previews. |
| Reports — /policies/reports | Simple metric surfaces and accessible grouped table with permitted definition/scope and period filters, as-of and coverage. Show recorded lifecycle/review counts only; do not portray these as evaluation history, control effectiveness or legal compliance. Counts link to corresponding permitted catalogue filters only if metadata access exists; no unsupported drill-down or unrestricted export. Missing/partial counts explicitly labelled rather than zero. | getManagementReport (policy.report:view); optional listPolicies (policy.metadata:view). Reporting owner may consume the authorised report contribution through its own screens; no duplicated report designer. |
| Operations — /policies/operations | Restricted readiness summary, dependency class and qualified availability, pending evidence age, exhausted delivery count, last maintenance scan and scoped recovery controls. Separate operation receipt panel permits lookup by command ID, explains pending/committed/refused/unknown and records safe next action. Recovery confirms exact scoped event identifiers and retains command/event identity; no force activation, receipt rewriting, raw logs, credentials, cross-tenant aggregate or unrestricted maintenance command. | getReadiness (policy.operations:view), getCommandReceipt (policy.command:view), reconcilePendingEvidence (policy.evidence:reconcile). Headless retryMaintenance remains server-only. |

The operation catalogue is authoritative; pure representation evaluation, live domain evaluation, registration, custodial instructions, maintenance and qualification are deliberately trusted/headless surfaces, not end-user screens. A host's Workflow, Audit, IAM, Reporting or other source-owned destination requires its own grant and independently composed public navigation; missing owner destination leaves a safe contextual explanation, not an alternative implementation. Do not treat the ability to view a policy as the ability to change it or view historical content.

### 6.4 Interaction, feedback and recovery

Render only authorised actions and fields; if an authorised action is currently ineligible explain the applicable safe reason and next required step (for example save a draft first, change the date, complete the procedure or obtain assurance). Do not reveal that an inaccessible identity, binding, record or action exists. Use server-authorised context on initial load and every command, not locally calculated permission. No hidden control substitutes for server enforcement. When entering restricted content or a consequential action, present required IAM assurance/step-up through the host without Policy implementing authentication.

Each view distinguishes initial loading (stable layout, progress/status announcement), confirmed empty, filtered no matches, partial or restricted, stale, denied, unavailable and error. Keep explicit as-of and coverage where applicable; absence of an authorised value is not zero. Use bounded, debounced server filters and cursor paging; cancel superseded requests and do not fetch hidden panels. Never display stale effective selection as current. Local text, status and control state must reflect the current authorised response. Report error at the relevant field and in an accessible summary with a link to the field; use inline feedback for recoverable errors, a qualified alert for blocking conditions and a persistent receipt for pending/uncertain commands. Preserve editable input on correctable validation/conflict only within the same permitted context; stale revision requires fresh baseline and deliberate reapply, never automatic overwrite or silent merge. Show validation as structurally valid, not approved or legally compliant. Confirm successful draft creation separately from effective activation; scheduled revision, procedure pending, audit pending, refusal and unknown remain distinct. Guard against double submission and reconcile the original command identity rather than resubmit uncertain mutations. If receipt access is absent, show only the permitted command response and safe escalation, never another user's receipt. If a command is pending, prevent conflicting submissions and offer safe authorised resume/reconcile. Warn before discarding unsaved edits; Cancel returns to prior context without implicit save. Maintain focus on first invalid field or error summary, restore focus on dialogue closure and announce committed state/route changes.

On account/session, tenant/organisation/group, scope, authority or permission change, cancel obsolete requests and subscriptions, clear records, filters, cursors, transient simulation facts/results, command forms, pending downloads and protected caches before loading the new context. Reject late responses by instance and context. Independently embedded instances and concurrent tabs isolate interaction state; do not share protected browser storage, URL facts or cached responses. Policy administration pages are never framed, cached or sent as a Referer; user content is rendered as safe plain text. Do not place names or contact information in titles or URLs. Provide responsive equivalent journeys and keyboard operation, accessible status/error announcements and all standard screen checklist controls under WCAG 2.2 AA.

### 6.5 Help and internationalisation

Policy owns release-compatible native help/ topics and stable context identifiers: policy.catalogue, policy.scope, policy.rules, policy.revisions, policy.simulation, policy.activation, policy.procedure, policy.portability, policy.reports, policy.recovery and policy.developer. Present short field-level explanations of condition semantics, priority, scope, unknown facts and effective dates in the workflow; contextual assistance is additional, never required for basic task completion. Host's single global top-right Help resolves the active permitted screen/topic; no competing help system or required runtime Help dependency. Help follows the same permissions as the described content and never exposes hidden policy; no restricted resources enter public bundles. Developer help documents composition, screen embedding, registration, typed schemas, independent representation, receipt reconciliation, failure semantics and examples without private source access. Contribute through ADR-0011/0022.

Policy owns i18n/ messages under policy namespace with complete en-GB source catalogue and compatible approved variants. Stable families screen.<view>.*, field.<name>, action.<operation>, status.<state>, operator.<operator>, predicate.<kind>, validation.<constraint>, reason.<code>, permission.<permission>, help.<topic>, accessibility.<announcement> and the exact §3.3 error message keys cover every screen, field, action, state, control, help topic and accessible label. Domain definition supplies its own localisable meaning, fact, operator/outcome and procedure labels; no inferred meaning when unsupported. Validate message collisions, release compatibility, placeholders and locale variants; host may override validated wording without changing semantics. Use approved typed parameters only (bounded authorised label, number/count, qualified time, stable reference), never raw exceptions, fact values or secrets. Host selects effective locale and approved fallback to en-GB; use BCP 47, CLDR/ECMA-402, direction, plurals and accessible announcements. Dates retain canonical UTC semantics with explicit time zone and ambiguity correction in local date entry. Source-authored descriptions remain in their original language; approved translations are display-only, not executable semantics or evidence. No hard-coded interface text or parallel preference store.

## 7. Acceptance criteria

Independent contract conformance and eventual implementation acceptance require an independent implementation to meet all of the following without deciding domain semantics or asking routine functional questions:

1. A headless consumer can register a versioned domain definition, create and revise a scoped draft, validate and simulate it, activate or withdraw it, resolve current policy and evaluate transient typed facts using only the documented public operations.
2. Every public operation has its owned purpose, exact typed input/output, permission and HTTP mapping where applicable. Every endpoint invokes the same server-side operation and checks; direct invocation cannot bypass scope, validation, procedure, revision, audit or custodial controls.
3. Identical facts, definition version, policy revisions and qualified evaluation time produce the same result. Missing facts, invalid definitions, ties, no applicable policy, unavailable providers and stale revisions remain distinguishable; no unknown result grants access or business success.
4. Changes are immutable, attributable and idempotent. Concurrent revisions conflict explicitly. Current Workflow qualification binds the exact command, scope and digest; invalid, expired, replayed, contested or unrelated evidence is refused. No reciprocal package or management dependency exists.
5. Audit failure preserves pending evidence and never reports an unaudited revision as effective. Retry and reconciliation do not duplicate changes or events. Restore preserves revisions, digests and outbox state.
6. A principal in one account, tenant, organisation, group or personal scope cannot list, read, evaluate, change, export or infer another scope’s policies without an explicit authorised binding. Parentage, membership, group hierarchy and policy inheritance confer no access.
7. No raw evaluation facts, credentials, secrets or policy contents enter logs, errors, metrics or events. Custodial instructions are source-authenticated, scoped, auditable and respect applicable holds and retention classes.
8. The rule engine rejects undeclared types/operators, arbitrary code, excessive depth/nodes/bytes and unsupported definitions before execution; bounded queries and evaluation complete without partial effects under concurrency and resource exhaustion.
9. Events are committed after their owning transaction, deduplicate by eventId and omit confidential facts. Reports are scoped, current and do not imply a stored evaluation history. Export/import preserves provenance while importing only as inactive drafts.
10. Optional providers fail according to section 5; there is no hidden fallback, private source import, cross-schema access, cross-store atomicity claim or dependency cycle. Infrastructure remains responsible for provider provisioning and recovery.
11. G2/G3/G4: Independently mount the whole workspace and each §6 screen in a minimal compatible host, with default pages disabled and with two separately scoped instances. Verify every local action and protected disclosure against §3.1–3.2; exercise catalogue → definition picker → guided rule creation → saved draft → server validation → revision comparison → simulation → governed activation/scheduling → cancellation/withdrawal, and import/export, reports and command recovery. Verify no retained transient facts, stale-context disclosure, conflicting duplicate mutation or UI-only authorisation. Verify layouts at 320, 390, 768, 1024, 1440 and 1920 CSS pixel widths, narrow embedded containers, tablet orientations, light/dark/forced-colour modes, text expansion, zoom, RTL, touch and keyboard/screen reader. Confirm one logical reading/focus order, no clipping/obscured controls, equivalent mobile workflows, explicit non-colour states, safe partial/empty/unknown and pending recovery, no serious or critical axe findings, complete message keys and applicable Presentation Standard screen checklist. Obtain recorded owner manual visual/usability approval against the Configuration/Logging references, separately from automated evidence. Headless use remains complete when presentation is not composed.
12. G2/G3: With PostgreSQL 18 and real declared providers, exercise 10,000 records per installation, 1,000 revisions per record, 100 concurrent authorised users and 20 live evaluations per second at 256 nodes/revision on a representative 4-vCPU/8-GiB host; p95 of pure evaluation at most 10 ms, p95 scoped live evaluation/list at most 250 ms excluding separately measured external provider latency, and p95 local committed draft operation at most 500 ms excluding independent evidence latency. Cap candidate resolution at 64 revisions/16,384 nodes, 100 list items, 100 import items and 1 MiB bundle, 128-character search, 60 commands/minute per actor and 300 per scope, and 20 concurrent evaluations per scope; never truncate an authoritative resolution to produce a positive result. Bound provider calls to five seconds and overall interactive request to ten seconds; return truthful pending/unknown and reconcile by command ID. Verify fair scope isolation and predictable refusal on exhaustion. Report actual deployment measurements rather than claiming a universal SLA.
13. G3/G4: Exercise initial governance, authorised definition discovery, immutable binding change, scheduled replacement and cancellation, prior-version procedure qualification, direct invocation bypass attempts, unknown Audit commit and replay, disposal and hold/restore reconciliation, optional delivery outage and recovery, live representation currentness and independent host integration. Check all seven-section mappings in both directions and demonstrate the host composition budget; no operation or permission is orphaned. Use real infrastructure, validate applicable migrations, authorised retrieval, error and evidence projections, accessibility and composed visual acceptance.
14. G1 acceptance assesses the full design against CDC-01–38, reconciles this record, artefact.json and architecture index, and receives owner acceptance through the protected architecture PR. No implementation, test, build, CI, integrated acceptance or production-readiness claim follows from this conceptual design.




## 8. Exact target interface

### 8.1 Exports, registration and lifecycle

Root exports are the following named types and functions. The optional Nuxt layer is the `@nuxt-layers/policy/nuxt` entry; `@nuxt-layers/policy/presentation` exports the Vue components below. No implicit installation or module side effects, automatic default policies, direct domain calls or shared database access. Compose once per installation; duplicate compatible registrations are idempotent, incompatible ones refuse readiness. Host owns the server event/context and provider choice, Policy owns mapping and registration. The host supplies owner migration and runtime pools separately, and invokes maintenance at the stated cadence. No browser exports contain authority, pool, issuer, or privileged implementation; presentation consumes the typed HTTP adapter or equivalent Policy-owned client.

~~~ts
export type Id = string
export type Uuid = string
export type Instant = string // RFC 3339 UTC milliseconds
export type Version = string // semantic version
export type Decimal = string // canonical exact decimal, see below
export type ScopeKind = 'installation'|'account'|'tenant'|'organisation'|'group'|'person'|'resource'|'activity'
export type AuthorityKind = 'account'|'organisation'|'domain'|'platform'
export type Scope = { installationId: Id; kind: ScopeKind; id: Id; tenantId: Id|null;
  ownerAccountId: Id|null; owningGroupId?: Id; organisationId?: Id }
export type ScopeSelector = Omit<Scope,'installationId'>
export type Ref = { owner: Id; type: Id; id: Id; scope: Scope; revision?: Id }
export type Authority = { kind: AuthorityKind; id: Id }
export type Interval = { effectiveFrom: Instant; effectiveUntil?: Instant }
export type Digest = { profile: string; version: 1; value: string }
export type Scoped = { scope: ScopeSelector }
export type PolicyKey = Scoped & { policyId: Uuid }
export type RevisionKey = PolicyKey & { revision: Uuid }
export type Fact = boolean | string | readonly string[]
export type Facts = Readonly<Record<Id, Fact>>
export type FactType = 'boolean'|'string'|'integer'|'decimal'|'instant'|'identifier'|'enum'|'enum-set'
export type FactDeclaration = { name: Id; type: FactType; required: boolean; descriptionKey: string;
  maxLength?: number; min?: Decimal; max?: Decimal; values?: readonly string[]; maxItems?: number }
export type Operator = 'eq'|'ne'|'in'|'not-in'|'lt'|'lte'|'gt'|'gte'|'contains'|'not-contains'
export type Operand = { kind:'fact'; name: Id } | { kind:'literal'; type:FactType; value:Fact }
export type Predicate = { kind:'and'|'or'; children:readonly Predicate[] } |
  { kind:'not'; child:Predicate } | { kind:'compare'; operator:Operator; left:Operand; right:Operand }
export type Requirement = { id:Id; parameters:Facts }
export type Rule = { id:Id; priority:number; predicate:Predicate; outcome:Id; requirements:readonly Requirement[] }
export type Combination = { inputs:readonly Id[]; outcome:Id; procedures:'union' } |
  { inputs:readonly Id[]; outcome:'indeterminate'; procedures:'none' }
export type ProcedureDefinition = { id:Id; descriptionKey:string; route:Ref; parameters:readonly FactDeclaration[] }
export type RetentionClass = { id:Id; trigger:Id; periodSeconds?:number; completionEvent?:Id;
  disposition:'archive'|'erase'; holdTreatment:'block-disposal'; indefiniteBasis?:Ref }
export type Definition = { id:Id; version:Version; owner:Id; titleKey:string; descriptionKey:string;
  authorityKinds:readonly AuthorityKind[]; scopeCombinations:readonly (readonly ScopeKind[])[];
  sourceOperations:readonly Id[]; facts:readonly FactDeclaration[]; operators:readonly Operator[];
  outcomes:readonly Id[]; precedence:readonly {kind:ScopeKind; rank:number}[];
  combination:readonly Combination[]; procedures:readonly ProcedureDefinition[];
  absence:'permitted'|'missing-coverage'; retentionClass:RetentionClass; reasonCodes:readonly Id[] }
export type Binding = { id:Uuid; scope:ScopeSelector; precedence:number; combinationKey?:Id;
  parent?:{policyId:Uuid;revision:Uuid}; authorityEvidence?:Ref }
export type Draft = Interval & { definitionId:Id; definitionVersion:Version; title:string;
  description?:string; authority:Authority; bindings:readonly Binding[]; rules:readonly Rule[]; reviewDueAt?:Instant }
export type RecordState = 'draft'|'active'|'scheduled'|'pending_evidence'|'withdrawn'|'expired'
export type RevisionState = 'draft'|'pending_evidence'|'scheduled'|'effective'|'superseded'|'withdrawn'|'expired'|'discarded'
export type PolicyMetadata = { policyId:Uuid; scope:Scope; title:string; authority:Authority;
  definitionId:Id; definitionVersion:Version; state:RecordState; recordRevision:number;
  activeRevisionId?:Uuid; scheduledRevisionId?:Uuid; pendingRevisionId?:Uuid;
  effective?:Interval; reviewDueAt?:Instant; withdrawalAt?:Instant; createdAt:Instant; updatedAt:Instant }
export type RevisionMetadata = Interval & { policyId:Uuid; revisionId:Uuid; revisionNumber:number;
  definitionId:Id; definitionVersion:Version; state:RevisionState; reviewDueAt?:Instant;
  digest:Digest; predecessorRevisionId?:Uuid; evidence:readonly Ref[] }
export type Revision = RevisionMetadata & { draft:Draft; definition:Definition; provenance:readonly Ref[] }
export type PolicyDetail = { record:PolicyMetadata; current?:Revision; scheduled?:Revision }
export type RevisionReference = { ref:Ref; recordRevision:number; revisionNumber:number; digest:Digest }
export type EvaluationStatus = 'resolved'|'no_applicable_policy'|'not_yet_effective'|'expired'|'superseded'|'indeterminate'|'invalid'|'unavailable'
export type ResolvedRequirements = readonly { requirement:Requirement; route:Ref; definition:Ref }[]
export type EvalBase = { evaluatedAt:Instant; definition:Ref; revisions:readonly RevisionReference[];
  winningScopes:readonly Scope[]; reasons:readonly Id[]; validUntil?:Instant; requiredProcedures:ResolvedRequirements }
export type Evaluation = EvalBase & ({status:'resolved';outcome:Id;validUntil:Instant} |
  {status:Exclude<EvaluationStatus,'resolved'>;outcome?:never})
export type Resolution = Omit<EvalBase,'requiredProcedures'> & {status:EvaluationStatus}
export type Simulation = { mode:'simulation'; result:Evaluation; matchedRuleIds?:readonly Id[] }
export type OperationBinding = { operation:Ref; operationKey:Id; subjectRevision?:Id; proposalDigest:Digest }
export type ProcedureBinding = { commandId:Uuid; operation:OperationBinding; actor:Ref; scope:Scope;
  expectedRevision?:number; previous:readonly RevisionReference[]; requirements:ResolvedRequirements }
export type PolicyCaseProof = ProcedureQualification & {caseRef:Ref;covered:ResolvedRequirements;
  stageProofs:readonly Ref[];audit:readonly Ref[];evaluatedAt:Instant}
export type ProcedureEvidence = { caseRef:Ref; completionRef?:Ref }
export type ProcedureQualification = {status:'approved'|'rejected'|'pending'|'invalid'|'unavailable';
  binding:ProcedureBinding; routeRevision?:Ref; completion?:Ref; validUntil?:Instant; reasons:readonly Id[]}
export type Command = {commandId:Uuid; reason:Id; procedure?:readonly ProcedureEvidence[]}
export type ExistingCommand = Command & {expectedRevision:number}
export type CommandValue = { policyId:Uuid; revisionId?:Uuid; recordRevision:number; state:RecordState;
  effectiveAt?:Instant; evidence?:Ref }
export type ErrorCode =
  'policy.request.invalid'|'policy.definition.unknown'|'policy.definition.unavailable'|'policy.rule.invalid'|
  'policy.limit.exceeded'|'policy.record.not_found'|'policy.scope.invalid'|'policy.scope.denied'|
  'policy.policy.ambiguous'|'policy.clock.unavailable'|'policy.revision.conflict'|'policy.revision.invalid_transition'|
  'policy.procedure.required'|'policy.procedure.invalid'|'policy.procedure.expired'|'policy.audit.pending'|
  'policy.audit.unavailable'|'policy.evidence.unknown'|'policy.idempotency.conflict'|'policy.privacy.restricted'|
  'policy.import.invalid'|'policy.cursor.invalid'|'policy.rate_limited'|'policy.storage.unavailable'|
  'policy.crypto.unavailable'|'policy.iam.unavailable'|'policy.assurance.insufficient'
export type SafeError = {code:ErrorCode|'error-normalisation.internal'; messageKey:string;
  category:string; retry:'no'|'conditional'; field?:string}
export type Envelope = { contractVersion:1; requestId:Id; correlationId:Id }
export type Result<T> = Envelope & ({certainty:'confirmed';status:'ok';value:T} |
  {certainty:'confirmed';status:'refused';error:SafeError} |
  {certainty:'unknown';status:'unavailable';error:SafeError})
export type Receipt<T> = Envelope & {commandId:Uuid} & (
  {certainty:'confirmed';status:'committed';value:T} |
  {certainty:'confirmed';status:'pending_evidence';reason:'procedure-required'|'audit-pending';
    candidate?:CommandValue;procedureRequest?:ProcedureBinding} |
  {certainty:'confirmed';status:'refused';error:SafeError} |
  {certainty:'unknown';status:'unknown';error:SafeError})
export type PageRequest = {cursor?:string;limit?:number}
export type Coverage = 'complete'|'partial'|'restricted'|'unknown'
export type Observation = {asOf:Instant;coverage:Coverage;watermark:Id}
export type Page<T> = Observation & {items:readonly T[];nextCursor?:string}
export type DefinitionQuery = Scoped & PageRequest & {owner?:Id;definitionId?:Id}
export type PolicyFilter = {definitionIds?:readonly Id[];authorityKinds?:readonly AuthorityKind[];
  authorityIds?:readonly Id[];statuses?:readonly RecordState[];effective?:Interval;reviewDue?:Interval;
  search?:string;sort?:'effective'|'title'|'updated';direction?:'asc'|'desc'}
export type PolicyQuery = Scoped & PageRequest & PolicyFilter
export type Validation = {valid:boolean;compatible:boolean;digest?:Digest;
  findings:readonly {code:ErrorCode;field:string;messageKey:string}[]}
export type EvaluationInput = Scoped & {definitionId:Id;facts:Facts;operation:OperationBinding}
export type RepresentationInput = Scoped & {definitionId:Id;operation:OperationBinding}
export type Representation = Observation & {scope:Scope;operation:OperationBinding;definition:Definition;
  revisions:readonly Revision[];references:readonly RevisionReference[];validUntil:Instant;digest:Digest}
export type Calculation = { mode:'representation'; authoritative:false; result:Evaluation }
export type Qualification = {result:Evaluation;transition:'unchanged'|'replace'|'withdrawn'|'unknown'}
export type Bundle = {schemaVersion:1;asOf:Instant;source:Scope;items:readonly Revision[]}
export type ImportInput = Scoped & Command & {bundle:Bundle;authority:Authority;
  bindings:readonly {sourceBindingId:Uuid;destination:ScopeSelector}[]}
export type DispositionAction = 'restrict'|'release'|'hold'|'release_hold'|'correct'|'export'|'archive'|'erase'
export type CustodialInstruction = RevisionKey & {instructionId:Id;action:DispositionAction;issuer:Ref;
  issuerEvidence:Ref;basis:Ref;expiresAt?:Instant;releasesInstructionId?:Id;correction?:Draft}
export type Disposition = {instructionId:Id;status:'applied'|'restricted'|'refused'|'unknown';
  resource:Ref;receipt?:Ref;correctedRevision?:Ref;exported?:Bundle;error?:SafeError}
export type ReportInput = Scoped & {definitionIds?:readonly Id[];period:Interval;
  groupBy:readonly ('definition'|'scope')[]}
export type ReportMeasure = 'drafts'|'active'|'scheduled'|'withdrawn'|'reviewDue'
export type ReportCoverageCounts = Readonly<Record<ReportMeasure,{eligible:number;known:number;missing:number}>>
export type Report = Observation & {period:Interval;rows:readonly {definitionId?:Id;scope?:Scope;
  drafts:number|null;active:number|null;scheduled:number|null;withdrawn:number|null;reviewDue:number|null;
  measureCoverage:ReportCoverageCounts}[]}
export type ReconcileInput = Scoped & {ids?:readonly Id[];limit?:number}
export type MaintenanceResult = {items:readonly {id:Id;status:'pending'|'acknowledged'|'rejected'|'unknown'|'exhausted';
  attempts:number;receipt?:Ref}[];asOf:Instant}
export type Readiness = {ready:boolean;dependencies:readonly {id:Id;required:boolean;
  status:'ready'|'unavailable'|'unqualified'|'disabled'}[];oldestPendingMilliseconds?:number;
  exhaustedCount:number;lastScan?:Instant}
export type PolicyEvent = {schemaVersion:1;eventId:Uuid;source:'policy';
  type:'policy.record.created'|'policy.revision.proposed'|'policy.revision.activated'|
  'policy.record.withdrawn'|'policy.binding.changed'|'policy.schedule.cancelled'|
  'policy.revision.discarded'|'policy.import.staged'|'policy.custodial-instruction.applied';
  policyId:Uuid;revisionId?:Uuid;recordRevision:number;scope:Scope;authority:Authority;
  committedAt:Instant;correlationId:Id;commandId:Uuid;outcome:Id}
export interface PolicyService<C> {
  registerDefinitions(c:C,input:readonly Definition[]):Promise<Result<readonly Ref[]>>
  listDefinitions(c:C,input:DefinitionQuery):Promise<Result<Page<Definition>>>
  createPolicy(c:C,input:Scoped & Command & {draft:Draft}):Promise<Receipt<CommandValue>>
  listPolicies(c:C,input:PolicyQuery):Promise<Result<Page<PolicyMetadata>>>
  getPolicy(c:C,input:PolicyKey):Promise<Result<PolicyDetail>>
  listRevisions(c:C,input:PolicyKey & PageRequest):Promise<Result<Page<RevisionMetadata>>>
  getRevision(c:C,input:RevisionKey):Promise<Result<Revision>>
  revisePolicy(c:C,input:PolicyKey & ExistingCommand & {baseRevisionId:Uuid;draft:Draft}):Promise<Receipt<CommandValue>>
  validatePolicy(c:C,input:RevisionKey):Promise<Result<Validation>>
  simulatePolicy(c:C,input:RevisionKey & {facts:Facts;at?:Instant;operation:OperationBinding}):Promise<Result<Simulation>>
  resolvePolicy(c:C,input:Scoped & {definitionId:Id}):Promise<Result<Resolution>>
  evaluatePolicy(c:C,input:EvaluationInput):Promise<Result<Evaluation>>
  activatePolicy(c:C,input:RevisionKey & ExistingCommand):Promise<Receipt<CommandValue>>
  withdrawPolicy(c:C,input:PolicyKey & ExistingCommand):Promise<Receipt<CommandValue>>
  cancelScheduled(c:C,input:RevisionKey & ExistingCommand):Promise<Receipt<CommandValue>>
  discardDraft(c:C,input:RevisionKey & ExistingCommand):Promise<Receipt<CommandValue>>
  getCommandReceipt(c:C,input:Scoped & {commandId:Uuid}):Promise<Result<Receipt<CommandValue|readonly CommandValue[]>>>
  exportPolicy(c:C,input:PolicyKey & {revisions:readonly Uuid[]}):Promise<Result<Bundle>>
  exportPolicy(c:C,input:MetadataExportInput):Promise<Result<MetadataExport>>
  importPolicy(c:C,input:ImportInput):Promise<Receipt<readonly CommandValue[]>>
  reconcilePendingEvidence(c:C,input:ReconcileInput):Promise<Result<MaintenanceResult>>
  applyCustodialInstruction(c:C,input:CustodialInstruction):Promise<Result<Disposition>>
  getManagementReport(c:C,input:ReportInput):Promise<Result<Report>>
  getRepresentation(c:C,input:RepresentationInput):Promise<Result<Representation>>
  qualifyEvaluation(c:C,input:EvaluationInput & {prior:Evaluation;binding:OperationBinding}):Promise<Result<Qualification>>
  retryMaintenance(c:C,input:ReconcileInput):Promise<Result<MaintenanceResult>>
  getReadiness(c:C):Promise<Result<Readiness>>
}
export function evaluateRepresentation(input:{representation:Representation;facts:Facts;at:Instant;
  operation:OperationBinding}):Calculation
~~~

Fact representations: boolean is JSON boolean; enum-set is a duplicate-free bounded array of NFC enum tokens; all other values are strings interpreted only using the exact registered declaration. Numeric strings have no sign for positive numbers, no leading zero except zero, no exponent, no trailing fractional zero or negative zero. Enforce the 18 significant-digit and six fractional-digit ceilings, and definition-specific ranges without binary rounding. Integers have no decimal separator. A literal has its own declared type; a fact reference inherits its declaration. Unknown fields, duplicate IDs, unsupported operator pairs and mismatching literal types are errors. Equality compares exact typed values (sets by membership); set containment requires a declared set on the left and member on the right; membership requires a compatible declared set on the right. Ordered comparisons compare exact numeric or UTC values. Combination inputs are unordered multisets of highest-ranked declared outcomes, with duplicate requirements collapsed only when their typed parameters match exactly. Registration validates exhaustive finite combination coverage of admissible outcomes and procedure compatibility; ambiguity or exhaustion refuses rather than guessing. Time uses canonical UTC milliseconds and no leap seconds. All text limits count Unicode scalar values; byte limits count canonical UTF-8. IDs use the stated token limits; UUIDs use canonical UUID text. All quantities named count, revision or priority are safe integers within their stated ranges. No native Date, BigInt or undefined values cross transport; optional members are omitted.

### 8.2 Composition bindings

The host supplies existing public provider services, not implementations of Policy. The following Policy-owned port projections are the integration boundary for independent substitutes. Policy supplies mapping adapters from the published provider interfaces in §9; do not fabricate a provider export. The caller token is opaque and resolved through the selected IAM provider from trusted context for each operation; the service's C is the host's server event or trusted workload context, never a body value.

~~~ts
export type Caller = {actor:Ref;kind:'person'|'service';installationId:Id;purpose:Id}
export type Permission = 'policy.definition:register'|'policy.definition:view'|'policy.command:view'|
  'policy.metadata:view'|'policy.content:view'|'policy.history:view'|'policy:create'|'policy:amend'|
  'policy:validate'|'policy:simulate'|'policy:evaluate'|'policy:activate'|'policy:withdraw'|
  'policy:export'|'policy:import'|'policy.evidence:reconcile'|'policy.custodian:manage'|
  'policy.report:view'|'policy.operations:view'
export type AccessResource = {scope:Scope;type:Id;id:Id;purpose:Id}
export type QualifiedTime = {instant:Instant;validUntil:Instant;reference:Ref}
export type AuditInput = {sourceEventId:Uuid;type:Id;version:1;action:Id;target:Ref;
  outcome:Id;occurrenceTime:Instant;observationTime:Instant;correlationId:Id;sourceSequence?:number}
export type AuditReceipt = {status:'accepted'|'pending'|'rejected'|'uncertain'|'unavailable';
  sourceEventId:Uuid;evidence?:Ref}
export interface Pool {
  connect():Promise<{query(text:string,values?:readonly unknown[]):Promise<{rows:Record<string,unknown>[];rowCount?:number}>;release():void}>
}
export type DispositionBinding = {target:Ref;targetRevision:Id;constraintRevision:Id;
  dispositionAuthority:Ref;fenceId:Id;action:'archive'|'erase';requestId:Id}
export type DispositionReservation = {id:Id;revision:Id;binding:DispositionBinding;
  state:'prepared'|'admitted'|'completed'|'cancelled'|'expired'|'uncertain';
  expiresAt:Instant;admittedAt?:Instant;receiptRef?:Ref}
export type DispositionReservationResult =
  {status:'verified';reservation:DispositionReservation} |
  {status:'restricted'|'unknown'|'unavailable';code:Id}
export interface DispositionGuard<C> {
  qualify(c:C,input:{target:Ref;targetRevision:Id;instruction:CustodialInstruction;fenceId:Id}):
    Promise<{status:'verified';constraintRevision:Id;dispositionAuthority:Ref;validUntil:Instant}|
      {status:'restricted'|'unknown'|'unavailable'}>
  reserveDisposition(c:C,input:DispositionBinding):Promise<DispositionReservationResult>
  admitDisposition(c:C,input:{id:Id;revision:Id;binding:DispositionBinding}):Promise<DispositionReservationResult>
  cancelDisposition(c:C,input:{id:Id;revision:Id;binding:DispositionBinding}):Promise<DispositionReservationResult>
  recordDispositionReceipt(c:C,input:{id:Id;revision:Id;binding:DispositionBinding;
    outcome:'committed'|'refused'|'unknown';evidence?:Ref}):Promise<{state:'recorded'|'duplicate'|'gap'|'unknown'}>
}
export interface PolicyBindings<C> {
  installationId:Id;
  pool:Pool;
  resolveCaller(c:C):Promise<Caller|null>;
  decide(c:C, caller:Caller, action:Permission, resource:AccessResource):Promise<
    {status:'allowed'|'denied'|'unavailable';validUntil?:Instant;reference?:Ref}>;
  currentTime():Promise<QualifiedTime|null>;
  generateUuid():Uuid;
  digest(bytes:Uint8Array):Promise<Digest|null>;
  verifyDigest(bytes:Uint8Array,expected:Digest):Promise<'valid'|'invalid'|'unknown'>;
  verifySignature?: (input:{bytes:Uint8Array;profile:Id;signature:Uint8Array;issuer:Ref})=>Promise<'valid'|'invalid'|'unknown'>;
  audit(c:C,input:AuditInput):Promise<AuditReceipt>;
  normaliseError(input:{code:ErrorCode;requestId:Id;field?:string;certainty:'confirmed'|'unknown'}):SafeError;
  workflowOutcome?: (c:C,input:{binding:ProcedureBinding;caseRef:Ref})=>Promise<PolicyCaseProof>;
  verifyCustodialIssuer(c:C,input:CustodialInstruction):Promise<'qualified'|'refused'|'unknown'>;
  dispositionGuard?: DispositionGuard<C>;
  handoff?: (c:C,event:PolicyEvent)=>Promise<'accepted'|'duplicate'|'refused'|'unknown'>;
  diagnostic?: (input:{code:Id;correlationId:Id;durationMs:number;category:Id;providerClass?:Id})=>void;
  signal?: (input:{name:Id;count?:number;durationMs?:number;category:Id})=>void;
}
export type PolicyOptions = {definitions:readonly Definition[];http?:boolean;
  presentation?:{defaultPages?:boolean};limits?:{commandsPerActorMinute?:number;
  commandsPerScopeMinute?:number;concurrentEvaluationsPerScope?:number}}
// Public contribution types are the owner-published structural contracts;
// these type-only references do not introduce runtime package dependencies.
import type { ReportSource, SourceContext, Ref as PolicyRefForReporting } from '@nuxt-layers/reporting/contracts'
import type { SourceOwnerPort, Authority as PrivacyAuthority, SourceRef as PrivacyRef } from '@nuxt-layers/privacy'
export type PolicyRuntime<C> = {service:PolicyService<C>;
  reportingSource(input:{eligibilityRuleRef:PolicyRefForReporting;context:(context:SourceContext)=>Promise<C|null>}):ReportSource;
  privacySource(input:{ownerRef:PrivacyRef;context:(context:PrivacyAuthority)=>Promise<C|null>}):SourceOwnerPort;
  initialise():Promise<Result<Readiness>>;maintain(c:C):Promise<Result<MaintenanceResult>>;
  shutdown():Promise<void>}
export function migratePolicy(input:{pool:Pool;runtimeRole:Id}):Promise<{applied:readonly Id[]}>
export function composePolicy<C>(bindings:PolicyBindings<C>,options:PolicyOptions):PolicyRuntime<C>
~~~

The digest binding is fixed to an eligible Cryptographic profile for the exact canonical immutable revision bytes; verify uses independently expected digest, not untrusted input as policy. No signature key or authority is inferred from issuer text. Source authentication for custodial instructions resolves the configured trusted Privacy/Legal Compliance authority and exact grant; a customer or a mere authorised admin cannot self-attest legal purpose. Protected commands require current scoped permission and source authority; group references and installation authority must be checked at provider boundary. Time is qualified by host Infrastructure assurance, not by Clock's unverified reading alone. All provider calls are bounded as §7; map throws and malformed replies to unavailable or unknown according to certainty. If mandatory dependency fails, affected operation refuses or remains durably pending. All optional inputs default disabled; HTTP is disabled unless selected, presentation absent unless selected, default pages enabled only when presentation is selected and no explicit false. Tighter limits are centrally supplied, positive integers and no higher than §7. A ready service cannot have a missing mandatory binding.

Target independent host example (illustrative after package acceptance; bindings are the already composed approved provider projections, not host business logic):

~~~ts
import { composePolicy, migratePolicy } from '@nuxt-layers/policy'
await migratePolicy({pool: ownerMigrationPool, runtimeRole: ownerRuntimeRole})
const policy = composePolicy(policyBindings, {definitions: domainDefinitions, http: true})
const ready = await policy.initialise()
if (ready.status !== 'ok' || !ready.value.ready) throw Error('Policy unavailable')
registerOwnerTask('policy-maintenance', policy.maintain)
registerShutdown(policy.shutdown)
~~~

The host registration functions represent host-owned generic lifecycle registration, not another Policy export. The one selected layer contribution registers the same service/permissions/resources and API adapter; no duplicate composition. The final consumer must demonstrate the entire applicable composition within 50 lines, not just this excerpt.

### 8.3 Transport and presentation

HTTP uses the §3.1 routes and exact operation input/output types above. Path placeholders supply policyId/revision/commandId; duplicate body/query copies must match or refuse. GET query parameters are percent-encoded JSON values of the named input properties (including scope, filter arrays and intervals); scalar string IDs and cursor are plain percent-encoded text, integers base-ten; reject duplicate query keys or unknown parameters. POST and DELETE accept UTF-8 application/json object input with path keys removed; DELETE requires the command envelope, not a state-changing GET. Idempotency-Key is canonical UUID, If-Match is quoted positive base-ten record revision; supplied values may replace missing matching JSON fields. Content type and body size are validated before use. Return the exact JSON Result or Receipt envelope, no raw provider errors. Read/simulation/evaluation ok = 200; committed create/import = 201, other committed = 200; pending_evidence = 202; unknown completion = 503 with original commandId; invalid syntax = 400, semantic invalid = 422; absent unauthenticated = 401; denied = 403 or non-disclosing 404; missing = 404; stale command revision, replay conflict = 409; rate = 429 with Retry-After; size = 413; unavailable = 503. No applicable policy and indeterminate are 200 when authorised evaluation executed, as typed statuses. Export returns the JSON envelope with bundle value, no-store and attachment disposition; never public URLs. HTTP credentials, CSRF, assurance and permissions are enforced by the same operation, not by client navigation. A timeout/disconnect may leave a command pending/unknown; reconcile the original ID. Queries can be cancelled without changing authoritative state. Server bounded operations do not claim a rollback because a client cancelled.

Optional components use the following common props/emits (no required slots, no private state exposure). All components individually exported from presentation; default pages mount those same components. The host supplies authenticated context selector and host navigation destination configuration; Policy owns the typed client and all protected state, and re-resolves context on each invocation. Components accept no permission boolean or caller credential.

~~~ts
export type ScreenContext = {scope:ScopeSelector;contextKey:Id;locale:string;timeZone:string}
export type ScreenProps = {context:ScreenContext;initialFilters?:PolicyFilter;
  destinations?:Partial<Record<Screen, string>>}
export type Screen = 'catalogue'|'detail'|'new'|'editor'|'comparison'|'simulation'|'reports'|'operations'
export type DetailProps = ScreenProps & {policyId:Uuid}
export type EditorProps = ScreenProps & {policyId?:Uuid;revisionId?:Uuid;definitionId?:Id}
export type ComparisonProps = DetailProps & {revisionId:Uuid;baselineRevisionId?:Uuid}
export type SimulationProps = DetailProps & {revisionId:Uuid}
export type ScreenEmits = {
  navigate:[{screen:Screen;policyId?:Uuid;revisionId?:Uuid}];
  select:[{policyId:Uuid;revisionId?:Uuid}]; contextRequested:[ScopeSelector];
  commandSettled:[{commandId:Uuid;status:'committed'|'pending_evidence'|'refused'|'unknown'}]
}
// component names and their props:
// PolicyWorkspace, PolicyCatalogue, PolicyReports, PolicyOperations: ScreenProps
// PolicyDetail: DetailProps
// PolicyDefinitionPicker, PolicyRevisionEditor: EditorProps
// PolicyRevisionComparison: ComparisonProps
// PolicySimulation: SimulationProps
~~~

The workspace composes the §6 views, including the new-policy flow. No slots are required or exposed for overriding security-sensitive controls. The navigation event is intent, not authority; host may place screens at a different route using destinations or suppress default pages. Every screen with no authority refuses, not an empty permitted result. The required help topics, i18n catalogue, route names, accessibility, context disposal and user journeys are as §6. Host supplies effective Theme and UI once; no direct injection of private components. Isolate parallel instances and revalidate on every context change.

The report source exposes scoped lifecycle counts from getManagementReport, not evaluation history or an arbitrary query language. Register the contribution for Reporting only when selected; no reverse package dependency. The event contribution publishes the exact PolicyEvent envelope after owner transaction and required evidence admission; same eventId for redelivery, no hidden subscription. The maintenance handler is host-triggered using the same bounded reconciliation semantics, with durable identity and no artificial Scheduler dependency.



## 9. Coordinated provider contracts and activation conditions

The table records the published default-branch compatibility contracts, including adopted target-only facets. The version range denotes documented compatibility, not an accepted implementation, package release or operational qualification. A selected provider must demonstrate the applicable exact behaviour before activation. Theme Manager's existing SemanticPresentationTheme v1 already supplies the required presentation interface; its additional clarification PR #50 remains subject to the repository's required quality check and is not a dependency of headless or default presentation. No production substitution, private import or blind positive projection.

| Provider / compatibility | Public interface and mapping | Outstanding condition |
|---|---|---|
| IAM Integration / ^1 (published target facet) | ScopedIAM.resolveScopedCaller(event), decideScoped(event, DecisionInput) from IAM Integration PR #33; exact Authorisation CallerAssertion, Scope, ResourceDescriptor and Decision. | Scoped target types published; qualified runtime binding required. |
| Clock / ^1 | ClockInstance.now/read plus Infrastructure utc-assurance qualified observation, exact mapping below. | Deployment-specific UTC acceptance and current evidence required, not a documentation blocker. |
| UUID Generator / ^1 | generateUuid(version?) → UuidResult; use successful canonical text, default v7, fail on error; preserve source identity across replay. | Target-only; validate actual provider on acceptance. |
| Cryptographic / ^1 | discoverProfiles, validateProfile, generateDigest, verifyDigest; select sha256-v1 where eligible; encode exact immutable bytes, version/profile/value preserved through provider encodeValue (sha256-hex). Verify using the expected digest and same bytes. Optional verify uses eligible key provider, independently trusted issuer key/ref and versioned signature. | Host binds eligible profiles, authority and custody using published Request/KeyRequest; absent required signature qualification blocks that evidence. No local cryptographic substitute. |
| Audit / ^1 | submit(event, AuditAssertion): Promise<AuditReceipt>; schemaVersion 1, sourceEventId, type, version, action, target {owner:'policy',type,id,revision}, outcome, occurrenceTime, observationTime, correlationId and sourceSequence when qualified. Register exact §4 event definitions with owner source, safe scope, retention and required capture tier. Audit authenticates producer/actor from event; no caller claim in payload. Require matching accepted receipt, evidenceId and native custody. | Pending/uncertain/rejected are not accepted. Source owns stable intent and outcome IDs and relay checkpoint; no queue dependency for Audit. |
| Error Normalisation / ^1 | normaliseError({catalogue,inputCode,context,disclosure}); catalogue schema 1, Policy owns exact §3.3 definitions, code/messageKey and retry. Return only safe public projection; outcome certainty is separately asserted by Policy. | Target catalogue and fallback must be validated; never return raw exception. |
| Message Queue / ^1 | MqService.handoff(context, MqClaim, MqSourceClaimPort). Map source policy, eventId, exact committed time/scope and eventType/schemaVersion, classification/purpose, correlation, immutable safe payload, stable checkpoint and commitment evidence. Verify committed outbox claim and checkpoint accepted/duplicate matching receipt; unknown checkpoint reconciles original claim. | Optional, installation or tenant ownership must be legitimate MQ scope; do not coerce personal data into arbitrary tenant. Only custody receipt, not consumer delivery. |
| Logging / ^1 | LoggingService.submit(DiagnosticInput) after trusted source/code/version declaration. Translate warning to warn, bounded attributes and approved time/context only; no raw error or high-cardinality content. | Target producer facet; diagnostics never gate domain commit. |
| Observability / ^1 (published target) | Observability PR #1 recorder.record(name,value,labels) and registered source/instruments; exact mapping below. | Optional; no impact on domain outcome. |
| Workflow / ^1 (published target facet) | Workflow PR #1 PolicyWorkflowFacet.getPolicyOutcome(c,{binding,caseRef}) and independent PolicyRequirementSource.qualifyEvaluation. | Current qualified proof required for procedure-gated changes. |
| Theme Manager / ^1 (published presentation compatibility) | Theme Manager default-branch SemanticPresentationTheme v1, public default and effective token vocabulary; no managed-theme composition. | Optional presentation-only mode; no internal imports or test mode. |
| UI / ^1 (published target facet) | UI PR #14 component compatibility 1 and documented names; host public Nuxt discovery and existing theme pipeline. | Optional presentation mode. |
| Legal Compliance / ^1 (published hold-admission facet) | Legal Compliance PR #3 native qualified-constraint, hold-instruction reservation/admission/receipt, mapped to DispositionGuard. | Required only before irreversible disposal. Other operations continue. |


### 9.1 IAM authority and qualified clock

Use the source-owned ScopedIAM facet: resolveScopedCaller returns Authorisation CallerAssertion (not a Policy Caller assertion accepted from input). Reject non-person/service, non-allowed standing, expired, stale, missing assurance or cross-installation actor. Construct Policy Caller from principalId and its verified actual owner scope; preserve original assertion and verified server event privately in the adapter. For every protected invocation resolve again, obtain true target resource from Policy's own record and its scope, project owner policy, exact permission resource type (portion before colon), target identity, authoritative revision/asOf/validUntil, declared safe facts and prohibited restrictions into ResourceDescriptor with publicEligible/guestEligible false. DecideScoped receives full DecisionInput including verified context, purpose and correlation UUID. Installation maps to domain 2 and actual installation; tenant and personal resources map to domain 3 actual tenant and owning group (personal group from Identity, never synthetic membership). Account/organisation/person/activity/resource selectors resolve to the actual authority's owner group or true installation-owned authority; no creator-based grant. If an exact owner scope cannot be determined refuse. Require allow, current evaluatedAt/validUntil, positive exact invocation and all obligations satisfied. Step-up/deny refuses; unavailable or unknown maps unavailable. Do not discard obligations, rely on cached positive decisions or reimplement IAM. Definitions/commands inherit actual record authority; register all §3.2 permissions through the same suite. Policy remains a domain constraint, not an IAM bypass.

ClockInstance.read returns an instant with unverified assurance; require the independent Infrastructure utc-assurance resource from the host's selected deployment. The approved Infrastructure projection is {status:'qualified'|'degraded'|'unknown',installationId,observedAt,validUntil,reference}. Validate actual protected observation, schema, requested/applied revision, authenticated witness, state, consumer-approved offset/uncertainty/freshness/expiry bounds; reference identifies the protected evidence, never a fabricated receipt. Only qualified same-installation evidence, observedAt <= current Clock instant < validUntil, yields QualifiedTime {instant,validUntil,reference} where reference is mapped to the scoped Infrastructure observation, actual revision and owner. Otherwise currentTime returns null; no fallback to wall clock or timestamp in UUID. Recheck at final admission, scheduled activation, retention/disposal and recovery. Preserve known committed outcomes if assurance drops. The host supplies the read-only scoped resource; Policy cannot set system time or inspect operator resources.

### 9.2 Workflow

Use PolicyWorkflowFacet.getPolicyOutcome(c,{binding,caseRef}) from the independently bound Workflow service. Map Policy commandId to requestId, operation.operationKey to operationKey, operation.operation and subjectRevision/expectedRevision to source target, operation.proposalDigest to exact profile/version/value, previous revision references and route/definition/requirement parameters unchanged. Actor, scope and participants independently qualified; no array of arbitrary caller-supplied approvers. Case proofs return exact caseRef, binding, covered requirements, routeRevision, completion, stageProofs, audit, evaluatedAt and validity. A positive approved result without all required proof fields is invalid. Group covered requirements by exact route ID + revision, definition, requirement ID and canonical typed parameters; each applicable requirement must have a currently approved exact case that covers it, and every required separate route must be represented. No duplicates count twice. Compare canonical immutable binding and require all proofs current; verify route and completion through Workflow, not through a client assertion. Requalify prior Policy evaluation using the independently available qualifyEvaluation, including transition evidence when governing versions change. The earliest proof/authority expiry bounds the decision; pending/refused/invalid/unavailable cannot activate. No new validation loop through the operation being approved. No procedure-initiating side effect on evaluation.

### 9.3 Privacy, Legal Compliance and irreversible disposal

The source owners dispatch the existing applyCustodialInstruction, not a separate Policy rights API. Privacy PR #2 and Legal Compliance PR #3 declare matching structural owner-side projections. Bind authenticated issuer through independently qualified IAM and source evidence. Privacy task ref and instruction revision map to a stable instructionId, exact target revision and owner scope; use only the source's actual rights/retention decision basis and current grant. Legal holds/release map the exact hold version/authority. Source task may not declare its own authority; compare exact scope, revision, action, basis, issuerEvidence and validUntil. Unknown or changed instruction refuses, release identifies the original instruction. Correction uses fully authorised replacement draft and creates an inactive revision. Export uses protected authorised result, not proof of receipt by the data subject. Preserve known committed outcomes and reconcile the same instruction on unknown.

Privacy's SourceOwnerPort adapter is Policy-owned, returned by PolicyRuntime.privacySource with the registered exact owner ref and trusted context resolver; unknown context refuses. Resolve activity/category/copy inventory from the owner-declared protected storage register and actual scoped ownership, not from caller-supplied claims. For coverage use the actual authorised registered activity/category/copy inventory and source revision; never infer that the subject has no Policy records from absent coverage. Return verified only for confirmed covered scope, missing/stale when incomplete. For request, derive instruction as above; process each exact target/revision independently (never silently widen a class). Persist the stable task + instruction + target correlation and source operation reference before attempting effect. Return accepted for durable accepted work/committed effect, refused for definitive no-effect denial, unknown for possible incomplete effect. Outcome and reconcile read retained instruction/action status and actual copy coverage under current authority, using original identity; no new effect from a read. Reconcile resumes only the original immutable instruction with current prerequisites; cancel only work whose irreversible action is not admitted/committed. Map to Privacy Receipt: taskRef, ownerRef=policy, ownerRevision actual revision, instructionRevision exact task revision, disposition completed/restricted/refused/unknown, observedAt qualified, evidenceRefs and per-copy actual status. Applied live copy is not proof of backup or derivative disposal; unresolved copies stay unknown with separate coverage. Do not invent release manifest or delivery as complete. Protected export remains owner custody until authorised Privacy release; receipt reports actual scoped result ref.

For irreversible archive/erase and retention maintenance, Policy establishes the local preservation/disposal fence for the exact target/revision before requesting independently current disposition/constraint qualification. DispositionGuard.qualify uses Legal Compliance getQualifiedConstraints (qualified-constraint) and actual verified Privacy or other lawful decision, not a Boolean derived from an instruction. Map target owner/type/id/revision and actual tenant/group or installation scope into LegalRef; versioned Legal constraint and disposition authority retain exact identity. reserveDisposition uses DispositionBinding (requestId stable instruction/fence identity); then admitDisposition with matching id, revision and binding immediately before irreversible execution. Reservation lifetime at most 30 seconds; ensure current qualified time, IAM and local fence and exact target revision remain valid, and hold/admission order is guaranteed. Conflicting hold invalidates unadmitted reservation; never delay effective hold. Active local hold, unknown, unavailable, mismatched, expired or non-admitted reservation blocks effect. Under local fence commit only the exact authorised change and durably persist receipt/instruction outcome; then recordDispositionReceipt with actual committed/refused/unknown and evidence. Cancel only uncommitted unadmitted work; expiry/cancellation after admission is not proof of no effect. Reconcile the local receipt plus source admission before retrying. Separate receipt evidence failure from committed state. No distributed transaction, direct provider SQL or synchronous reverse mutation. If no dispositionGuard is bound, refuse irreversible work; other Policy operations remain usable. This is a conditional specialist port, not a mandatory Legal runtime import.

### 9.4 Signals, theme and UI

Observability PR #1 publishes Recorder.record(name,value,labels), with declared instrument and trusted producer. At composition register source policy and version 1 instruments policy.operations.count (delta counter, unit 1), policy.operations.duration (delta histogram, unit ms, fixed ascending bucket boundaries 1,5,10,25,50,100,250,500,1000,5000,10000) with bounded category labels success, refused, pending, unknown, unavailable; no actor, group, policy ID, rule, raw fact or high-cardinality IDs. Map signal.name only to registered instruments, count to integer nonnegative delta and durationMs to nonnegative finite ms, label category from closed set, omit unknown instruments or malformed values. Recorder supplies timestamp/producer and returns queued/dropped/disabled, never durable evidence. Flush at host lifecycle if selected; failed signals cannot gate commits; no unqualified metrics used in access or policy evaluation. The owner submits via scope-qualified registration; no arbitrary telemetry data.

Theme Manager's published default-branch contract defines SemanticPresentationTheme 1: compose public layer once, use the Theme Manager-owned bundled default/effective semantic tokens via its public runtime, no management routes, test HTTP mode, repository or custom palette. UI PR #14 version 1 selects the documented UiWorkspace, UiSurface, UiAdaptiveRow, UiNavigation, UiButton, UiSelectMenu, UiInput, UiTable, UiBadge, UiAlert and UiEmptyState public primitives via Nuxt discovery; public theme CSS plus one Tailwind source pipeline only. Policy screen state and domain-specific form logic remain Policy-owned. Use accessible labels, native controls for missing primitive, escaping, stable row keys and text status (never colour alone); no private component import. Host default slots and optional destinations as §6/8; missing enabled compatible presentation composition refuses presentation, never headless.

### 9.5 Reporting source projection

Policy contributes (not depends upon) the existing Reporting ReportSource. Use declaration sourceId='policy', projectionId='policy-management-counts', contractVersion='1.0.0', schemaRevision=1, title from Policy resources, purposes=['policy-management-report'], eligibilityRuleRef exact owner policy.report:view permission reference, retrieval='aggregates', maximumFreshnessSeconds=30, scopeKinds installation/tenant/group/personal only where verified ownership supports them, support corrections/withdrawals true, detailFields=[] and omit detail. Fields definitionId (token) and scopeId (token) are internal, non-null on groups where selected, groupable/sortable, operators eq/in only. ScopeId is exact scope kind plus opaque id, encoded as kind + ':' + id, validated against authorised context. Measures drafts, active, scheduled, withdrawn, reviewDue each version 1 count, grain policy-record, precision 18 scale 0 rounding half-even additive false (no double counting across overlapping states/scopes/time), emptySum zero, personRelated false, groupableBy definitionId/scopeId. No individual policy, subject, rule or fact dimension.

Map SourceContext caller to verified IAM context, recheck policy.report:view and permitted purpose/field. Validate request period start/end into Policy interval, grp definitionId/scopeId into groupBy definition/scope, filters only exact authorised definition/scope eq/in conjunction, reject other filters, unsupported parameters/measures/groups, invalid bounds or deadline before retrieval. Policy computes aggregate at one qualified observation, not inferred from a truncated list. Use exact native report counts per selected group plus owner-calculated eligible/known/missing counts (each measure separately, never infer denominator from sum of state counts). Emit string decimal integer values, null if unknown, exact eligible/known/missing with eligible=known+missing; unknown coverage is not zero. If source cannot establish safe measure coverage refuse/unavailable, not positive partial disclosure. SourcePage.snapshotId and watermark are opaque scoped tokens bound to exact request, caller, purpose, owner revision, permission and time; cutoff/asOf from qualified observation, coverage complete/partial/unknown (restricted maps to non-revealing partial/unknown or refusal as appropriate), safe omissions only. Snapshot with same watermark is served consistently through readBatch, bounded at 100 groups per page, expiry no later than authority and 30-second freshness. Cursor never authorises; reject stale or cross-context. verifyCurrent rechecks current authority and watermark/generation, returns current only while scope/permission/eligibility and owner revision remain current; changed/restricted/withdrawn/unknown otherwise, no positive stale receipt. Native report remains available absent Reporting. The composed PolicyRuntime.reportingSource factory returns the complete source port. It receives only the existing independently registered eligibility reference and a generic trusted host context resolver (null or failure refuses), never a host report rule or business query. Unsupported scope/filter/limit or denied access rejects with a safe owner error; no partial positive SourcePage from an unsafe query. Do not claim an arbitrary report engine or raw data source.

### 9.6 Booking compatibility

Booking PR #3 adopts full target PolicyService registerDefinitions, resolvePolicy, evaluatePolicy and qualifyEvaluation through the versioned typed provider facet. Booking supplies complete owner-declared Definition, exact facts, actual scope and immutable operation proposal; mapping from any historical numeric version requires explicitly matching owner declaration, not invented conversion. Preserve legacy Booking-facing facet below for its existing scope; it refuses an unrepresentable result rather than dropping obligations. Booking's new versioned path is independently consumable without the legacy conversion. No inferred procedure, grant or Booking outcome; use the full ordered requiredProcedures and exact owner revisions, apply declared absence treatment and enforce the domain operation in Booking.

### Reconciliation disposition

The exact published target owner bindings above resolve the documented interface design gaps. Architecture PR #210 merged the approved native metadata refinement and mandatory legal admission clarification into the canonical design and descriptor. IAM Integration #33, Workflow #1, Privacy #2, Legal Compliance #3, Booking #3, Observability #1 and UI #14 are merged; Theme Manager's required presentation compatibility was already published. The additional Theme Manager #50 clarification remains blocked on its quality check, not a missing Policy-facing interface. See the dependency/publication ledger in RESOURCES.md. Operational readiness still requires accepted source versions, real provider and security conformance, selected infrastructure qualification and independent consumer evidence. No production substitution or weakened approved requirement.

## 10. Preserved Booking-facing target facet

The following is the previous owner proposal, scoped to Booking. Its type names are local to this facet, not duplicate root exports. The coordinated Booking versioned facet in §9.6 is the authoritative forward consumption path. This preserved historical proposal remains bounded to exact representable legacy calls; no previously stated behaviour is removed or used to invent missing qualifications.

### Common boundary

```ts
type ID = string
type Instant = string // canonical UTC
type Scope = { installationId: ID; tenantId: ID; ownerGroupId: ID }
type Ref = { owner: string; type: string; id: ID; scope: Scope; revision?: string }
type Context = { scope: Scope; actor: Ref; purpose: string; correlationId?: ID; deadline: Instant }
type Interval = { start: Instant; end: Instant }
type QueryResult<T> = { status: 'verified'; value: T; observedAt: Instant; validUntil: Instant; revision: string }
  | { status: 'refused'|'unknown'|'unavailable'; code: string }
type CommandResult<T> = { status: 'committed'; value: T; receipt: Ref; revision: string }
  | { status: 'rejected'; code: string }
  | { status: 'pending'|'unknown'; operation: Ref; code?: string }
type Command = { operationKey: string; expectedRevision?: string; evidence: readonly Ref[] }
```

These are local public projection shapes, not new shared runtime dependencies. Adapters map the provider's source-owned result and vocabulary losslessly; no positive projection from a partial, unauthorised, stale, contradictory or pending result. Request context is established from server authority, verified for exact installation, tenant, group, target, purpose and operation; no cross-scope disclosure by identifier. Caller deadline is a bounded upper limit, never evidence of cancellation. Source revisions are opaque. Reads are side-effect-free except required accountable observation; verify currentness on each consequential invocation. Commands bind operation key (1–128 ASCII characters), scope, actor, immutable content and target revision; where existing target is mutated, expectedRevision mandatory. Same key/content reconciles under current authority, changed content conflicts; unknown effect is reconciled by exact stable operation identity, never blind new mutation. Existing commitments survive provider failure and remain recoverable. No owner-specific rules are implemented in the host or Booking. Independent substitutes must enforce these conditions and refusal/unknown/expiry paths in test-only composition; production activation requires accepted compatibility and real-provider evidence.

### Definition and evaluation facet

```ts
type Fact = string | number | boolean | Ref
type FactDeclaration = { name: string; type: 'string'|'number'|'boolean'|'reference'; required: boolean; constraint: string }
type Definition = { id: ID; version: number; owner: string; scopes: readonly string[]; facts: readonly FactDeclaration[];
  operators: readonly string[]; outcomes: readonly string[]; retentionClass: Ref }
type Evaluation = { status: 'resolved'|'no_applicable_policy'|'not_yet_effective'|'expired'|'superseded'|'indeterminate'|'invalid'|'unavailable';
  outcome?: string; definition: Ref; revisions: readonly Ref[]; evaluatedAt: Instant; validUntil?: Instant;
  reasons: readonly string[]; requiredProcedures: readonly Ref[] }
interface BookingPolicyFacet {
  registerDefinitions(c: Context, definitions: readonly Definition[]): Promise<CommandResult<readonly Ref[]>>
  resolvePolicy(c: Context, input: { definitionId: ID; scope: Scope }): Promise<QueryResult<readonly Ref[]>>
  evaluatePolicy(c: Context, input: { definitionId: ID; scope: Scope; facts: Readonly<Record<string,Fact>>; operation: Ref }): Promise<QueryResult<Evaluation>>
}
```

Registration is trusted composition only with policy.definition:register. Evaluation requires policy:evaluate and authorised disclosure of every input; facts validated against declared version, types, bounds and purpose. Policy is sole authority for resolution and governed procedure applicability, not IAM permission or Booking-specific enforcement. Resolved applicable outcome must match definition, current digest/revisions and exact operation and validity; positively qualified no applicable policy is distinct from unavailable. Booking supplies own facts and enforces constraints; a procedure reference requires independently current Workflow proof, never local approval. No retained evaluation fact values or domain mutation. Verify missing facts, bad schema, conflicting scope, supersession, expiry and required procedures.

## 11. Native metadata export extension — owner-approved refinement

The existing `exportPolicy(c, input)` method and GET route retain their original behaviour and exact default response. The following overload is additive, not a substitute rule export or new operation. The owner approved the *Native metadata export clarification* for the canonical rebuild; the authoritative clarification is adopted in Architecture PR #210. Existing consumers are not required to specify a format.

~~~ts
export type MetadataExportRow = {
  policyId:Uuid; revisionId:Uuid; definitionId:Id; definitionVersion:Version;
  state:RevisionState; revisionNumber:number; scopeKind:ScopeKind; scopeId:Id;
  effectiveFrom:Instant; effectiveUntil?:Instant; reviewDueAt?:Instant
}
export type MetadataExportInput = PolicyKey & {revisions:readonly Uuid[];
  projection:'metadata'; format:'csv'|'json'}
export type MetadataExport = Observation & {schemaVersion:1;scope:Scope;
  policyId:Uuid;revisions:readonly Uuid[];complete:true;rowCount:number} &
  ({format:'csv';csv:string}|{format:'json';rows:readonly MetadataExportRow[]})
// The corresponding overload is declared in PolicyService<C> (§8).
~~~

The legacy bundle overload remains unchanged. Require policy:export and policy.metadata:view, plus policy.history:view for historical revisions, and field-level disclosure authority. Refuse when scope, any selected revision, retention or qualified restriction does not permit the requested complete projection. No arbitrary query, rule, evaluation fact, evidence detail or issuer data. Sort by revisionNumber then revisionId. All selected rows are from a single authorised observation; if currentness cannot be established refuse. Selection is 1–100 unique revision IDs; canonical UTF-8 complete response at most 1 MiB, never truncate. The CSV string uses the exact MetadataExportRow field order shown (fixed header), commas, CRLF, quoted values with doubled internal quotes, absent optionals empty. Prefix cells whose first non-space character is =, +, -, @ or a control character with a single apostrophe; prevent spreadsheet formula execution. JSON keeps original authorised typed metadata. CSV and JSON metadata exports are not importable. Audit release intent must be accepted before disclosure, with bounded non-sensitive metadata and source export identity. HTTP query uses the documented projection and format string selectors, exact same permission checks and JSON result envelope containing CSV or JSON as selected; content no-store, authenticated attachment. Expose the metadata format selection within the existing authorised portability journey. Substitutes reproduce permission denial, invalid selection, scope mismatch, unsafe text escaping, size limits, Audit unavailability, and no weakening of the legacy bundle.

## UUID Generator dependency binding

Provider: `UUIDGenerator` contract version 1 (`1.0.0-target`), root package `@nuxt-layers/uuid-generator`; consult its root `CONTRACT.md`. This is a required dependency for stateful operations. The published target is sufficient for implementation and isolated contract substitutes, not proof of installed or operational compatibility.

Use the synchronous `generate-uuid` operation, `generateUuid(7)`. Accept only `result.ok === true` with the requested supported version, RFC variant 2, canonical lowercase `result.value.text` and matching 16-octet bytes; project the text to any existing owner-local ID-only binding. Do not change existing owner-local signatures or pass business context into the UUID library. No new host business service or provider API is implied.

Refuse the affected new allocation or admission using the owner's existing failure result; do not fabricate an identifier or silently fall back. Map `ok: false` or invalid provider output safely at the owner boundary without disclosing raw identifiers or provider exceptions. The record owner enforces scope and atomic uniqueness; retry a confirmed collision only within its bounded policy, never overwrite, and preserve an already allocated identifier on command replay or import. UUID validity does not grant access, prove existence, or establish trusted time. Test-only substitutes reproduce both successful and failed typed results; operational use requires independently accepted compatible revisions.

## Content Security procedure applicability binding (compatibility 1, additive target)

Content Security supplies its registered versioned PolicyDefinition for governed technical actions; uses the existing evaluatePolicy(c, EvaluationInput), qualifyEvaluation(c, { ...EvaluationInput, prior, binding }) with current lawful facts and exact OperationBinding (actual source, operation/key, subject revision, canonical sha256-v1 proposal digest). Scope uses the actual installation, tenant/organisation/group/account relationship or genuinely installation-owned operation; no synthetic owner. Only complete resolved result and current revision/validUntil covering exact effect may qualify; the requiredProcedures and named outcomes are the declared inputs to source procedure enforcement. Unknown applicability or partial/conflicting/stale revisions refuse affected effect, never omit requirements. The source declares facts and owner policy conditions; Policy owns evaluation, not detection, procedure completion or access. Workflow case admission and read-only qualification use the same operation and route references, source validates completion separately. Current non-applicability is valid only where governing definition and independently qualified facts establish it; no absent Policy response waives approval. No new provider operation or reverse runtime dependency.


## Process source cooperation facet (target compatibility 1)

These are additive, server-only, compatibility-1 target projections of this owner's existing public service, not a replacement contract, new runtime dependency on Process, new HTTP route, new permission, alternative owner, or claim of implementation. The source's context and reference types are structural projections; a recipient validates them, does not trust request values or widen scope. The source event identifies the registered workload and current actor/authority independently; authenticate the invoking workload, re-establish current authority, deadline and purpose, validate the exact source, subject, scope, revision and allowed operation using owner-public bindings. Source Scope remains the actual source scope; provider-owned references use their actual context and a separately qualified association to the source; do not fabricate a tenant/group, elevate personal use to installation, or assume scope from identity, a UUID, role, membership or reference. Tenant-wide uses the exact independently verified tenant and authority anchor only; personal uses the permanent group and its actual tenant or null. An optional mode unsupported in the actual scope refuses; mandatory unavailable operations fail closed. Scope, revision, observedAt, validUntil and provenance on verified query results reflect independently qualified current facts; partial, stale, denied or unrepresentable facts do not become confirmed. Safe codes only; no sensitive data or protected existence in refusal. Command UUID is stable, exact input and source fingerprint; same identity and content reconciles original result, conflicting identity refuses, unknown is reconciled before any repeat. Provider implementation owns this projection and native mapping; host only supplies composed owner projection, never access, retry, data or business mappings.

The following projection is supplied by the owner through its composed service, retaining the native target's operations and behaviour.

```ts
export type ProcessSourceScope =
  | { installationId: string; kind: 'installation' }
  | { installationId: string; kind: 'tenant'; tenantId: string }
  | { installationId: string; kind: 'group'; tenantId: string; groupId: string }
  | { installationId: string; kind: 'personal'; tenantId: string | null; groupId: string }
export type ProcessSourceRef = { owner: string; type: string; id: string; scope: ProcessSourceScope; revision?: string }
export type ProcessBindingCall<E> = { event: E; scope: ProcessSourceScope; purpose: string; correlationId: string; deadline: string; signal?: AbortSignal }
export type ProcessQualification<T> =
  | { status: 'verified'; value: T; scope: ProcessSourceScope; source: ProcessSourceRef; revision: string; observedAt: string; validUntil: string }
  | { status: 'refused' | 'unavailable' | 'unknown'; code: string }
export type ProcessBindingCommand = { commandId: string; expectedRevision?: string; source: ProcessSourceRef }
export type ProcessBindingReceipt<T> =
  | { status: 'committed'; value: T; receipt: ProcessSourceRef; revision: string }
  | { status: 'pending' | 'unknown'; reconciliation: ProcessSourceRef; code: string }
  | { status: 'refused'; code: string }
export type ProcessPolicyFacts = { operation: string; definition: string; category?: string; stage?: string }
export type ProcessProcedureRequirement = { requirement: ProcessSourceRef; route: ProcessSourceRef; mandatoryStages: readonly string[]; minimumQuorum?: Readonly<Record<string,number>>; distinctApprovers?: number; validUntil?: string }
export type ProcessPolicyEvaluation = { outcome: 'not-required'|'required'|'unknown'|'conflicting'; policyRevisions: readonly ProcessSourceRef[]; requirements: readonly ProcessProcedureRequirement[] }
export interface ProcessPolicyFacet<E> {
  evaluateProcess(c: ProcessBindingCall<E>, i: { definition: 'process.governed-operation'; target: ProcessSourceRef; operationKey: string; digest: string; facts: ProcessPolicyFacts }): Promise<ProcessQualification<ProcessPolicyEvaluation>>
  qualifyProcess(c: ProcessBindingCall<E>, i: { evaluation: ProcessSourceRef; target: ProcessSourceRef; operationKey: string; digest: string; facts: ProcessPolicyFacts }): Promise<ProcessQualification<ProcessPolicyEvaluation>>
}
```

Project evaluatePolicy/qualifyEvaluation using registered source definition process.governed-operation, exact typed facts and immutable OperationBinding. Resolve applicable authorities for actual source scope without flattening personal or group into an unconstrained tenant or installation rule. Complete current policy revisions, exact digest and operation, all named mandatory requirements, selectors and constraints remain bound to native policy requirement refs, no inferred not-required from missing binding; conflicting/unknown or stale refuse. Use original Policy evaluation reference for Workflow admission; Workflow resolves exact native requirements from these refs via source evidence verification, not a shortened route list. No source signature replacement.
