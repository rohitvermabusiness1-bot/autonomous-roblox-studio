# System Architecture

## Design principle

Separate creative planning from production execution. Every stage emits explicit artifacts and a status record. A plan is not an execution result.

## Pipeline

`COMMAND → STORY → PRE-PRODUCTION → ROBLOX BUILD → CAPTURE → POST-PRODUCTION → QA → OWNER APPROVAL → PUBLISH → ANALYTICS`

### 1. Command intake
- Accept a natural-language episode direction.
- Convert it into a task with an ID, requested outcome, constraints and acceptance criteria.
- Preserve the global ₹0 budget and cloud-first requirement.

### 2. Story package
Outputs:
- Logline and hook.
- Beat sheet and timed screenplay.
- Character and location continuity notes.
- Dialogue and voice direction.
- Ending / next-episode hook.

### 3. Roblox pre-production
Outputs:
- Scene-by-scene shot list.
- Environment and prop requirements.
- Character blocking and animation notes.
- Camera movement, lens/framing and timing notes.
- Luau scripts and a reproducible project layout.
- Asset manifest with licensing and cost status.

### 4. Roblox execution
Requires a real supported remote Windows environment running Roblox Studio. Before adopting any provider, verify:
- A usable free tier exists and is not merely a short trial.
- Persistent storage and session limits.
- Roblox Studio compatibility.
- Automation method and terms.
- No automatic upgrade, paid overage or hidden charge risk.

If these checks fail, mark execution BLOCKED. Do not use the owner's laptop as a fallback.

### 5. Capture and post-production
Capture must produce actual source footage and an audio track. Post-production must record the editor/renderer used, settings, output path and QA result. Do not mark complete based on a storyboard or script.

### 6. Quality assurance
Check:
- Story clarity and pacing.
- Audio intelligibility and sync.
- Visual continuity and framing.
- Captions and spelling.
- Runtime, aspect ratio and resolution.
- Rights and permitted use of assets/music.
- Final render playback.

### 7. Distribution
Prepare titles, descriptions, thumbnails and platform-specific versions. Publishing remains approval-gated. Record the platform URL and timestamp only after confirmation.

### 8. Analytics loop
Store dated snapshots of views, impressions, click-through rate, average view duration, retention and comments where available. Separate measured facts from hypotheses.

## Security and secrets
- Never commit tokens, passwords, cookies, private keys or recovery codes.
- Use scoped OAuth/app permissions where supported.
- Keep credentials in a secure provider secret store, never in repository files.
- Use least privilege and revoke access when no longer needed.

## Cost control
Every proposed dependency must be classified as FREE, PAID, TRIAL, or UNKNOWN. Only FREE is eligible for deployment under the current authorization. Stop and request approval before any cost-bearing action.
