# MAOP v1 Work binding: evidence and reference-implementation status

*Informative companion to [MAOP v1 §25.5](maop-v1.md#255-work-binding).*

**Why the Work binding exists.** MAOP 1.0.0-draft.1 bound only the CAOP tool surfaces: the ten lifecycle tools and the four compact `caop_*` tools. The reference implementation, Creasura Work (app.creasura.com/work/mcp), runs multi-agent work through a different set of tools. §25.5 specifies that set, so the protocol describes the surface that is actually used.

**Out of scope.** Creasura One's personal goal tools are excluded from MAOP: `show_my_creasura`, `define_goal`, `revise_goal`, `confirm_goal` and `goal_card_action`. So are the setup tools (`get_configuration_status`, `manage_configuration`).

## Evidence of use (2026-12-07)

Source: production server logs for 30 days (about 2026-11-07 to 2026-12-07), 11,631 tool calls in total.

| Group | Tools (calls) | Share |
|---|---|---|
| Coordination (§25.5.1) | `get_assignment` 7,105 · `update_assignment` 1,560 · `get_team_activity` 425 · `task_card_action` 49 | 78.6% |
| State (§25.5.2) | `resume_project` 1,385 · `search_workspace` 423 · `record_epistemic` 277 · `save_artifact` 104 · `manage_data_control` 99 · `review_work` 73 · `correct_or_supersede` 23 · `manage_project` 18 · `upsert_commitment` 14 · `capture_source` 6 | 20.8% |
| Personal goals (excluded) | `show_my_creasura` 27 · `define_goal` 8 · `revise_goal` 4 · `goal_card_action` 4 · `confirm_goal` 3 | 0.4% |
| Setup (excluded) | `get_configuration_status` 18 · `manage_configuration` 2 | 0.2% |
| Compact, deprecated (§25.5.9) | `caop_pulse` 4 · `caop_stage_work` 0 · `caop_dispatch_work` 0 · `caop_settle_receipt` 0 | 0.03% |

The production data supports the same conclusion. Every relation written only by `caop_stage_work`, `caop_dispatch_work` and `caop_settle_receipt` is empty in every workspace, so they have never completed a write.

## Reference-implementation deviations from §25.5

These are known gaps between Creasura Work, as of r-foo `main` on 2026-12-07, and the text of §25.5. Each is a defect to fix in the implementation, or a candidate for §31 Q10.

| § | Requirement | Creasura Work today |
|---|---|---|
| 25.5.5 rule 1 | Refuse glob characters in scope paths at `CREATE` | Not refused; globs fail every `SUBMIT` later (paths match as literal prefixes). |
| 25.5.5 rule 4, 25.5.8 rule 2 | Deliver an addressed wake whatever the resource scope; report when there is no delivery path | The channel feed also filters by the registration's repository, so a report-only assignment with no repository is never delivered to an addressed agent. Workaround: set the repository. |
| 25.5.6 rule 1, 5.1 | Grants carry `expires_at` | Standing authorizations do not expire. |
| 25.5.3, 4.3 | Unaddressed (role-only) assignments | Supported. The MAOP schema's `DelegationCreate` requires `child_agent_id`, which conflicts with §4.3's "an agent or a role". This is a schema defect. |
| 25.5.4 `START` | A claim is a fenced lease (§7) | A claim plus a cycle token, with no expiry or fencing token (§31 Q10). |
| 25.5.4 `REVIEW` | Binds to the reviewed object (9.4) | Binds to the version number, not a digest (§31 Q10). |
| 25.5.8 rule 3 | Incidents reach someone who can act | The supervisor is at phase S1 (detection only): incidents open, but nothing is nudged or escalated. |
| 25.5.8 rule 4 | Stop after the third `CHANGES_REQUESTED` | Enforced by the Antigravity Mac helper and by agent instructions, not by the runtime. |
| 25.5.9 | Do not advertise compact tools to new hosts | Still listed on the Work surface. |
| — | Team Activity shows who an assignment is addressed to | `intended_for` can read empty while `assigned_client_id` is set (seen 2026-12-07). |

## Conformance position

Creasura Work implements the Work binding at trust level `T0_relayed` over MCP. Founder actions that need `T1_attested` (reassign, amend authorization, release a hold, allow one more verdict) are available only in its passkey-verified browser surface.

**Target: MAOP-Coordinated** (the base class after the §26.3 restructure).

What Creasura already meets for that class:
- human gates;
- separation of duties;
- the child lifecycle;
- structured blockers;
- decision tracking;
- causal invalidation;
- events.

**Gaps to close before a claim:**
- **Supervision (§20.4):**
  - notification of incidents (rule 4): it is at phase S1, detection only;
  - delivery state that does not depend on the repository (rule 2);
  - availability classes (rule 1).
- **Grant expiry (§5.1):** depends on §31 Q10.
- **Glob refusal at create (§25.5.5).**

**Already partly ahead of the higher classes:**
- **Leases:** its supervisor role uses fenced leases with monotonic epochs, which meets §20.4 rule 6 and points toward §7.
- **Isolation:** it has data isolation per workspace (§22), but not sub-agent isolation (§17).
