# Skill catalogue

## Windows user-level installation (3 Dec 2026)

The 33 entries below are source records, not 33 separate installable skills. The verified shared directory `~/.agents/skills/` now contains **227** individual `SKILL.md` bundles from the catalogue. Codex and OpenCode document this as a user-level source; Antigravity's personal `~/.gemini/config/skills.json` includes it through its native discovery manifest. Claude Code uses `~/.claude/skills/`; a second copy is needed there. T3 Code uses the selected provider's skills. No source was added to every prompt: agents advertise names and descriptions and load a skill on demand.

The copies are **installed files**, not a blanket runtime pass. Claude Code's `frontend-design` synced plugin is reported loaded by `claude plugin list`, and its `SKILL.md` matches the catalogue blob. An OpenCode standalone `/api/skill` probe returned zero entries, including pre-existing Graphify, so its runtime discovery remains unresolved. Antigravity visibly listed Unslop Design, Rust unsafe-checker and Trail of Bits rust-review in its skill picker (owner screenshot); the other bundles were not individually checked. Codex, Claude Code personal skill discovery and T3 Code picker were not tested in a new agent session. See each `local_installation` record in [registry.json](../registry.json) for the revision, locations, documented compatible agents, dependencies, discovery evidence, runtime state and limitations.

Installed collection counts: Matt Pocock 27/27, MapLibre 12/12, Rust 38/38, Web Quality 6/6, Trail of Bits 97/97, Ponytail 6/6, Token Optimizer 5/5, and Caveman 22/22. Twenty Trail of Bits skills require plugin-relative files outside their skill folder. They now have user-level on-demand entry points that read unchanged pinned originals from `~/.local/share/trailofbits-skills/149d7b21/plugins/`; all 463 extracted source files match the pinned archive, and the original relative links resolve. No plugin hook or MCP server was enabled. Apple Design is Apple Look's upstream identity, so it remains one logical skill. Apple Look remains project-only because its 130-file bundle includes Apple HIG text subject to the Central Brain no-copy rule. Existing customized `ux-audit`, Claude's `research` skill, and synced Frontend Design were preserved. Graphify was already present in all four agent-specific user roots at upstream 0.9.121, so its duplicate shared copy was removed. Across all roots, 229 distinct catalogue skill IDs are available globally (227 shared, Graphify in existing roots, and one Claude-only setup skill).

No hook, proxy, observer, paid service, external account, telemetry option, or Impeccable engine binary was enabled. `claude-mem`, Task Observer, Vercel Agent Desktop, the pilot-scoped Obsidian CLI and three draft Obsidian entries remain uninstalled; see their registry limitations. Runtime dependencies are installed or run only when an authorized task needs them.

| Category | Skill | Evidence state | Source |
|---|---|---|---|
| design | Apple Look | source-verified | [Pinned local source](https://github.com/GeorgeKarios/karios-site/blob/04580e266a4053dc098e3d4384baa5c2fdd873be/.claude/skills/apple-look/SKILL.md) |
| design | Apple Motion | source-verified | [Pinned local source](https://github.com/GeorgeKarios/karios-site/blob/04580e266a4053dc098e3d4384baa5c2fdd873be/.claude/skills/apple-motion/SKILL.md) |
| design | UX Audit | source-verified | [Pinned local source](https://github.com/GeorgeKarios/karios-site/blob/04580e266a4053dc098e3d4384baa5c2fdd873be/.claude/skills/ux-audit/SKILL.md) |
| codebase-maps | Graphify | source-verified; installed 0.9.121 matched upstream | [Installed revision `0f22ae76`](https://github.com/Graphify-Labs/graphify/tree/0f22ae762e3e3d0b689fc7ad2b8192740628413b) · [historical website copy](https://github.com/GeorgeKarios/karios-site/blob/04580e266a4053dc098e3d4384baa5c2fdd873be/.claude/skills/graphify/SKILL.md) |
| codebase-maps | Claude Mem | upstream-verified | [Pinned documentation](https://github.com/thedotmack/claude-mem/blob/9b3b78dfa53f80e7c9c447b9269ceda255ee99d9/README.md) |
| codebase-maps | Floorplan | upstream-verified | [Pinned documentation](https://github.com/haydenschmitty/floorplan/blob/94f81b463b7617e06d873ac71323ce71644c8399/README.md) |
| design | Apple Design | upstream-verified; same skill as Apple Look (upstream) | [Pinned documentation](https://github.com/dickwu/apple-design-skill/blob/0ee7d11f3dcd0225f56d6136799094b2d51f7a30/README.md) |
| design | Frontend Design (Anthropic) | upstream-verified | [Pinned documentation](https://github.com/anthropics/claude-plugins-official/blob/9555ab2ea7f859f614e6302923fc9a4b559c3f99/plugins/frontend-design/skills/frontend-design/SKILL.md) |
| writing | Humanizer | upstream-verified | [Pinned documentation](https://github.com/blader/humanizer/blob/a32f24407364c74c812b43c15926d638bee1e072/README.md) |
| token-optimization | Ponytail | upstream-verified | [Pinned documentation](https://github.com/DietrichGebert/ponytail/blob/ebd8654c2c627f721eb8f9c0d1bd4090a29f9e10/INSTALL.md) |
| token-optimization | Headroom | upstream-verified | [Pinned documentation](https://github.com/headroomlabs-ai/headroom/blob/c9d7eae7e6254ff9864f1c1bd505ae1e37adca31/README.md) |
| token-optimization | Token Optimizer | upstream-verified | [Pinned documentation](https://github.com/alexgreensh/token-optimizer/blob/9a8c35e209fdd9c62804e04bccfa5831acfd429c/README.md) |
| token-optimization | Caveman | upstream-verified | [Pinned documentation](https://github.com/JuliusBrussee/caveman/blob/e74a11ccdb38b98d15c9f9545787c907dd15f0ab/README.md) |
| agent-setup | Claude Code Setup | upstream-verified | [Pinned documentation](https://github.com/anthropics/claude-plugins-official/blob/0fbfda5a91f4adc311daca25acc99132f40f0b6e/plugins/claude-code-setup/README.md) |
| agent-setup | Task Observer | upstream-verified | [Pinned documentation](https://github.com/rebelytics/one-skill-to-rule-them-all/blob/49d3c488af6311963e18e1a4fd9c309ff3c61b80/README.md) |
| agent-setup | Vercel Agent Desktop | upstream-verified | [Pinned documentation](https://github.com/vercel-labs/agent-desktop/blob/ce2ddf07226346818de2a1c6bae9869cfad142df/docs/install.md) |
| writing | My Writing Style | owner-approved | [Pinned approved source](https://github.com/GeorgeKarios/karios-writting-style-skill/blob/82c8a14b363e7729f75651befd2bf8d9131fc157/SKILL.md) |
| knowledge | Obsidian Markdown | upstream-verified | [Pinned documentation](https://github.com/obsidianmd/obsidian-skills/blob/9c9560a870fd490b0e1a847f2c8401a50e2d931d/plugins/obsidian/skills/obsidian-markdown/SKILL.md) |
| knowledge | Obsidian Bases | upstream-verified | [Pinned documentation](https://github.com/obsidianmd/obsidian-skills/blob/9c9560a870fd490b0e1a847f2c8401a50e2d931d/plugins/obsidian/skills/obsidian-bases/SKILL.md) |
| knowledge | JSON Canvas | upstream-verified | [Pinned documentation](https://github.com/obsidianmd/obsidian-skills/blob/9c9560a870fd490b0e1a847f2c8401a50e2d931d/plugins/obsidian/skills/json-canvas/SKILL.md) |
| knowledge | Obsidian CLI (pilot scope only) | upstream-verified | [Pinned documentation](https://github.com/obsidianmd/obsidian-skills/blob/9c9560a870fd490b0e1a847f2c8401a50e2d931d/plugins/obsidian/skills/obsidian-cli/SKILL.md) |
| knowledge | Defuddle (optional future) | draft | [Pinned documentation](https://github.com/obsidianmd/obsidian-skills/blob/9c9560a870fd490b0e1a847f2c8401a50e2d931d/plugins/obsidian/skills/defuddle/SKILL.md) |
| knowledge | Knap (optional future) | draft | [Pinned documentation](https://github.com/obsidianmd/obsidian-skills/blob/9c9560a870fd490b0e1a847f2c8401a50e2d931d/plugins/obsidian/skills/knap/SKILL.md) |
| knowledge | Obsidian Headless (optional future; paid Sync) | draft | [Pinned documentation](https://github.com/obsidianmd/obsidian-skills/blob/9c9560a870fd490b0e1a847f2c8401a50e2d931d/plugins/obsidian/skills/obsidian-headless/SKILL.md) |
| maps | MapLibre Agent Skills | upstream-verified | [Pinned documentation](https://github.com/maplibre/maplibre-agent-skills/blob/22b834814a2758e8b488df0109d51d6f425a700f/README.md) |
| rust | Rust Skills (Actionbook) | upstream-verified | [Pinned documentation](https://github.com/actionbook/rust-skills/blob/5c40d3ad785193231b7d0dbfb8e1eb447e5edd94/README.md) |
| testing-web-quality | Webapp Testing (Anthropic) | upstream-verified | [Pinned documentation](https://github.com/anthropics/skills/blob/6e83444ffacecd38b93d1be8381967de84a427f6/skills/webapp-testing/SKILL.md) |
| testing-web-quality | Web Quality Skills (Addy Osmani) | upstream-verified | [Pinned documentation](https://github.com/addyosmani/web-quality-skills/blob/afa8da942115f2961fdbfa80807ea0b232ff6c00/README.md) |
| security | Trail of Bits Skills | upstream-verified | [Pinned documentation](https://github.com/trailofbits/skills/blob/149d7b21f4067765b82e67029730b42d228ef4b4/README.md) |
| design | Hallmark | upstream-verified | [Pinned documentation](https://github.com/Nutlope/hallmark/blob/04977e15f3dfd6ee4b74c887dac3eb52665d6c92/skills/hallmark/SKILL.md) |
| design | Impeccable | upstream-verified | [Pinned documentation](https://github.com/pbakaus/impeccable/blob/1b869a1e565a7e7961b5b1f7698a85e11700f84e/.claude/skills/impeccable/SKILL.md) |
| engineering | Matt Pocock Skills | upstream-verified | [Pinned documentation](https://github.com/mattpocock/skills/blob/793bb190af8077b579b3d0e1b6dcfc5f41c21f6f/README.md) |
| design | Unslop Design | upstream-verified | [Pinned documentation](https://github.com/marcosnovo/unslop-design/blob/2195acdafd0e7a51280c5e1e552aceb3ca5df0a3/SKILL.md) |

[Phase 2.4 audit](PHASE_2_4_SOURCE_AUDIT.md) · [Manifest](../registry.json). Four local source entries, eleven upstream-reviewed entries, one owner-approved writing skill (runtime pending). Apple Design (dickwu) is the upstream of the installed Apple Look, not a separate skill (resolved 29 Nov 2026). All runtime checks pending. No third-party installation.

2 Dec 2026 (owner request): six upstream-verified entries added (maps, rust, design, testing-web-quality, security); registry now holds 29 entries. Earlier totals above are historical. Not installed; runtime pending.

Phase 3.4: Claude Code partial writing runtime pass; three guided drafts owner-approved. Overall runtime pending. See registry runtime_evidence for tested revision and remaining cases.

Phase 3.3: Codex partial writing runtime; all three completed examples approved (two unchanged, one after qualifier correction); two guided cases blocked. Overall runtime pending. See registry runtime_evidence.

Q02 (1 Dec 2026): seven entries from `obsidianmd/obsidian-skills` pinned at `9c9560a870fd490b0e1a847f2c8401a50e2d931d` (MIT): four upstream-verified (Markdown, Bases, JSON Canvas, CLI) and three draft (Defuddle, Knap, Headless; the last needs a paid subscription). Nothing installed; runtime tests pending. CLI use is limited to the controlled pilot recorded in the registry `approved_scope`.

Q02 pilot (1 Dec 2026): Markdown, Bases and JSON Canvas verified on desktop in a disposable vault (Claude Code only; visual checks by the owner, screenshots reviewed by ChatGPT). Obsidian CLI partial: reads, create, append, base:query verified; rename with link update is a known limitation. Not verified: iPhone, sync round trip, other agents. Entries remain references, not installed or approved capabilities.

3 Dec 2026 (owner request): four upstream-verified entries added (Hallmark, Impeccable, Unslop Design under design; Matt Pocock Skills under engineering); registry now holds 33 entries. Frontend Design was already listed and was rechecked, not duplicated. Not installed; runtime pending.
