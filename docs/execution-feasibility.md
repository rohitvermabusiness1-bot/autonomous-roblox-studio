# Remote Roblox Studio Execution Feasibility

**Assessment date:** 2026-12-14  
**Decision:** No cloud Windows provider approved or deployed.

## Roblox Studio requirement

Roblox's official setup documentation lists Roblox Studio as a free desktop application for Windows and Mac. Current documented minimums include Windows 10 or macOS 10.14, with 3 GB RAM minimum and 8 GB recommended. Roblox's support documentation says Linux is not supported for the Roblox client; Studio's official setup page lists Windows and Mac only.

Sources:
- Roblox Creator Hub — Studio setup: https://create.roblox.com/docs/studio/setup
- Roblox Support — Computer Hardware & Operating System Requirements: https://en.help.roblox.com/hc/en-us/articles/203312800-Computer-Hardware-Operating-System-Requirements

## Cloud option reviewed: Microsoft Azure Windows VM

Azure currently advertises 750 hours/month of certain burstable Windows VM sizes free for 12 months. This is a time-limited free-account benefit, not a permanent always-free Windows desktop. Azure also notes that standard egress charges can apply and recommends managed disks, which may add cost depending on configuration.

Source:
- Microsoft Azure — Windows VM pricing: https://azure.microsoft.com/en-us/pricing/details/virtual-machines/windows/

## Decision under the owner's ₹0 rule

Do not provision this VM. A 12-month promotional allowance is not an acceptable permanent-free foundation, and ancillary resources or usage can incur charges. No payment method, subscription, VM, storage, IP, or other cloud resource should be created without explicit owner approval.

## Current execution status

- Story and pre-production artifacts can be created in this repository.
- Roblox Studio build and capture remain blocked pending a genuinely free, suitable remote Windows environment.
- Do not substitute a Linux container, browser-only automation, or the owner's laptop and claim it is Roblox Studio execution.
- Reassess only if a provider offers a persistent Windows desktop with clear zero-cost terms and no automatic paid overage.

## Next viable work while blocked

Continue developing deterministic Luau scripts, scene specifications, reusable camera cue data, and episode packages in source control. These are preparation artifacts, not evidence that Roblox Studio has executed them.
