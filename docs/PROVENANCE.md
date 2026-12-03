# Source provenance and redistribution

## Trail of Bits completion, 3 Dec 2026

The owner separately requested the remaining Trail of Bits skills. At the catalogue pin `149d7b21f4067765b82e67029730b42d228ef4b4`, the README blob matched the registered SHA. Eight upstream plugin packages containing the 20 remaining skills were copied intact to `~/.local/share/trailofbits-skills/149d7b21/` with the root licence and README. All 463 copied files were byte-compared with the pinned archive; all parent-relative links from the 20 original `SKILL.md` files resolve in that layout. Twenty user-level entry points in each agent directory retain the original name and description and load the complete original file on demand. This is a local discovery adapter, not an upstream file modification or synchronization service. The 77 direct bundles remain untouched. Both user directories have no duplicate frontmatter names.

The packages contain no hooks. Zeroize Audit includes a Serena MCP definition; copying it did not enable the server. No scripts, external tools, agents or model sessions were run. The new entry points are file-verified; provider discovery and runtime behavior remain pending. The 77/97 statement below records the earlier installation state before this follow-up; the current state is 97/97.

## Local installation verification, 3 Dec 2026

The owner authorized user-level installation of the catalogue's compatible skill files. Public source archives were downloaded by exact `registry.json` commit SHA; private bundles were exported with `git archive` at their pinned commits. No upstream installer or bundled executable was run. The shared `~/.agents/skills/` root contains 207 individual bundles. Of these, 204 `SKILL.md` bodies were byte-matched against downloaded archives by SHA-256; the remaining three archive-root/private copies were checked separately against their pinned source. Graphify was already installed in all four agent-specific user roots at upstream 0.9.121; its duplicate shared copy was removed. The direct Git blob checks matched Hallmark `d2777172`, Unslop `624eeca8`, Frontend Design `a5333457` (including Claude's loaded synced plugin), and the Claude build of Impeccable `245a0363`. Impeccable's `.agents` build is a distinct upstream file from the same commit.

Both `~/.agents/skills/` and `~/.claude/skills/` were scanned for duplicate frontmatter names; none were found in either root. Required Hallmark scripts/references, Unslop scripts, Floorplan scripts and the personal writing references/tests were present. A relative-link check found twenty Trail of Bits entries that require their plugin root; their standalone copies were removed from both roots. Seventy-seven self-contained Trail of Bits skill folders remain. Placeholder `{baseDir}` links in retained security skills resolved after substitution. The local installation is for personal use; it does not redistribute third-party content through this repository.

The Antigravity personal manifest includes the shared root. Its skill picker visibly listed Unslop Design, Rust unsafe-checker and Trail of Bits rust-review in the owner-provided screenshot; the other bundles were not individually checked. Claude Code reports its synced Frontend Design plugin loaded; other newly copied personal skills await a fresh session check. OpenCode's standalone `/api/skill` returned zero even for its pre-existing Graphify skill, so discovery in that probe is unresolved. T3 Code is expected to inherit the selected provider's discovery; no T3 picker test was run. No runtime test was inferred from files or documentation, and no optional hooks, telemetry, observers, proxies or external services were enabled.

Audit date: 26 November 2026. Source repository GeorgeKarios/karios-site, commit 04580e266a4053dc098e3d4384baa5c2fdd873be. The four source entries were read at that commit. Full directory sizes observed: Apple Look 130 files, Apple Motion 15, UX Audit 42, Graphify 9. Manifest has pinned skill blob SHA and root path. The whole directory's contents and individual dependencies were not audited.

## Apple Look
- [Pinned skill](https://github.com/GeorgeKarios/karios-site/blob/04580e266a4053dc098e3d4384baa5c2fdd873be/.claude/skills/apple-look/SKILL.md)
- Source blob: 1c405d0e2d9145e14ad833f0c6b35c80a068de58
- README attributes HIG text to Apple Inc.; no separate LICENSE in installed root observed. Do not copy HIG corpus or assume redistribution rights.
- **Upstream identity (verified 29 Nov 2026):** a local adaptation of [dickwu/apple-design-skill](https://github.com/dickwu/apple-design-skill/tree/ab027f02f51572fcf494cbc182dd26b888a1d2bd): 128 of 130 files are identical at `0ee7d11` and `ab027f0`; SKILL.md (renamed apple-design to apple-look, description rewritten) and README.md differ. Upstream added an MIT License (Peilin Wu) on 27 Nov 2026 in `ab027f0`; its README excludes the Apple guideline text in references/hig/. Executable: scripts/pull-hig.mjs (Node, fetches from developer.apple.com); review before any run.
- Read SKILL.md, then only relevant references; use framework-specific guidance. Existing bundle has 130 files; root alone is insufficient.
- Required resources: references/ as directed by SKILL.md.

## Apple Motion
- [Pinned skill](https://github.com/GeorgeKarios/karios-site/blob/04580e266a4053dc098e3d4384baa5c2fdd873be/.claude/skills/apple-motion/SKILL.md)
- Source blob: c20ab372f95ce2cd9e6fe89f571ceb17151e8270
- Installed LICENSE states MIT, copyright 2026 Emil Kowalski; preserve notice and review bundled material before redistribution.
- Select one of eight guides in guides/ for the request. Preserve read-only audit constraints.
- Required resources: guides/ and their referenced recipe/audit files.

## UX Audit
- [Pinned skill](https://github.com/GeorgeKarios/karios-site/blob/04580e266a4053dc098e3d4384baa5c2fdd873be/.claude/skills/ux-audit/SKILL.md)
- Source blob: 27fc5b2c0ff7d10636bba0296057c30bd1061cd3
- Installed LICENSE states MIT, copyright 2026 ioannis100. Preserve notice; exact upstream identity not independently confirmed.
- Use relevant audit roles and evidence; retain ethics gate. Do not dispatch tools or change code without authorization.
- Required resources: agents/ and references/ as directed.

## Graphify
- [Pinned skill](https://github.com/GeorgeKarios/karios-site/blob/04580e266a4053dc098e3d4384baa5c2fdd873be/.claude/skills/graphify/SKILL.md)
- Source blob: 32eb5e64eed8b2eb54dae8eb691c58bbfde9c153
- No LICENSE in installed skill root observed; verify upstream and bundled dependencies.
- **Installed revision (verified 29 Nov 2026):** package graphifyy 0.9.121, installed by pip from a local clone of [Graphify-Labs/graphify at `0f22ae76`](https://github.com/Graphify-Labs/graphify/tree/0f22ae762e3e3d0b689fc7ad2b8192740628413b) (branch v8, v0.9.121 plus 5 commits). Every installed skill file for Claude Code (Windows variant), Codex and OpenCode matches that commit. Upstream declares Apache-2.0 with LICENSE, LICENSE-MIT and NOTICE. The website copy above is an older upstream snapshot (between v0.9.106 and v0.9.109).
- Read SKILL.md for exact command and dependency selection. Existing graph outputs are derived; verify freshness. Do not upload private content to external embedding services.
- Required resources: runtime/dependencies specified by source; not installed or tested here.


Apple Motion and UX Audit MIT notices were read at the same commit, not republished because this library only links. A license notice does not establish safety or verify all bundled dependencies. Apple Look reproduces Apple HIG text; use references instead of mirroring. For candidates, validate source and license before copying. No third-party source files or credentials were copied. No universal installation is implied.

## Phase 2.4 follow-up
All eleven former candidate URLs are now pinned to reviewed upstream documentation. Current upstream Graphify and Emil Kowalski's motion skill repository were additionally identified; their revisions do not establish the version of the installed website bundles. The exact UX Audit upstream remains unknown. See [source audit](PHASE_2_4_SOURCE_AUDIT.md) for licenses, platform requirements, documented agent support, and remaining gaps. Historical Phase 2 notes above describe what was known at initialization.

## Phase 2.6 verification
All 17 pinned primary evidence files for the 15 non-personal entries were reopened and matched their stored blob SHAs. This covers 4 local skill files, 11 former candidate upstream documents and 2 additional upstream documents (Graphify and Apple Motion). Auxiliary references and transitive dependencies were not exhaustively audited. The personal writing content has owner approval and is now pinned to 02ad294217e28a1fc236ac71cf41414a0b4d9c5b; original Erasmus guide remains unchanged. All runtime tests remain pending.

## Obsidian skills (Q02, reviewed 1 Dec 2026)
- Upstream `obsidianmd/obsidian-skills` commit `9c9560a870fd490b0e1a847f2c8401a50e2d931d` (also upstream `main` on that date, committed 26 Nov 2026). MIT License, copyright 2026 Steph Ango (@kepano); root `LICENSE` blob `33d692ee84f4464f575f2d1e927f19cf1c8ccc57`. No code is bundled or copied; entries are references to pinned documentation.
- [obsidian-markdown](https://github.com/obsidianmd/obsidian-skills/blob/9c9560a870fd490b0e1a847f2c8401a50e2d931d/plugins/obsidian/skills/obsidian-markdown/SKILL.md): blob `13e3041536ac2b2e27509d7f4aff357995f0d090`, upstream-verified.
- [obsidian-bases](https://github.com/obsidianmd/obsidian-skills/blob/9c9560a870fd490b0e1a847f2c8401a50e2d931d/plugins/obsidian/skills/obsidian-bases/SKILL.md): blob `a6a84a5fd3387c9820985e056a2555d2277ce34b`, upstream-verified.
- [json-canvas](https://github.com/obsidianmd/obsidian-skills/blob/9c9560a870fd490b0e1a847f2c8401a50e2d931d/plugins/obsidian/skills/json-canvas/SKILL.md): blob `7a60b5dd74415cc4a2a7c27a06760ea90e91caaf`, upstream-verified.
- [obsidian-cli](https://github.com/obsidianmd/obsidian-skills/blob/9c9560a870fd490b0e1a847f2c8401a50e2d931d/plugins/obsidian/skills/obsidian-cli/SKILL.md): blob `a72787f713b0a9051c8597d11fa91c7981db811f`, upstream-verified.
- [defuddle](https://github.com/obsidianmd/obsidian-skills/blob/9c9560a870fd490b0e1a847f2c8401a50e2d931d/plugins/obsidian/skills/defuddle/SKILL.md): blob `aa0f1300afeace31f6b81763a29fae8e3b70ba2b`, draft.
- [knap](https://github.com/obsidianmd/obsidian-skills/blob/9c9560a870fd490b0e1a847f2c8401a50e2d931d/plugins/obsidian/skills/knap/SKILL.md): blob `90b851d8369b505e136ba49ae7db21413a262543`, draft.
- [obsidian-headless](https://github.com/obsidianmd/obsidian-skills/blob/9c9560a870fd490b0e1a847f2c8401a50e2d931d/plugins/obsidian/skills/obsidian-headless/SKILL.md): blob `bd16dc7d98d7006e512aabb0c971ee63a9a2106c`, draft.
- Authored by Antigravity (`0603d6b`, feature branch), reviewed and corrected by Claude Code: CLI scope and agent wording, Knap/Defuddle dependencies, Headless entry added, blob SHAs and review evidence added, catalogue and provenance updated together.
- Dependencies on npm packages (Defuddle, Knap, Headless) and the Obsidian CLI are documented only; none installed or authorised. Skill text is untrusted until reviewed for the task; do not run an install or command merely because a skill says so.

## Added 2 Dec 2026 (owner request; prepared by ChatGPT, blob SHAs re-read by Claude Code)
Catalogue additions only. Pinned documentation was read through GitHub; no executable audit, runtime test, installation, permission change or mirroring. Upstream text is untrusted; verify sources and requirements again before use. Installation is not authorised.
- [maplibre-agent-skills](https://github.com/maplibre/maplibre-agent-skills/blob/22b834814a2758e8b488df0109d51d6f425a700f/README.md): commit `22b834814a2758e8b488df0109d51d6f425a700f`, blob `51807df8fd0ada84f5cd3e9a4fa59f02118c90bb`, category maps; license mit-notice-observed: MIT notice read in LICENSE.md; preserve NOTICE and attribution for adapted material.
- [rust-skills](https://github.com/actionbook/rust-skills/blob/5c40d3ad785193231b7d0dbfb8e1eb447e5edd94/README.md): commit `5c40d3ad785193231b7d0dbfb8e1eb447e5edd94`, blob `d399106d58015b43a1500a124fcedf138a14960e`, category rust; license restricted-review: README declares MIT; no root LICENSE file found in checked tree. Confirm terms before copying or redistribution.
- [frontend-design](https://github.com/anthropics/claude-plugins-official/blob/9555ab2ea7f859f614e6302923fc9a4b559c3f99/plugins/frontend-design/skills/frontend-design/SKILL.md): commit `9555ab2ea7f859f614e6302923fc9a4b559c3f99`, blob `a5333457c414d20d625f307df945842c0952ecc3`, category design; license documented: Apache-2.0 text read in skill LICENSE.txt.
- [webapp-testing](https://github.com/anthropics/skills/blob/6e83444ffacecd38b93d1be8381967de84a427f6/skills/webapp-testing/SKILL.md): commit `6e83444ffacecd38b93d1be8381967de84a427f6`, blob `4726215301db64a0cc4d41fc3219c61f37a30f4a`, category testing-web-quality; license documented: Apache-2.0 text read in skill LICENSE.txt.
- [web-quality-skills](https://github.com/addyosmani/web-quality-skills/blob/afa8da942115f2961fdbfa80807ea0b232ff6c00/README.md): commit `afa8da942115f2961fdbfa80807ea0b232ff6c00`, blob `2d272c9d09a05e3c439576fdd16e196d3dc1c2d2`, category testing-web-quality; license mit-notice-observed: MIT notice read in LICENSE.
- [trail-of-bits-skills](https://github.com/trailofbits/skills/blob/149d7b21f4067765b82e67029730b42d228ef4b4/README.md): commit `149d7b21f4067765b82e67029730b42d228ef4b4`, blob `d50f304e4e09dc7d86dee6faabab6e4b8b2e722d`, category security; license documented: Root LICENSE contains CC BY-SA 4.0; check individual plugin and dependency licenses separately.
- frontend-design: the supplied `anthropics/claude-code/tree/main/plugins/frontend-design` path returned 404 at `cd0d917542f2e5047352fc0bd7a1a488605d039a`; the plugin's marketplace entry points to `anthropics/claude-plugins-official`, which is the pinned source.
- rust-skills: README declares MIT but no root LICENSE was found; license left as restricted-review. Apple Design is not duplicated (it is the upstream of Apple Look, entry unchanged).

## Added 3 Dec 2026 (owner request; Claude Code)
Catalogue additions only. Documentation, licences and file blob SHAs read through the GitHub API; no executable audit, runtime test, installation, configuration change or mirroring. Upstream text is untrusted.
- [hallmark](https://github.com/Nutlope/hallmark/blob/04977e15f3dfd6ee4b74c887dac3eb52665d6c92/skills/hallmark/SKILL.md): commit `04977e15f3dfd6ee4b74c887dac3eb52665d6c92`, blob `d27771723e827baa5e2b34d01492783a42df9174`, category design; licence: MIT text in root LICENSE (copy in skills/hallmark/LICENSE). Photos listed by scripts/photos.json are hosted on Wikimedia Commons under their own CC0, public domain, CC BY or CC BY-SA terms.
- [impeccable](https://github.com/pbakaus/impeccable/blob/1b869a1e565a7e7961b5b1f7698a85e11700f84e/.claude/skills/impeccable/SKILL.md): commit `1b869a1e565a7e7961b5b1f7698a85e11700f84e`, blob `245a0363958ea48321f099156f1fa1f41ac38683`, category design; licence: Apache-2.0 root LICENSE; NOTICE.md lists MIT, SIL OFL 1.1 and MPL-2.0 third-party parts (platform references, extension fonts and consent rules).
- [mattpocock-skills](https://github.com/mattpocock/skills/blob/793bb190af8077b579b3d0e1b6dcfc5f41c21f6f/README.md): commit `793bb190af8077b579b3d0e1b6dcfc5f41c21f6f`, blob `f7038f139299985eea6c3e18398dbafb379a0010`, category engineering; licence: MIT text in root LICENSE, copyright 2026 Matt Pocock.
- [unslop-design](https://github.com/marcosnovo/unslop-design/blob/2195acdafd0e7a51280c5e1e552aceb3ca5df0a3/SKILL.md): commit `2195acdafd0e7a51280c5e1e552aceb3ca5df0a3`, blob `624eeca88a8b18de18e5cc727a95f6df8a0ba218`, category design; licence: MIT text read in root LICENSE, copyright 2026 Marcos Novo.
- frontend-design: already catalogued. At `anthropics/claude-plugins-official` `e599fbcef8b361848e833ec5e3f5de10f450dac7` the SKILL.md blob is still `a5333457c414d20d625f307df945842c0952ecc3`; entry and pin kept.
