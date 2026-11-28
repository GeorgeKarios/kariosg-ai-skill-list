# Phase 2.4 — upstream source audit

26 November 2026. Eleven former candidates reviewed against pinned upstream documentation. No third-party code copied, installed or executed. Public docs are evidence for stated requirements/support, not independent runtime/security tests. For later installation use reviewed release and verify integrity, dependencies and current terms; the pin records evidence, not an instruction to install.

## Claude Mem
- Purpose: Persistent session memory; captures tool activity, compresses it, and retrieves relevant history.
- Source: [thedotmack/claude-mem](https://github.com/thedotmack/claude-mem/blob/9b3b78dfa53f80e7c9c447b9269ceda255ee99d9/README.md) at 9b3b78dfa53f80e7c9c447b9269ceda255ee99d9; document blob 0c19eb60ec5e391f49b3f659dc7c1e6f3fb3afa4.
- License: Apache-2.0 core; hosted cloud and commercial services separate.
- Requirements: Node 20.19+ in 20.x or 22.12+; Bun >=1.2.16 (macOS 27 signed launcher >=1.4.1); uv; bundled SQLite; observer provider; compatible host.
- Documented agents: Claude Code >=2.1.139, Codex CLI, OpenCode >=1.3.4, Antigravity CLI, Cursor, Windsurf, OpenClaw; T3 Code integration for Claude/Codex documented. Some hosts only search memory.
- Setup reference only (not executed): npx claude-mem install (reference only; select local provider and explicit host after review)
- Boundaries: Local memory uses existing provider plan, not necessarily zero inference cost; optional hosted sync/observer paid or trial. Review capture scope, history import and provider transfers. Do not use cloud or global capture by default; Central Brain remains source of truth.
- Further evidence: [LICENSE](https://github.com/thedotmack/claude-mem/blob/9b3b78dfa53f80e7c9c447b9269ceda255ee99d9/LICENSE); [docs/license.md](https://github.com/thedotmack/claude-mem/blob/9b3b78dfa53f80e7c9c447b9269ceda255ee99d9/docs/license.md); [docs/public/installation.mdx](https://github.com/thedotmack/claude-mem/blob/9b3b78dfa53f80e7c9c447b9269ceda255ee99d9/docs/public/installation.mdx).

## Floorplan
- Purpose: Interactive plain-language codebase architecture and request-flow maps.
- Source: [haydenschmitty/floorplan](https://github.com/haydenschmitty/floorplan/blob/94f81b463b7617e06d873ac71323ce71644c8399/README.md) at 94f81b463b7617e06d873ac71323ce71644c8399; document blob bc1b6116407a8594f24a4d00e1441b04529b96c3.
- License: MIT
- Requirements: Node >=18; Claude Code or Codex; core scripts have no external dependencies; local browser for map.
- Documented agents: Claude Code and Codex native plugins documented; others not established.
- Setup reference only (not executed): Claude /plugin marketplace add haydenschmitty/floorplan; Codex marketplace add then floorplan plugin (reference only)
- Boundaries: Uses the signed-in coding agent's plan; generated map and server are local by design, but agent still reads source. Review scope and never publish private maps. Compare with Graphify instead of installing both globally.
- Further evidence: [LICENSE](https://github.com/haydenschmitty/floorplan/blob/94f81b463b7617e06d873ac71323ce71644c8399/LICENSE); [docs/codex.md](https://github.com/haydenschmitty/floorplan/blob/94f81b463b7617e06d873ac71323ce71644c8399/docs/codex.md).

## Apple Design
- Purpose: Apple HIG-based UI and accessibility reviews across mobile and desktop frameworks.
- Source: [dickwu/apple-design-skill](https://github.com/dickwu/apple-design-skill/blob/0ee7d11f3dcd0225f56d6136799094b2d51f7a30/README.md) at 0ee7d11f3dcd0225f56d6136799094b2d51f7a30; document blob 279fb20956f984901135d2cb89835c2c241da347.
- License: Restricted/unclear redistribution: README attributes reproduced guidelines to Apple Inc.; no blanket OSS grant established for the corpus.
- Requirements: SKILL.md and references; Node >=18 for optional HIG refresh script; skills CLI requires Node if used.
- Documented agents: Claude Code, Codex, Cursor, Antigravity, OpenCode, Windsurf and skills-capable hosts documented.
- Setup reference only (not executed): npx skills add dickwu/apple-design-skill (reference only)
- Boundaries: This is verified upstream of installed Apple Look, not proof of a separate intended Apple Design entry. Another real project, Emil Kowalski's apple-design, is a distinct motion/design guide; owner must confirm intended identity. Avoid double-loading; do not mirror HIG corpus.
- Further evidence: [README.md](https://github.com/dickwu/apple-design-skill/blob/0ee7d11f3dcd0225f56d6136799094b2d51f7a30/README.md); [AGENTS.md](https://github.com/dickwu/apple-design-skill/blob/0ee7d11f3dcd0225f56d6136799094b2d51f7a30/AGENTS.md).

## Humanizer
- Purpose: Edit AI-style prose toward natural, clear writing while retaining meaning.
- Source: [blader/humanizer](https://github.com/blader/humanizer/blob/a32f24407364c74c812b43c15926d638bee1e072/README.md) at a32f24407364c74c812b43c15926d638bee1e072; document blob 86dc45f76a5755a85c57013088b38c6dd2e73e18.
- License: MIT
- Requirements: Markdown skill; Node/npx only for skills CLI install; Claude plugin requires Claude Code >=2.1.142; no standalone inference runtime required for Markdown use.
- Documented agents: Claude Code, Codex, Pi, Claude.ai/Desktop skill upload, Gemini CLI, GitHub Copilot, Windsurf and compatible skill hosts documented.
- Setup reference only (not executed): npx skills add blader/humanizer --agent codex (reference only)
- Boundaries: General editing aid, not proof of human authorship or a substitute for approved personal voice. Do not add false details or use to misrepresent authorship.
- Further evidence: [LICENSE](https://github.com/blader/humanizer/blob/a32f24407364c74c812b43c15926d638bee1e072/LICENSE); [AGENTS.md](https://github.com/blader/humanizer/blob/a32f24407364c74c812b43c15926d638bee1e072/AGENTS.md).

## Ponytail
- Purpose: Coding restraint and simplicity; reduce unnecessary code and overengineering.
- Source: [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail/blob/ebd8654c2c627f721eb8f9c0d1bd4090a29f9e10/INSTALL.md) at ebd8654c2c627f721eb8f9c0d1bd4090a29f9e10; document blob efb0deba75dbe947ebeab1a7bf480772e1c997bd.
- License: MIT
- Requirements: Markdown rules; Node on PATH for Claude/Codex/Cursor lifecycle hooks; host-specific adapters; review hook trust.
- Documented agents: Claude Code, Codex, OpenCode, Antigravity CLI, Cursor, Gemini, Copilot, Pi, Hermes and other documented adapters.
- Setup reference only (not executed): Codex marketplace add DietrichGebert/ponytail; review hooks before trust (reference only)
- Boundaries: Not a context proxy; benchmark output and correctness separately. Do not let brevity skip tests, security or requirements. Avoid ultra/default global mode until evaluated.
- Further evidence: [LICENSE](https://github.com/DietrichGebert/ponytail/blob/ebd8654c2c627f721eb8f9c0d1bd4090a29f9e10/LICENSE); [README.md](https://github.com/DietrichGebert/ponytail/blob/ebd8654c2c627f721eb8f9c0d1bd4090a29f9e10/README.md).

## Headroom
- Purpose: Context compression library, local proxy, MCP and optional cross-agent memory.
- Source: [headroomlabs-ai/headroom](https://github.com/headroomlabs-ai/headroom/blob/c9d7eae7e6254ff9864f1c1bd505ae1e37adca31/README.md) at c9d7eae7e6254ff9864f1c1bd505ae1e37adca31; document blob 9752d595596e19aab55a9e920f6207ac28ac5fa1.
- License: Apache-2.0
- Requirements: Python >=3.11; recommended isolated uv Python 3.13 for CLI; optional extras for proxy/ML/MCP; npm SDK library only; native/dependency packages per pyproject.
- Documented agents: Claude Code, Codex, OpenCode, Cursor, Copilot, Aider and other wrappers; MCP-capable clients via server. Antigravity/T3 native integration not established.
- Setup reference only (not executed): uv tool install --python 3.13 'headroom-ai[all]' (reference only)
- Boundaries: Intercepts model requests and caches original content; optional learn/memory can alter instruction files. Review routes, provider auth, local cache and retention. Baseline before enabling; no stacking with Caveman proxy initially.
- Further evidence: [LICENSE](https://github.com/headroomlabs-ai/headroom/blob/c9d7eae7e6254ff9864f1c1bd505ae1e37adca31/LICENSE); [pyproject.toml](https://github.com/headroomlabs-ai/headroom/blob/c9d7eae7e6254ff9864f1c1bd505ae1e37adca31/pyproject.toml).

## Token Optimizer
- Purpose: Analyze token spend, context quality, compaction, tool-result archives and optimization opportunities.
- Source: [alexgreensh/token-optimizer](https://github.com/alexgreensh/token-optimizer/blob/9a8c35e209fdd9c62804e04bccfa5831acfd429c/README.md) at 9a8c35e209fdd9c62804e04bccfa5831acfd429c; document blob 66f352c741c001eee8ac3c99ba890d02a4b74d4d.
- License: PolyForm Noncommercial 1.0.0 + small-business permission; source-available, not unrestricted OSS.
- Requirements: Python >=3.9 for Python hooks; Python stdlib only for Claude/Codex documented; TypeScript adapters for OpenCode/OpenClaw; host-dependent hooks and install scripts.
- Documented agents: Claude Code, Codex, OpenCode, OpenClaw, Hermes, Copilot, Pi; Antigravity beta documented.
- Setup reference only (not executed): Codex plugin marketplace add alexgreensh/token-optimizer (reference only)
- Boundaries: Pinned LICENSE-SMALL-BUSINESS.md requires BOTH fewer than 5 people AND revenue under USD 20k/month for internal business use. README summaries have used OR; follow actual license. Personal noncommercial use permitted; no business deployment until eligibility reviewed. Audit/measurement before active compression.
- Further evidence: [LICENSE](https://github.com/alexgreensh/token-optimizer/blob/9a8c35e209fdd9c62804e04bccfa5831acfd429c/LICENSE); [LICENSE-SMALL-BUSINESS.md](https://github.com/alexgreensh/token-optimizer/blob/9a8c35e209fdd9c62804e04bccfa5831acfd429c/LICENSE-SMALL-BUSINESS.md).

## Caveman
- Purpose: Concise agent responses plus optional local proxy, compression, routing and tool-output optimizations.
- Source: [JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman/blob/e74a11ccdb38b98d15c9f9545787c907dd15f0ab/README.md) at e74a11ccdb38b98d15c9f9545787c907dd15f0ab; document blob 70767a9ada4fce466e6d5343e298509176c7093f.
- License: Apache-2.0 for repository from 3.0.0; older releases split MIT/BSL; cloud separate commercial service; third-party notices apply.
- Requirements: Node >=18 for skills/hooks; Node >=22.13 for compression/routing CLI; Bun alternative for some file-based installs; host runtime requirements.
- Documented agents: Claude Code, Codex, OpenCode, Gemini CLI, Antigravity CLI and other adapters documented.
- Setup reference only (not executed): See pinned INSTALL.md; select a single host and dry-run if later approved.
- Boundaries: CLI telemetry enabled by default; README documents opt-out. Cloud model routing sends full requests to separate service; keep cloud off and review telemetry. Some features can alter model routing/config. Test concise skill separately from proxy; avoid stacking compressors.
- Further evidence: [LICENSING.md](https://github.com/JuliusBrussee/caveman/blob/e74a11ccdb38b98d15c9f9545787c907dd15f0ab/LICENSING.md); [INSTALL.md](https://github.com/JuliusBrussee/caveman/blob/e74a11ccdb38b98d15c9f9545787c907dd15f0ab/INSTALL.md).

## Claude Code Setup
- Purpose: Read-only project analysis recommending hooks, MCP, skills, subagents and commands.
- Source: [anthropics/claude-plugins-official](https://github.com/anthropics/claude-plugins-official/blob/0fbfda5a91f4adc311daca25acc99132f40f0b6e/plugins/claude-code-setup/README.md) at 0fbfda5a91f4adc311daca25acc99132f40f0b6e; document blob 7a2a58d944c06b6052a036164b778b8c2a07f5b8.
- License: Apache-2.0 (plugin-specific LICENSE)
- Requirements: Claude Code plugin-capable host; no additional runtime specified by plugin README; suggested tools have their own dependencies.
- Documented agents: Claude Code only verified; not a native Codex/OpenCode/Antigravity plugin.
- Setup reference only (not executed): Claude Code /plugin install claude-code-setup@claude-plugins-official (reference only)
- Boundaries: Recommendations only; do not treat recommendations as authorization. Review suggested tools individually.
- Further evidence: [plugins/claude-code-setup/LICENSE](https://github.com/anthropics/claude-plugins-official/blob/0fbfda5a91f4adc311daca25acc99132f40f0b6e/plugins/claude-code-setup/LICENSE).

## Task Observer
- Purpose: Record task corrections and repeated workflows; propose staged skill improvements for review.
- Source: [rebelytics/one-skill-to-rule-them-all](https://github.com/rebelytics/one-skill-to-rule-them-all/blob/49d3c488af6311963e18e1a4fd9c309ff3c61b80/README.md) at 49d3c488af6311963e18e1a4fd9c309ff3c61b80; document blob 97f4c96519e696f3fdede81879562c95325b9826.
- License: CC BY 4.0; attribute Eoghan Henn and contributors; preserve attribution and indicate changes.
- Requirements: Full skills/task-observer/ bundle, references and Bash helpers; local writable workspace, Node for documented skills CLI install; Windows Bash path considerations.
- Documented agents: Claude apps/Cowork and Claude Code explicitly documented; Codex and OpenCode community ports based on older versions (not equivalent/current native support).
- Setup reference only (not executed): npx skills@1.8.1 add rebelytics/one-skill-to-rule-them-all --skill task-observer (reference only)
- Boundaries: Captures observations; normal operation documented as local. Keep private review log scoped, exclude secrets, do not export observations or activate staged changes without approval.
- Further evidence: [LICENSE](https://github.com/rebelytics/one-skill-to-rule-them-all/blob/49d3c488af6311963e18e1a4fd9c309ff3c61b80/LICENSE); [skills/task-observer/SKILL.md](https://github.com/rebelytics/one-skill-to-rule-them-all/blob/49d3c488af6311963e18e1a4fd9c309ff3c61b80/skills/task-observer/SKILL.md); [skills/task-observer/references/environments.md](https://github.com/rebelytics/one-skill-to-rule-them-all/blob/49d3c488af6311963e18e1a4fd9c309ff3c61b80/skills/task-observer/references/environments.md).

## Vercel Agent Desktop
- Purpose: Native desktop UI observation and operation through CLI/accessibility trees.
- Source: [vercel-labs/agent-desktop](https://github.com/vercel-labs/agent-desktop/blob/ce2ddf07226346818de2a1c6bae9869cfad142df/docs/install.md) at ce2ddf07226346818de2a1c6bae9869cfad142df; document blob ca83283049a2f287ec8ac8ef9760cd7102e4e563.
- License: Apache-2.0
- Requirements: Node >=18 for npm distribution with native binaries; macOS accessibility and optionally screen recording/automation permissions; Linux graphical session with AT-SPI; source builds Rust 1.89 and C toolchain.
- Documented agents: Any agent capable of invoking local CLI; skills CLI package available. Named T3/Perplexity integrations not verified; host sandbox/permissions determine usability.
- Setup reference only (not executed): npm install -g agent-desktop; npx skills add vercel-labs/agent-desktop --skill agent-desktop (reference only)
- Boundaries: High-impact desktop permissions; only enable on user-approved machine, observe/confirm sensitive actions, no credentials capture. No global installation.
- Further evidence: [LICENSE](https://github.com/vercel-labs/agent-desktop/blob/ce2ddf07226346818de2a1c6bae9869cfad142df/LICENSE); [README.md](https://github.com/vercel-labs/agent-desktop/blob/ce2ddf07226346818de2a1c6bae9869cfad142df/README.md); [skills/agent-desktop/SKILL.md](https://github.com/vercel-labs/agent-desktop/blob/ce2ddf07226346818de2a1c6bae9869cfad142df/skills/agent-desktop/SKILL.md).

## Additional findings
- Graphify: official upstream [pinned README](https://github.com/Graphify-Labs/graphify/blob/02c27dc246cd7bc359d0f4acaf53a3fce595bc1e/README.md) and pyproject reviewed. Current upstream Apache-2.0 with historical MIT notices; package graphifyy, Python 3.11.5–3.14; many hosts supported. Exact installed version unresolved. Cloud optional and not authorized.
- Apple Motion: [Emil Kowalski's repository](https://github.com/emilkowalski/skills/blob/64eb3deb9a5fbfa041faf783e0bc3fd635872e9c/README.md) and MIT LICENSE reviewed; same license blob as website bundle, overlapping guide names; exact bundle revision unresolved. The upstream contains a separate apple-design guide for web motion, not the dickwu HIG reviewer. Ask owner which was originally intended.
- UX Audit: verified local source and MIT notice; exact upstream unknown. Apple Look: verified local source and documented upstream; HIG corpus redistribution not approved.
- My Writing Style remains private draft, outside this audit; Phase 2.5 owner review next.

## Recommended sequence (proposal, not installed)
Phase 3: establish base Central Brain access without automatic memory or token proxies. Evaluate Floorplan/Graphify on limited repository; selective design skill loading; then audit token use. Test Claude Mem and Task Observer independently only with explicit scoped capture approval; do not replace GitHub authority. Headroom and Caveman overlap in compression, routing and memory; test one at a time. Ponytail changes coding behavior; Humanizer overlaps personal writing. Vercel Agent Desktop requires distinct user-controlled permission review. Claude Code Setup is Claude-specific. Runtime compatibility with T3 providers and all intended agents remains unverified.

## Update 29 Nov 2026 (Central Brain B37 and B28)
- Graphify: the installed version is now established: graphifyy 0.9.121 from upstream commit `0f22ae76` (v0.9.121 plus 5 commits); all installed skill files match it. The website copy is an older upstream snapshot. See [provenance](PROVENANCE.md).
- Apple Design versus Apple Look: resolved from the source trees. Apple Look is a local adaptation of dickwu/apple-design-skill (128 of 130 files identical), so the Apple Design entry is its upstream, not a separate skill. The owner's original candidate link was the dickwu repository. Emil Kowalski's apple-design guide is a different project and is not catalogued.
- Still open (no installation implied): runtime tests for every entry; exact upstream revisions of the Apple Motion and UX Audit bundles; redistribution of the Apple HIG corpus (Apple Inc.); review of scripts/pull-hig.mjs before any run.
