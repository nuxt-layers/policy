# Policy public contract — Booking-facing target facet

| Status | Value |
|---|---|
| Version | 1.0.0-target (proposed) |
| Scope | Only the approved Policy interfaces consumed by Booking |
| Implementation / release / verification | Not established; this is a target proposal, not an accepted operational dependency |

The approved [conceptual record](https://github.com/nuxt-layers/architecture/blob/de36c73ea30f89d5e925d991cdfc10e8079408be/docs/capabilities/policy/capability-record.md) governs all other owner functionality. This is a bounded owner-side reconciliation, not the complete contract of unrelated owner operations. Proposed TypeScript signatures specify the directly composed server facet; no new browser routes or private imports. The owner provides the compatible service from its composition; the host selects the provider and verified scoped authority. No caller may substitute a body assertion for trusted request context. Target package: `@nuxt-layers/policy`.

## Common boundary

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

## Definition and evaluation facet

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
