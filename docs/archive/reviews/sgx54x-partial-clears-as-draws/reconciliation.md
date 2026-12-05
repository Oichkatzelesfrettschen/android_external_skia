# Reconciliation: android_external_skia #2, round 1

Head under review: 718c8055908d. Reviewer: codex (gpt-daybreak-blue-latest, high); same reviewer as the companion android_frameworks_base #36 by owner choice. Fix commit: 98d83a7be446.

| # | Finding | Disposition | Evidence |
|---|---|---|---|
| 1 | The partial flag sat outside the SK_BUILD_FOR_IOS guard; Apple A4-A6 map to kPowerVR54x (serious) | Fixed in 98d83a7: moved inside the same guard as the color workaround | diff; job 766 builds |
| 2 | "Every scissored clear draws" has exceptions: a target-sized scissor counts as disabled, fPreferFullscreenClears widens clearAtLeast, disabled workarounds skip the block | Fixed in the PR body: the invariant names clears whose final scissor stays enabled, with those qualifications | GrScissorState.h:63, GrGLCaps.cpp:223 |
| 3 | Comment generalizes the measurement to every SGX54x driver | Fixed in 98d83a7: scope stated (Android SGX540, full-target clears; scissored native clears untested) | diff |
| 4 | Gain attribution exceeds the measurement | Fixed in the PR body: "consistent with", per-clear-type count not taken | |
| 5 | No caps-state regression test | Boundary: ClearTest and SkQP not run on this tree; marked not run | |
| 6 | Apple A4-A6 mipmap conjecture | Boundary: upstream topic, hypothesis | |
| 7 | The 718c805 body says "without the option nothing changes", false for iOS at that commit | Boundary: the commit is pushed; 98d83a7 makes it true | git log |

Device measurements ran at 718c805; 98d83a7 differs only inside SK_BUILD_FOR_IOS and was built (job 766), not run on the device. Advisor: dispositions accepted.
