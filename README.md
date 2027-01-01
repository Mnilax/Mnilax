<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
  <img src="assets/header.svg" width="100%" alt="Mnilax · AI tools, 3D models and games">
</picture>

I build tools for AI agents. Most of my work starts with a question I run into while coding. Can I run this model locally? Which context is worth the tokens? Can I prove that a patch actually fixes the bug?

[AI projects](#ai-projects) · [Open source](#open-source) · [Release credits](#release-credits) · [3D & games](#3d--games) · [X](https://x.com/Mnilax)

## [Mergecraft](https://github.com/Mnilax/mergecraft)

**My open-source workflow for shipping a fix with a coding agent.** Give the agent a bug report. Reproduce it on the original code, run the same test against the patch, then show the reviewer what changed.

| Before coding | Before opening a PR | After submitting |
| --- | --- | --- |
| [Repository Scout](https://github.com/Mnilax/mergecraft/blob/main/docs/scout.md) checks recent contributions and helps spot overlapping work. | [Test Comparison](https://github.com/Mnilax/mergecraft/blob/main/docs/compare.md) puts both test runs side by side. | [PR Dashboard](https://github.com/Mnilax/mergecraft/blob/main/docs/dashboard.md) shows which reviews and checks need attention. |

[Install the skill](https://github.com/Mnilax/mergecraft#install) · [Browse 16 prompts](https://github.com/Mnilax/mergecraft/blob/main/skill/mergecraft/prompts.md) · Codex, Claude Code, Antigravity and T3 Code

## AI projects

**[AI Hall](https://aihall.app/)** · A free AI university. Test your skills, follow a career roadmap, and work through lectures and projects with your own AI professor.

**[Grok5.fun](https://grok5.fun/)** · An independent guide to Grok 5. Watch demos, copy the prompts behind them, and follow step-by-step guides.

**[DOOMai](https://doomai.app/)** · Compare official AI offers and check whether you qualify as a student, educator, startup founder or open-source contributor.

- **[uncaged](https://github.com/Mnilax/uncaged)** matches local AI models to your hardware and launches them.
- **[PulsePill](https://github.com/Mnilax/PulsePill)** shows active T3 Code threads and PC vitals in a compact Windows overlay.
- **[Infographic Skill](https://github.com/Mnilax/infographic-skill)** turns a JSON spec into editable SVG and high-resolution PNG graphics in Claude.
- **[Setlist](https://setlist.mnimiy.com/)** provides recurring tasks for Claude Duet. **[OpenRows](https://openrows.mnimiy.com/)** indexes AI and quantitative finance resources.

## Release credits

| Project | Channel | Releases that credit my work |
| --- | --- | --- |
| T3 Code | Stable | [0.1.18](https://github.com/pingdotgg/t3code/releases/tag/v0.1.18) · Three fixes for reading EPUB chapters |
| T3 Code | Nightly | [6911](https://github.com/pingdotgg/t3code/releases/tag/v0.1.19-nightly.20261228.6911) · [6872](https://github.com/pingdotgg/t3code/releases/tag/v0.1.19-nightly.20261227.6872) · [6833](https://github.com/pingdotgg/t3code/releases/tag/v0.1.19-nightly.20261226.6833) · [6774](https://github.com/pingdotgg/t3code/releases/tag/v0.1.18-nightly.20261225.6774) · [6733](https://github.com/pingdotgg/t3code/releases/tag/v0.1.18-nightly.20261224.6733) · [6701](https://github.com/pingdotgg/t3code/releases/tag/v0.1.18-nightly.20261223.6701) · [6652](https://github.com/pingdotgg/t3code/releases/tag/v0.1.18-nightly.20261223.6652) · [6614](https://github.com/pingdotgg/t3code/releases/tag/v0.1.18-nightly.20261222.6614) · [6600](https://github.com/pingdotgg/t3code/releases/tag/v0.1.18-nightly.20261222.6600) · [6587](https://github.com/pingdotgg/t3code/releases/tag/v0.1.18-nightly.20261221.6587) · [6559](https://github.com/pingdotgg/t3code/releases/tag/v0.1.18-nightly.20261221.6559) · [6546](https://github.com/pingdotgg/t3code/releases/tag/v0.1.18-nightly.20261220.6546) · [6491](https://github.com/pingdotgg/t3code/releases/tag/v0.1.18-nightly.20261219.6491) |
| Google · VROOOM | Stable | [0.1.1](https://github.com/google/vrooom/releases/tag/v0.1.1) · 3 fixes for FP16 math, RGB9E5 rounding and masked color writes. [0.1.0](https://github.com/google/vrooom/releases/tag/v0.1.0) · 11 changes to image handling, textures and SPIR-V. |
| Ultralytics · YOLO | Stable | [8.4.266](https://github.com/ultralytics/ultralytics/releases/tag/v8.4.266) · Saved labels keep large tracking IDs distinct. |
| Vercel · Skills | Stable | [1.13.0](https://github.com/vercel-labs/skills/releases/tag/v1.13.0) · Fixed search prompt redraws in narrow terminals. |
| RAGFlow | Stable | [0.27.3](https://github.com/infiniflow/ragflow/releases/tag/v0.27.3) · Repaired documentation links and the license reference. |
| RAGFlow | Release candidates | [1.0.0-rc2](https://github.com/infiniflow/ragflow/releases/tag/v1.0.0-rc2) · Fixed external wiki links. [1.0.0-rc1](https://github.com/infiniflow/ragflow/releases/tag/v1.0.0-rc1) · Repaired documentation links. |
| Orca | Stable | [1.4.329](https://github.com/stablyai/orca/releases/tag/v1.4.329) · My first contribution, a fix for terminal links with UTC timestamps. |

**Coming up** · [Glances 5.0.2](https://github.com/nicolargo/glances/pull/4053#issuecomment-8223907375) is scheduled to include my CSV rotation fix.

## Open source

**100 accepted PRs across 21 selected projects**

[Telegram · Regular](https://github.com/TelegramMessenger/telegram-macos/blob/loom/LEADERBOARD.md) · **[274 points](https://github.com/TelegramMessenger/telegram-macos/pull/6066#issuecomment-8142887639)** ([85 at the close of round one](https://github.com/TelegramMessenger/telegram-macos/blob/e6a9728f4db8fea611d329110be684f5c54e765b/LEADERBOARD.md)).

| Project | What I contributed | Accepted PRs |
| --- | --- | --- |
| [Google · VROOOM](https://github.com/google/vrooom) | Added depth and stencil blit destinations. Fixed RGB9E5 color rounding, texture scaling, compressed mip selection and integer sampling at cube map corners. Preserved masked FP16 channels bit for bit and corrected rounding near zero, in matrix products and in dot products. Also fixed SPIR-V vector comparisons and selection in specialization constants, plus Vulkan queries for external memory and DRM image layouts. | **14 PRs** · [#113](https://github.com/google/vrooom/pull/113) · [#112](https://github.com/google/vrooom/pull/112) · [#80](https://github.com/google/vrooom/pull/80) · [#68](https://github.com/google/vrooom/pull/68) · [#61](https://github.com/google/vrooom/pull/61) · [#58](https://github.com/google/vrooom/pull/58) · [#55](https://github.com/google/vrooom/pull/55) · [#52](https://github.com/google/vrooom/pull/52) · [#46](https://github.com/google/vrooom/pull/46) · [#42](https://github.com/google/vrooom/pull/42) · [#41](https://github.com/google/vrooom/pull/41) · [#32](https://github.com/google/vrooom/pull/32) · [#28](https://github.com/google/vrooom/pull/28) · [#26](https://github.com/google/vrooom/pull/26) |
| [Telegram · macOS](https://github.com/TelegramMessenger/telegram-macos) | Cut license collection from 12.6 s to 116 ms in a Linux packaging benchmark with 208 libraries. Fixed missing time zone data in Windows builds and made the app and its window helper use the same library directory. Fixed stale app and test binaries after changes to the Rust engine or Windows import library. Made Windows rebuilds reuse unchanged assets and DLLs and handle switches between files and folders. Simplified clipboard handling and formula rendering. Moved recent searches into the Settings sidebar. | **32 PRs** · [#9256](https://github.com/TelegramMessenger/telegram-macos/pull/9256) · [#9101](https://github.com/TelegramMessenger/telegram-macos/pull/9101) · [#9065](https://github.com/TelegramMessenger/telegram-macos/pull/9065) · [#8927](https://github.com/TelegramMessenger/telegram-macos/pull/8927) · [#8410](https://github.com/TelegramMessenger/telegram-macos/pull/8410) · [#8308](https://github.com/TelegramMessenger/telegram-macos/pull/8308) · [#8226](https://github.com/TelegramMessenger/telegram-macos/pull/8226) · [#8208](https://github.com/TelegramMessenger/telegram-macos/pull/8208) · [#8181](https://github.com/TelegramMessenger/telegram-macos/pull/8181) · [#8149](https://github.com/TelegramMessenger/telegram-macos/pull/8149) · [#8063](https://github.com/TelegramMessenger/telegram-macos/pull/8063) · [#7028](https://github.com/TelegramMessenger/telegram-macos/pull/7028) · [#6985](https://github.com/TelegramMessenger/telegram-macos/pull/6985) · [#6464](https://github.com/TelegramMessenger/telegram-macos/pull/6464) · [#6066](https://github.com/TelegramMessenger/telegram-macos/pull/6066) · [#5476](https://github.com/TelegramMessenger/telegram-macos/pull/5476) · [#5290](https://github.com/TelegramMessenger/telegram-macos/pull/5290) · [#4825](https://github.com/TelegramMessenger/telegram-macos/pull/4825) · [#4804](https://github.com/TelegramMessenger/telegram-macos/pull/4804) · [#4769](https://github.com/TelegramMessenger/telegram-macos/pull/4769) · [#4715](https://github.com/TelegramMessenger/telegram-macos/pull/4715) · [#4691](https://github.com/TelegramMessenger/telegram-macos/pull/4691) · [#4604](https://github.com/TelegramMessenger/telegram-macos/pull/4604) · [#4571](https://github.com/TelegramMessenger/telegram-macos/pull/4571) · [#4115](https://github.com/TelegramMessenger/telegram-macos/pull/4115) · [#4075](https://github.com/TelegramMessenger/telegram-macos/pull/4075) · [#4047](https://github.com/TelegramMessenger/telegram-macos/pull/4047) · [#3967](https://github.com/TelegramMessenger/telegram-macos/pull/3967) · [#3946](https://github.com/TelegramMessenger/telegram-macos/pull/3946) · [#3932](https://github.com/TelegramMessenger/telegram-macos/pull/3932) · [#3812](https://github.com/TelegramMessenger/telegram-macos/pull/3812) · [#3569](https://github.com/TelegramMessenger/telegram-macos/pull/3569) |
| [Telegram · Loom](https://github.com/TelegramMessenger/Loom) | Moved 18 tests for card physics and pinned rows from Swift to Rust so they can run without the Swift test host. | [#8460](https://github.com/TelegramMessenger/Loom/pull/8460) |
| [T3 Code](https://github.com/pingdotgg/t3code) | Removed 63 extra blank lines from live command output on older servers and restored truncation warnings for colored output. Improved EPUB navigation, RTF tables, text extraction from spreadsheets, documents and notebooks, Windows previews for `go.mod` and line counts in PR diffs. | **20 PRs** · [#67102](https://github.com/pingdotgg/t3code/pull/67102) · [#66401](https://github.com/pingdotgg/t3code/pull/66401) · [#65593](https://github.com/pingdotgg/t3code/pull/65593) · [#64864](https://github.com/pingdotgg/t3code/pull/64864) · [#64354](https://github.com/pingdotgg/t3code/pull/64354) · [#64043](https://github.com/pingdotgg/t3code/pull/64043) · [#64042](https://github.com/pingdotgg/t3code/pull/64042) · [#63254](https://github.com/pingdotgg/t3code/pull/63254) · [#63253](https://github.com/pingdotgg/t3code/pull/63253) · [#62569](https://github.com/pingdotgg/t3code/pull/62569) · [#62479](https://github.com/pingdotgg/t3code/pull/62479) · [#62477](https://github.com/pingdotgg/t3code/pull/62477) · [#62332](https://github.com/pingdotgg/t3code/pull/62332) · [#62329](https://github.com/pingdotgg/t3code/pull/62329) · [#62322](https://github.com/pingdotgg/t3code/pull/62322) · [#62119](https://github.com/pingdotgg/t3code/pull/62119) · [#62118](https://github.com/pingdotgg/t3code/pull/62118) · [#61531](https://github.com/pingdotgg/t3code/pull/61531) · [#61329](https://github.com/pingdotgg/t3code/pull/61329) · [#60496](https://github.com/pingdotgg/t3code/pull/60496) |
| [Babylon.js](https://github.com/BabylonJS/Babylon.js) | Preserved refraction on new glass meshes after the original glTF container was disposed. Fixed missing post-processing effects on newly attached cameras, a render target leak and double disposal of shared effects. | **6 PRs** · [#19593](https://github.com/BabylonJS/Babylon.js/pull/19593) · [#19590](https://github.com/BabylonJS/Babylon.js/pull/19590) · [#19582](https://github.com/BabylonJS/Babylon.js/pull/19582) · [#19549](https://github.com/BabylonJS/Babylon.js/pull/19549) · [#19550](https://github.com/BabylonJS/Babylon.js/pull/19550) · [#19523](https://github.com/BabylonJS/Babylon.js/pull/19523) |
| [Microsoft · Playwright](https://github.com/microsoft/playwright) | Fixed HAR replay when a redirect includes a URL fragment such as `#section`. | [#45168](https://github.com/microsoft/playwright/pull/45168) |
| [Orca](https://github.com/stablyai/orca) | Kept UTC timestamps intact in terminal links so a click opens the right file. | [#96891](https://github.com/stablyai/orca/pull/96891) |
| [Puppeteer](https://github.com/puppeteer/puppeteer) | Fixed browser cache listings so installed builds with hyphenated IDs such as `123.0.0-beta-2` appear with their full version. | [#16081](https://github.com/puppeteer/puppeteer/pull/16081) |
| [pnpm](https://github.com/pnpm/pnpm) | Kept Windows checkouts from inheriting a parent workspace’s pnpm version when the checkout path differs in case. | [#19472](https://github.com/pnpm/pnpm/pull/19472) |
| [Glances](https://github.com/nicolargo/glances) | Fixed IPv6 connections to InfluxDB, prevented premature CSV rotation, and kept the last valid exports when writing a CSV header or encoding a JSON snapshot failed. | **4 PRs** · [#4125](https://github.com/nicolargo/glances/pull/4125) · [#4124](https://github.com/nicolargo/glances/pull/4124) · [#4111](https://github.com/nicolargo/glances/pull/4111) · [#4053](https://github.com/nicolargo/glances/pull/4053) |
| [NestJS](https://github.com/nestjs/nest) | Kept numeric error counts and other primitive values intact in JSON logs. | [#19142](https://github.com/nestjs/nest/pull/19142) |
| [ZeroClaw](https://github.com/zeroclaw-labs/zeroclaw) | Made the dashboard refresh its session list when a chat turn finishes. | [#13793](https://github.com/zeroclaw-labs/zeroclaw/pull/13793) |
| [Ultralytics · YOLO](https://github.com/ultralytics/ultralytics) | Fixed text exports so large tracking IDs stay distinct instead of rounding to the same value. | [#28077](https://github.com/ultralytics/ultralytics/pull/28077) |
| [Unstructured](https://github.com/Unstructured-IO/unstructured) | Restored bullets, footnote marks and angle quotes when document text was misread as Latin-1. | [#5109](https://github.com/Unstructured-IO/unstructured/pull/5109) |
| [Vercel · Skills](https://github.com/vercel-labs/skills) | Fixed `skills find` so moving through long results in a narrow terminal no longer leaves duplicate search prompts on screen. | [#3374](https://github.com/vercel-labs/skills/pull/3374) |
| [RAGFlow](https://github.com/infiniflow/ragflow) | Preserved external wiki links and special JSON keys, fixed EPUB handling and documentation links. | [#20687](https://github.com/infiniflow/ragflow/pull/20687) · [#20686](https://github.com/infiniflow/ragflow/pull/20686) · [#20517](https://github.com/infiniflow/ragflow/pull/20517) · [#19633](https://github.com/infiniflow/ragflow/pull/19633) |
| [Horizon](https://github.com/Thysrael/Horizon) | Kept archive search working with malformed links and Hebrew, Devanagari and Bengali text. Fixed Arabic and Hebrew digest direction and preserved zero scores when merging stories. | **5 PRs** · [#575](https://github.com/Thysrael/Horizon/pull/575) · [#574](https://github.com/Thysrael/Horizon/pull/574) · [#564](https://github.com/Thysrael/Horizon/pull/564) · [#549](https://github.com/Thysrael/Horizon/pull/549) · [#396](https://github.com/Thysrael/Horizon/pull/396) |
| [Agent Sprite Forge](https://github.com/0x0funky/agent-sprite-forge) | Fixed GIF export so sprite animations play the requested number of times. | [#85](https://github.com/0x0funky/agent-sprite-forge/pull/85) |
| [GitHub · Awesome Copilot](https://github.com/github/awesome-copilot) | Added a Protobuf and gRPC API review skill and fixed YAML generation for new skills. | [#4339](https://github.com/github/awesome-copilot/pull/4339) · [#3085](https://github.com/github/awesome-copilot/pull/3085) |
| [VoltAgent · Claude Code Skills](https://github.com/VoltAgent/claude-code-skills) | Removed duplicate entries from the community skills directory. | [#1049](https://github.com/VoltAgent/claude-code-skills/pull/1049) |
| [Composio](https://github.com/ComposioHQ/composio) | Repaired the auto-upload guide link. | [#4466](https://github.com/ComposioHQ/composio/pull/4466) |

<details>
<summary>How Telegram accepted eight PRs that GitHub shows as closed</summary>

Telegram landed [#8063](https://github.com/TelegramMessenger/telegram-macos/pull/8063#issuecomment-8195447687) directly on `loom` in [e28e8e9](https://github.com/TelegramMessenger/telegram-macos/commit/e28e8e9994ffd7cf9535fc06989e6bebef4ecdda) and [confirmed #6464 on its main branch](https://github.com/TelegramMessenger/telegram-macos/pull/6464#issuecomment-8164770516).

Six more landed through `beta` — [#4769](https://github.com/TelegramMessenger/telegram-macos/pull/4769#issuecomment-8109958722), [#4691](https://github.com/TelegramMessenger/telegram-macos/pull/4691#issuecomment-8107468412), [#4075](https://github.com/TelegramMessenger/telegram-macos/pull/4075#issuecomment-8074522602), [#4047](https://github.com/TelegramMessenger/telegram-macos/pull/4047#issuecomment-8073328212), [#3932](https://github.com/TelegramMessenger/telegram-macos/pull/3932#issuecomment-8069533252), [#3569](https://github.com/TelegramMessenger/telegram-macos/pull/3569#issuecomment-8050994832).

</details>

[All merged pull requests in other repositories ↗](https://github.com/pulls?q=is%3Apr+is%3Amerged+author%3AMnilax+-user%3AMnilax+is%3Apublic)

## Reading

[**Inkfold** for manga · **Inkbolt** for comics](https://mnim.app/) — two readers under one roof at Mnim Ink.

## 3D & games

- **[AEGIS](https://github.com/Mnilax/aegis)** — Fly through a destructible city in rocket boots. Built with Three.js and WebGL.
- **[Doom vs Thor](https://doom-vs-thor.mnimiy.com/)** — A single-player 3D mission. I’m also working on **Doomsday**.
- **[PokéTide](https://github.com/Mnilax/poketide)** — An open-source auto-battler built with vanilla JavaScript.
