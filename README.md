# AUTONOMOUS — Roblox Cinematic Story System

A cloud-first production system for original 1–3 minute Roblox cinematic story episodes.

## Mission

Turn a short creative direction into a complete episode package: story, screenplay, Roblox scene plan, scripts, dialogue, sound plan, edit plan, thumbnail, metadata, quality checks, and a performance-learning loop.

## Non-negotiable operating rules

- **Budget: ₹0/month.** Use free tools and free tiers only.
- No paid plans, credits, hosting, assets, advertising, or purchases without explicit owner approval.
- Keep this repository private.
- Do not request or store passwords, one-time codes, recovery codes, cookies, or API secrets in source files.
- Publishing requires owner approval.
- Never claim a scene was built, footage recorded, a video rendered, or a report sent unless the relevant action was actually completed and verified.
- Prefer cloud execution. The owner's laptop is not part of the production pipeline.

## Current verified status

- GitHub account and private repository access are connected.
- This repository is the project source of truth.
- No production runtime, cloud Windows machine, Roblox Studio automation, video renderer, or scheduled reporting service has been deployed yet.

## Target architecture

1. **Director / ChatGPT:** accepts creative commands, plans work, reviews outputs, and reports verified status.
2. **Story development:** premise, episode outline, screenplay, dialogue, continuity and cliffhangers.
3. **Roblox production:** generate Studio-ready Luau scripts, scene specifications, asset manifests, camera plans and animation requirements.
4. **Execution environment:** a supported remote Windows environment capable of running Roblox Studio. This is a gating dependency; do not substitute a Linux server or browser-only session and call it Studio automation.
5. **Post-production:** voice, sound design, editing, captions, thumbnail and export.
6. **Distribution:** prepare platform metadata; publish only after owner approval.
7. **Analytics:** collect available performance data and feed lessons into future episodes.
8. **Operations:** task state, logs, failures, cost checks and reports.

## Build strategy

Build in verified stages. First create reusable creative and technical production artifacts. Then test whether a genuinely free, persistent remote Windows execution option exists. If it does not, stop at the last working stage rather than silently introducing costs or local-device requirements.

## Episode format

- Genre: Roblox cinematic story episodes set in an original town.
- Runtime target: 1–3 minutes.
- Structure: immediate hook, escalating conflict, reveal or reversal, memorable ending/cliffhanger.
- Visual style: cinematic camera language, intentional blocking, expressive character animation, purposeful sound design.
- Continuity: recurring characters, locations, rules and consequences.

## Repository map

- `docs/architecture.md` — system design and constraints.
- `docs/roadmap.md` — staged implementation plan and blockers.
- `templates/episode-brief.md` — reusable episode input brief.
- `templates/production-checklist.md` — quality and delivery checklist.
- `episodes/README.md` — episode workspace conventions.
- `ops/README.md` — operational status and reporting conventions.

## Definition of done

An episode is complete only when its final video has been rendered and checked, its metadata and thumbnail are prepared, the owner has approved publication, and the actual publication status is verified.
