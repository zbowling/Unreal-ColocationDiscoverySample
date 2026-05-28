# Agent Instructions — Colocation Discovery Sample (Unreal)

An Unreal Engine sample for Meta Quest demonstrating the Colocation Discovery API (advertise/discover sessions over local proximity) together with the Group Anchor Sharing API, which replaces the older user-based shared spatial anchor flow.

## Source-of-truth files (read these first, do not duplicate their contents in this file)

For setup, build steps, engine version, and project layout, read:

- `README.md` — sample overview and two install workflows (prebuilt UE + MetaXR plugin vs Meta fork)
- `ColocationDiscovery.uproject` — Unreal engine association, enabled plugins, target platforms
- `Config/` — UE config files
- `Content/ColocationDiscovery/Blueprints/Components/BP_SessionManager` — Colocation Discovery host/discover Blueprints (primary API surface)
- `Content/ColocationDiscovery/Blueprints/Components/BP_SpatialAnchorManagerComponent` — Group Sharing Blueprints
- `Source/` — C++ module source
- `LICENSE` — license terms

## Quest / Horizon-specific notes

- Group Anchor Sharing REPLACES the older per-user shared spatial anchor flow used in older `SharedSpatialAnchors` samples. Do not mix the two APIs in new code unless explicitly required, and do not blindly port snippets between the two sample repos.
- Blueprints are the primary surface for this sample — most API usage lives in the two `BP_*` components, not in C++. Agents asked to "find the API call" should grep Blueprint asset references, not just `Source/`.
- Exercising this sample meaningfully requires two physical Quest headsets in the same room; a single-device "does it launch" check will not validate the discovery half of the flow.
- This repo does not ship a `.gitattributes` LFS config at the root despite the README recommending `git lfs install`. Treat the README as authoritative if you encounter missing binary assets.

## Meta Quest tooling

This repository is part of the Meta Quest / Horizon OS ecosystem (a sample, library, template, or related project — the bespoke intro above describes which). Use that intro and the source-of-truth files it references for project-specific decisions; don't restate or invent facts from memory.

When the user asks anything about Quest device behavior, build / deploy / debug / capture flows, on-device performance, or Horizon OS APIs, reach for these tools instead of generic Unreal answers:

- **`hzdb`** — Quest-aware ADB wrapper (device list, install / launch / stop, logs, screenshots, Perfetto traces, on-device docs search). Already wired up as an MCP server via `.mcp.json`, `.vscode/mcp.json`, and `.cursor/mcp.json`. Also runnable directly: `npx -y @meta-quest/hzdb <subcommand>`.
- **Meta Quest Agentic Tools** — the full skill set, including Unreal-specific skills: [github.com/meta-quest/agentic-tools](https://github.com/meta-quest/agentic-tools). Install per your client (Claude Code: `/plugin install meta-vr@meta-quest`; Gemini CLI: `gemini extensions install https://github.com/meta-quest/agentic-tools`; Cursor / VS Code: install the **Meta Horizon** extension from the Marketplace).

A few behavior expectations:

- **Read this repo's files first.** Before answering anything project-specific, read `README.md` and whichever source-of-truth files the intro above points at. Don't restate their contents in chat — quote or link instead.
- **Use `hzdb` for device-side work.** Anything that touches an attached Quest (install, launch, logs, screenshot, capture, manifest inspection) goes through `hzdb`, not raw `adb`.
- **Check live Horizon OS docs before answering API questions.** `hzdb docs search "..."` queries the live docs; training data on Horizon OS APIs goes stale fast.
- **Don't fabricate SDK / engine versions.** If a version isn't visible in this repo's files, say so rather than guessing.
