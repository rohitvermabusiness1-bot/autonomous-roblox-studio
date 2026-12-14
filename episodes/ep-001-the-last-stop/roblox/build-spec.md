# Roblox Build Specification — EP-001

## Required sets
1. **Town road:** one-lane road, empty sidewalks, streetlights, distant town silhouettes.
2. **Bus stop:** shelter, bench, route display, puddles and rain dressing.
3. **Bus exterior:** front, doors, windows, route display and controllable lights.
4. **Bus interior:** aisle, seats, driver position, rear-view mirror prop and practical lighting.
5. **Phone insert:** close-up prop or GUI with the warning message.

## Required character rigs
- Aarav main.
- Aarav mirror double (matching outfit and proportions).
- Driver.

## Required scripted beats
- Route display changes ROUTE 9 → AARAV.
- Bus arrives and doors open.
- Interior lights switch on.
- Bus departure cue.
- Route display changes to HOME.
- Mirror double reveal.
- Doors lock.
- Phone warning appears.
- Final cut cue.

## Implementation notes
- Use deterministic scene triggers so timing can be repeated.
- Keep dialogue, camera cues and light cues in a central timeline/configuration module.
- Use a staged mirror shot if real-time reflection is unstable or visually incorrect.
- Avoid unverified third-party assets.
- Validate all Luau against the current Roblox Studio environment before calling it tested.

## Status
DESIGN SPECIFICATION ONLY. No Roblox Studio project has been executed or captured yet.
