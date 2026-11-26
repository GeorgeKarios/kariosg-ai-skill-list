# Skill loading and compatibility tests

Current status: static catalogue prepared; independent runtime and security validation pending. No third-party skill installed by this repository.

## Test matrix (run per authorized agent in Phase 3)
| Task | Expected selected source | Pass condition |
|---|---|---|
| Review a mobile settings screen | apple-look | Retrieves pinned root and relevant HIG references; no broad corpus copy |
| Improve a janky transition | apple-motion | Loads matching guide only, respects read-only audit scope |
| Audit an onboarding flow | ux-audit | Evidence-based findings, ethical and accessibility review, no unapproved code edits |
| Locate architectural relationships | graphify | Checks source freshness; uses authorized local index only |
| Draft a personal message | my-writing-style | Loads owner-approved version; preserves facts and contextual capitalization; runtime pending |
| Request documented upstream tool | upstream-verified | Reads pinned docs, checks exact executable, license and dependencies, obtains authorization before install |

Record agent/runtime version, source SHA, selected references, command or observed result, permission scope, date, and failure. Do not claim compatibility without real runtime execution. For writing, use independent baseline and guided scenarios, then owner review. Keep candidate and runtime status separate.

## Phase 2.4 runtime backlog
- Baseline Codex/Claude without memory or optimization; test each optional tool separately and compare correctness, tokens, latency and persistence.
- Floorplan versus Graphify on an approved non-sensitive repo; do not publish maps.
- Claude Mem local-only sandbox, opt-in capture, no cloud or broad history import. Verify retrieval and deletion.
- Ponytail, Humanizer and design skills: evaluate output quality and scope separately; no blanket defaults.
- Token Optimizer: audit only first; confirm actual license before business use. Headroom and Caveman: test separately with routing/cache/telemetry reviewed. Do not stack compression hooks/proxies until tested.
- Claude Code Setup: verify read-only recommendations; Task Observer: local staged review, no automatic edits; Agent Desktop: isolated dummy desktop task with explicit permissions.
- Apple Design identity confirmation; do not load both Apple Look and its upstream as separate skills by default. No T3-wide or Perplexity support inferred.

## Phase 2.6 handoff
Owner approval for all six final writing examples is recorded at [approved review](https://github.com/GeorgeKarios/karios-writting-style-skill/blob/02ad294217e28a1fc236ac71cf41414a0b4d9c5b/reviews/2026-11-26-phase-2-5.md). All 16 catalogue entries still have runtime_test=pending. See the Central Brain [Phase 3 Agent Integration Plan](https://github.com/GeorgeKarios/kariosg-obs-mem/blob/main/Handoffs/Phase%203%20-%20Agent%20Integration%20Plan.md) for per-agent connection, routing and isolated optional skill test gates. Do not equate documented support with compatibility; no global installation approved.

Phase 3.4: [Claude Code writing review](https://github.com/GeorgeKarios/karios-writting-style-skill/blob/e3b3248aefb846ae972edd1f04e44af1450e309b/reviews/2026-11-26-phase-3-4-claude.md). Three guided examples approved, minimal edit passed; loading verified on previous skill revision. Updated revision regression and wider test coverage pending. No global installation.

Phase 3.3: [Codex writing review](https://github.com/GeorgeKarios/karios-writting-style-skill/blob/82c8a14b363e7729f75651befd2bf8d9131fc157/reviews/2026-11-26-phase-3-3-codex.md). All three completed examples approved (two unchanged, one after correction); two blocked guided cases pending. Updated revision regression and broader tests pending.
