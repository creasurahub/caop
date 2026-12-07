# Changelog

> **Implementation status update (2026-11-05, after the 0.2 release):** the reference kernel now implements all five v0.2 mechanisms at CAOP-STAGE-1, with three exceptions (pulse notification delivery, approval expiry and approver binding); see [README → Implementation status](README.md#implementation-status). The 0.2 entry below records the state at release.

## Unreleased (MAOP draft.2 candidate)

- **Work binding (§25.5):** the assignment-based MCP tool surface that multi-agent work actually uses. It has 4 coordination tools (`get_assignment`, `update_assignment`, `get_team_activity`, `task_card_action`) and 10 state tools, and it is now the recommended binding. It maps assignment stages, actions, roles, authority, resource scope, epistemic records, structured blockers, wakes and supervision onto MAOP. Its evidence and the reference implementation's deviations are in [`docs/maop-v1-work-binding.md`](docs/maop-v1-work-binding.md).
- **Compact surface deprecated:** `caop_pulse`, `caop_stage_work`, `caop_dispatch_work` and `caop_settle_receipt` (§25.5.9; open question 1 partly resolved). They are kept for parity.
- **Out of scope:** single-user personal goal surfaces.
- Appendix B step 1 now names the binding's resume operation.
- New open question §31 Q10, on Work binding gaps: leases, grant expiry, digest-bound reviews and receipts.
- **Governance in the base class:** four new core sections:
  - human gates (§5.4);
  - decision tracking (§9.5);
  - structured blockers (§11.3);
  - supervision (§20.4): availability, delivery state, incidents with mandatory notification, bounded review loops and supervisor exclusivity.
- **Conformance classes restructured (§26.3):**
  - **MAOP-Coordinated** is the base multi-agent class. It requires the four sections above and no longer builds on MAOP-Core.
  - **MAOP-Supervised** adds fenced leases, event-driven re-evaluation and recovery.
  - The new **MAOP-Full** adds two-phase verification, approval steering, sub-agent isolation, compaction and lazy discovery.
  - **MAOP-Core** stays only as a deprecated CAOP-compatibility class.
  - The migration guide's conformance table and P1 trigger are updated to match.
- New open question §31 Q11 (schema definitions for the new core objects). §31 Q10 is narrowed.
- No schema or OpenAPI change.

## MAOP 1.0.0-draft.1 (2026-11-22, DRAFT)

A draft of **MAOP: Multi-Agent Orchestration Protocol**, the proposed vendor-neutral, multi-agent successor to CAOP v0.2. CAOP v0.2 remains the current published version; its files, including `SPEC.md` below a short status banner, are unchanged.

- **Specification:** [`docs/maop-v1.md`](docs/maop-v1.md), with RFC 2119 requirements. It restates every CAOP v0.2 concept and keeps each CAOP requirement at the same or a stronger level (traceability in its Appendix A).
- **Parity by construction:** all 17 CAOP v0.2 operations kept with the same operation ids and sub-paths under `/maop/v1`; all 95 definitions kept with the same names, refined only additively.
- **6 new operations (23 in total):** `agents.register`, `delegations.create`, `delegations.get`, `leases.renew`, `receipts.get`, `supervision.evaluate`.
- **15 new definitions (110 in total):** `AgentIdentity`, `AgentRole`, `AgentRegistration`, `Delegation`, `DelegationCreate`, `AuthorityGrant`, `Lease`, `LeaseRenewal`, `Receipt`, `SupervisionStage`, `ChildLifecycleState`, `Guard`, `SupervisionEvaluation`, `TransitionDecision`, `CausalEvidence`.
- **Multi-agent model:** roles and delegation with narrow-only authority; authority grants with trust levels `T0_relayed` and `T1_attested`; durable guards; fenced leases; receipts with `outcome_unknown`; causal evidence bound by digest.
- **Supervision lifecycle:** a normative outer state/transition matrix with back-edges Act → Decide, Act → Coordinate, Verify → Act, any → Recover and Recover → Decide; a nested child lifecycle matrix; event-driven re-evaluation through `supervision.evaluate`; and the Northstar A–K end-to-end trace.
- **Conformance classes:** MAOP-Core, MAOP-Coordinated and MAOP-Supervised.
- Also added: [parity](docs/maop-v1-parity.md) and [migration](docs/maop-v1-migration.md) notes, [`openapi/maop-v1.openapi.yaml`](openapi/maop-v1.openapi.yaml) and [JSON](openapi/maop-v1.openapi.json), [`schema/maop-v1.schema.json`](schema/maop-v1.schema.json), [`examples/maop-v1/`](examples/maop-v1/) and [`tests/`](tests/README.md).

The MAOP files are hand-authored in this repository; generator and website integration is a follow-up (MAOP-W1).

## 0.2 (2026-11-05)

An additive superset of v0.1.2, specified in [section 15 of `SPEC.md`](SPEC.md#15-v02-outcome-verification-approval-steering-and-long-horizon-context).

- **Two-phase outcome verification:** VERIFY splits into VERIFY_PHASE_1_IMMEDIATE (the execution receipt) and VERIFY_PHASE_2_DEFERRED (a later check of `success_predicate` with `verification_capability_id`); meanwhile the work is RECORDED_AWAITING_OUTCOME_VERIFY, which maps to the v0.1 VERIFYING state, and the execution reaches COMPLETED only after the deferred check passes ([§15.1](SPEC.md#151-outcome-verification-and-approval-steering-a)).
- **Mid-flight approval steering:** `APPROVE_WITH_STEERING_DELTA` with a `steering_delta` patches step arguments or adds policy constraints at dispatch. The approval binds to the patched plan, every Policy pre-commit hook and `minimum_attestation` check re-runs on it, and a delta can only narrow authority ([§15.1](SPEC.md#151-outcome-verification-and-approval-steering-a)).
- **Hierarchical sub-agent isolation:** child work scopes (`parent_work_id`, `isolation_policy`) return only a `distilled_return_payload`; pruned raw traces keep a provenance pointer (`trace_hash`), and a child inherits its parent’s authority and can only narrow it ([§15.2](SPEC.md#152-long-horizon-context-sub-agents-compaction-and-lazy-schemas-a)).
- **Inner-loop context compaction:** `compaction_mode` on `caop_pulse` (FACT_POINTERS_ONLY, SUMMARY_WITH_LINEAGE, FULL_RAW_ARTIFACTS) ([§15.2](SPEC.md#152-long-horizon-context-sub-agents-compaction-and-lazy-schemas-a)).
- **Lazy capability discovery:** `caop_pulse` returns capability stubs and hydrates full input schemas only for `hydrate_capability_ids`, as data; capabilities are not MCP tools ([§15.2](SPEC.md#152-long-horizon-context-sub-agents-compaction-and-lazy-schemas-a)).

Contracts added: [`openapi/caop-v0.2.openapi.yaml`](openapi/caop-v0.2.openapi.yaml) · [`openapi/caop-v0.2.openapi.json`](openapi/caop-v0.2.openapi.json) · [`schema/caop-v0.2.schema.json`](schema/caop-v0.2.schema.json). The v0.1.2 and v0.1 contract files are unchanged.

The submitted v0.2 text is reproduced word for word except for the declared edits a–j, all editorial: (a) blog attributions removed; (b) lifecycle stages named, not numbered; (c) steering cannot bypass approval or policy; (d) pruning keeps provenance; (e) what can be enforced where; (f) capabilities are not MCP tools; (g) two-phase verification and the v0.1 state machine; (h) sentences without content removed; (i) this list of changes; (j) neutral voice. The full list is in [Changes from the submitted draft](SPEC.md#changes-from-the-submitted-draft-1).

At release: Creasura’s reference kernel conforms to CAOP v0.1.2 at CAOP-STAGE-1 and implements two-phase outcome verification and mid-flight approval steering at CAOP-STAGE-1; hierarchical sub-agent isolation, inner-loop context compaction and lazy capability discovery are specified, not yet implemented. See [Implementation status](README.md#implementation-status).

## 0.1.2 (2026-11-05)

An additive superset of v0.1, specified in [section 14 of `SPEC.md`](SPEC.md#14-v012-conformance-stages-causal-state-and-host-enforcement).

- **Runtime conformance profiles** CAOP-STAGE-1/2/3 (host-delegated, kernel-proxied, autonomous kernel), mapped onto the v0.1 conformance levels ([§14.1](SPEC.md#141-runtime-conformance-stages-normative-profiles), [§14.8](SPEC.md#148-compatibility-with-v01)).
- **Adoption vs. freshness:** `epistemic_status` (CANDIDATE_PROPOSAL, RATIFIED_COMMITMENT, VERIFIED_FACT) records adoption; a separate `freshness` (CURRENT, STALE_UPSTREAM_PREMISE) records whether a fact’s premises still hold ([§14.2.1](SPEC.md#1421-epistemic-status-enum-epistemic_status)).
- **Alternatives-aware, bounded causal invalidation:** facts declare `depends_on_fact_ids` and optional `depends_on_alternatives`; a dependent turns stale only when a required premise has no remaining CURRENT support, and propagation is bounded ([§14.2.3](SPEC.md#1423-synchronous-causal-invalidation-rule)).
- **Policy pre-commit hooks:** deterministic checks evaluated at COMMIT before work can be dispatched or sent for approval; a failure keeps the work item a CANDIDATE_PROPOSAL and returns `CAOP_422_PRECOMMIT_HOOK_FAILED` ([§14.3](SPEC.md#143-policy-api--deterministic-pre-commit-hooks)).
- **Capability `execution_locus` and receipts:** capabilities declare execution locus, credential custody, receipt lease, required receipt fields and promotion policy ([§14.4](SPEC.md#144-capability-api-extensions-execution_locus--artifact-validation)).
- **EXECUTE sub-states** with a lease lock on the thread (`CAOP_409_UNSETTLED_EXECUTION_LEASE`) and nonce and provider-artifact checks on receipts (`CAOP_422_VERIFY_ARTIFACT_MISMATCH`) ([§14.5](SPEC.md#145-lifecycle-api-extensions--host-execution-enforcement)).
- **Pulse dead-man’s switch:** `expected_pulse_interval_seconds` with a kernel-side timer and out-of-band notification ([§14.5.5](SPEC.md#1455-scheduled-pulse-dead-mans-switch-expected_pulse_interval_seconds)).
- **Attestation tiers:** `provenance.attestation` is HOST_ASSERTED, KERNEL_ATTESTED or USER_CONFIRMED ([§14.2.4](SPEC.md#1424-provenance-attestation-tiers-provenanceattestation)).
- **Compact binding:** four composite tools, `caop_pulse`, `caop_stage_work`, `caop_dispatch_work` and `caop_settle_receipt`, that fold the eight lifecycle stages; the v0.1 ten-tool API remains conformant ([§14.6](SPEC.md#146-normative-8-to-4-mcp--openapi-lifecycle-binding)).

Contracts added: [`openapi/caop-v0.1.2.openapi.yaml`](openapi/caop-v0.1.2.openapi.yaml) · [`openapi/caop-v0.1.2.openapi.json`](openapi/caop-v0.1.2.openapi.json) · [`schema/caop-v0.1.2.schema.json`](schema/caop-v0.1.2.schema.json). The v0.1 contract files are unchanged.

Q1–Q3 (adoption and freshness are separate; disjunctive support and bounded propagation; no required fields that invite guessing) are design decisions by the spec owner; items a–h are editorial. The full list of changes is in [Changes from the submitted draft](SPEC.md#changes-from-the-submitted-draft).

## 0.1 (2026-11-01)

- Initial release: specification, OpenAPI 3.1 contract, JSON Schema 2020-12 bundle and examples.
