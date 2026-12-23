# Resources

The external documents this repository relies on. Other documents name these entries instead of linking outside the repository (ADR-0010). *Normative* entries bind the implementation; *Informative* entries do not.

## Governing architecture

Normative. Links follow the latest accepted revision on each default branch; no revision or release is pinned.

| Entry | Governs | Verified reference |
|---|---|---|
| Architecture instructions | Machine-assisted development entry point | [AGENTS.md](https://github.com/nuxt-layers/architecture/blob/master/AGENTS.md) |
| Development protocol | Development method and acceptance gates | [CONTRIBUTING.md](https://github.com/nuxt-layers/architecture/blob/master/CONTRIBUTING.md) |
| Declaration schemas | Manifest, infrastructure and toolchain shapes | [README.md](https://github.com/nuxt-layers/architecture/blob/master/schemas/README.md) |
| ADR-0010 | Documentation rules | [ADR-0010-documentation-style.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0010-documentation-style.md) |
| ADR-0012 | Composition, contract and dependencies | [ADR-0012-trivial-composition.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0012-trivial-composition.md) |
| ADR-0013 | Toolchain | [ADR-0013-development-toolchain-baseline.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0013-development-toolchain-baseline.md) |

## Shared repository resources

| Entry | Provides | Verified reference |
|---|---|---|
| Shared repository resources | Common instructions, Git, editor and Node configuration and the toolchain catalogue | [docs](https://github.com/nuxt-layers-test/development-tools/tree/master/docs) |

## Policy authority and technical references

| Entry | Governs | Verified reference |
|---|---|---|
| Conceptual design | Normative functional and owner boundary | [Policy](https://github.com/nuxt-layers/architecture/blob/master/docs/capabilities/policy/capability-record.md) |
| Conceptual descriptor | Normative declared interfaces and dependencies | [artefact.json](https://github.com/nuxt-layers/architecture/blob/master/docs/capabilities/policy/artefact.json) |
| ADR-0018 | Normative policy, authority and procedures | [Decision](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0018-policy-governance-and-commercial-entitlements.md) |
| Capability Standard | Normative public contracts and acceptance | [Standard](https://github.com/nuxt-layers/architecture/blob/master/docs/standards/capability-standard.md) |
| Composition Standard | Normative public composition | [Standard](https://github.com/nuxt-layers/architecture/blob/master/docs/standards/composition-standard.md) |
| Nuxt Layer Standard | Normative optional Nuxt integration | [Standard](https://github.com/nuxt-layers/architecture/blob/master/docs/standards/nuxt-layer-standard.md) |
| Information architecture | Normative common public semantics | [Standard](https://github.com/nuxt-layers/architecture/blob/master/docs/architecture/information.md) |
| Infrastructure | Normative provider allocation and operational acceptance | [CONTRACT.md](https://github.com/nuxt-layers/infrastructure/blob/master/CONTRACT.md) |
| Workflow conceptual design | Normative intended procedure evidence (no published compatible root contract) | [Workflow](https://github.com/nuxt-layers/architecture/blob/master/docs/capabilities/workflow/capability-record.md) |
| Observability conceptual design | Normative intended signal intake | [Observability](https://github.com/nuxt-layers/architecture/blob/master/docs/services/observability/services-record.md) |
| iam-integration public contract | Provider/consumer reconciliation; status in CONTRACT.md | [CONTRACT.md](https://github.com/nuxt-layers/iam-integration/blob/master/CONTRACT.md) |
| clock public contract | Provider/consumer reconciliation; status in CONTRACT.md | [CONTRACT.md](https://github.com/nuxt-layers/clock/blob/master/CONTRACT.md) |
| uuid-generator public contract | Provider/consumer reconciliation; status in CONTRACT.md | [CONTRACT.md](https://github.com/nuxt-layers/uuid-generator/blob/master/CONTRACT.md) |
| cryptographic public contract | Provider/consumer reconciliation; status in CONTRACT.md | [CONTRACT.md](https://github.com/nuxt-layers/cryptographic/blob/master/CONTRACT.md) |
| audit public contract | Provider/consumer reconciliation; status in CONTRACT.md | [CONTRACT.md](https://github.com/nuxt-layers/audit/blob/master/CONTRACT.md) |
| error-normalisation public contract | Provider/consumer reconciliation; status in CONTRACT.md | [CONTRACT.md](https://github.com/nuxt-layers/error-normalisation/blob/master/CONTRACT.md) |
| message-queue public contract | Provider/consumer reconciliation; status in CONTRACT.md | [CONTRACT.md](https://github.com/nuxt-layers/message-queue/blob/master/CONTRACT.md) |
| logging public contract | Provider/consumer reconciliation; status in CONTRACT.md | [CONTRACT.md](https://github.com/nuxt-layers/logging/blob/master/CONTRACT.md) |
| theme-manager public contract | Provider/consumer reconciliation; status in CONTRACT.md | [CONTRACT.md](https://github.com/nuxt-layers/theme-manager/blob/master/CONTRACT.md) |
| ui public contract | Provider/consumer reconciliation; status in CONTRACT.md | [CONTRACT.md](https://github.com/nuxt-layers/ui/blob/master/CONTRACT.md) |
| privacy public contract | Provider/consumer reconciliation; status in CONTRACT.md | [CONTRACT.md](https://github.com/nuxt-layers/privacy/blob/master/CONTRACT.md) |
| legal-compliance public contract | Provider/consumer reconciliation; status in CONTRACT.md | [CONTRACT.md](https://github.com/nuxt-layers/legal-compliance/blob/master/CONTRACT.md) |
| reporting public contract | Provider/consumer reconciliation; status in CONTRACT.md | [CONTRACT.md](https://github.com/nuxt-layers/reporting/blob/master/CONTRACT.md) |
| booking public contract | Provider/consumer reconciliation; status in CONTRACT.md | [CONTRACT.md](https://github.com/nuxt-layers/booking/blob/master/CONTRACT.md) |
| Native metadata export clarification | Proposed architecture refinement; not yet accepted | [Architecture PR #210](https://github.com/nuxt-layers/architecture/pull/210) |

## Coordinated target contract proposals (publication and owner adoption pending)

| Owner | Authoritative source |
|---|---|
| Architecture | [PR #210](https://github.com/nuxt-layers/architecture/pull/210): owner-approved metadata export and mandatory hold/admission reconciliation |
| IAM Integration | [PR #33](https://github.com/nuxt-layers/iam-integration/pull/33): scoped caller and decision |
| Workflow | [PR #1](https://github.com/nuxt-layers/workflow/pull/1): Policy outcome and qualification |
| Privacy | [PR #2](https://github.com/nuxt-layers/privacy/pull/2): custodian dispatch |
| Legal Compliance | [PR #3](https://github.com/nuxt-layers/legal-compliance/pull/3): custody and disposition admission |
| Booking | [PR #3](https://github.com/nuxt-layers/booking/pull/3): full versioned definitions and evaluation |
| Observability | [PR #1](https://github.com/nuxt-layers/observability/pull/1): registered recorder and signals |
| Theme Manager | [PR #50](https://github.com/nuxt-layers/theme-manager/pull/50): presentation-only semantic theme |
| UI | [PR #14](https://github.com/nuxt-layers/ui/pull/14): documented component compatibility |

These proposals define target bindings; acceptance, publication and deployment are distinct. Default-branch manifest compatibility stays null/unpublished where the compatible owner facet has not been adopted. No unpublished version is treated as accepted operational compatibility.
