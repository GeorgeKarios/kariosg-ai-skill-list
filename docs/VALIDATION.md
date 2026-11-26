# Skill loading and compatibility tests

Current status: static catalogue prepared; independent runtime and security validation pending. No third-party skill installed by this repository.

## Test matrix (run per authorized agent in Phase 3)
| Task | Expected selected source | Pass condition |
|---|---|---|
| Review a mobile settings screen | apple-look | Retrieves pinned root and relevant HIG references; no broad corpus copy |
| Improve a janky transition | apple-motion | Loads matching guide only, respects read-only audit scope |
| Audit an onboarding flow | ux-audit | Evidence-based findings, ethical and accessibility review, no unapproved code edits |
| Locate architectural relationships | graphify | Checks source freshness; uses authorized local index only |
| Draft a personal message | my-writing-style | Loads approved version only; pending user approval |
| Request unverified tool | candidate | Stops before installing; verifies source/rights/dependencies |

Record agent/runtime version, source SHA, selected references, command or observed result, permission scope, date, and failure. Do not claim compatibility without real runtime execution. For writing, use independent baseline and guided scenarios, then owner review. Keep candidate and runtime status separate.
