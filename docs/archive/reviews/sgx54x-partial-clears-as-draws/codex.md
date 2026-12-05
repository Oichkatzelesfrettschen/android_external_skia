## Review of `718c8055908d`

Artifact: one-line capability change in Ganesh GL clear routing. Field: GPU-driver correctness and platform capability selection.

### Findings

1. **SERIOUS — proved: the change unintentionally affects iOS.**

   [GrGLCaps.cpp:4085](src/gpu/ganesh/gl/GrGLCaps.cpp:4085) excludes the original color workaround under `SK_BUILD_FOR_IOS`. The new partial-clear assignment at [GrGLCaps.cpp:4093](src/gpu/ganesh/gl/GrGLCaps.cpp:4093) sits outside that guard.

   [GrGLUtil.cpp:193](src/gpu/ganesh/gl/GrGLUtil.cpp:193) explicitly maps Apple A4, A5, and A6 renderers to `kPowerVR54x`.

   Consequently, default iOS behavior changes from native partial clears to drawn partial clears even though the old color workaround never applied there. This falsifies claims 2 and 3.

   The commit message repeats the false global claim in `git log -1 --format=%B`, lines 5–6: `Without the option nothing changes`.

   Move the partial assignment inside the existing `#ifndef SK_BUILD_FOR_IOS` block, preferably beside the SGX54x color assignment.

2. **SERIOUS claim defect — proved: “every scissored clear” has two source-level exceptions.**

   [GrScissorState.h:63](src/gpu/ganesh/GrScissorState.h:63) classifies a scissor equal to the backing-store bounds as disabled. Such color and stencil clears therefore bypass `performPartialClearsAsDraws()`.

   PowerVR reports the Imagination vendor, so [GrGLCaps.cpp:223](src/gpu/ganesh/gl/GrGLCaps.cpp:223) sets `fPreferFullscreenClears`. A partial `clearAtLeast()` then disables its scissor at [SurfaceFillContext.cpp:233](src/gpu/ganesh/SurfaceFillContext.cpp:233) and may reach a full native clear.

   These paths remain semantically valid because they become full-target operations, but they falsify claim 1 as written. The defensible invariant is: “Every clear whose final `GrScissorState` remains enabled uses a draw.”

   `fDisableDriverCorrectnessWorkarounds` also skips the entire workaround call at [GrGLCaps.cpp:893](src/gpu/ganesh/gl/GrGLCaps.cpp:893), so the invariant needs that qualification.

3. **SLOPPY — proved: the workaround comment overstates its measured scope.**

   [GrGLCaps.cpp:4093](src/gpu/ganesh/gl/GrGLCaps.cpp:4093) labels the evidence as measured, but generalizes it to every SGX54x driver. The retained measurement covers Android SGX540 only, as [pr-body.md:10](pr-body.md:10) records.

   The comment names the exact renderer predicate rather than using a stock product name as its reason, and it contains no provenance narration. Those rules pass. The platform scope and remaining hypothesis fail: native partial clears remain unmeasured, and iOS receives the change.

4. **SLOPPY — computed: the performance attribution exceeds the measurement.**

   [pr-body.md:13](pr-body.md:13) concludes that the gain comes from full-target clears because the performance split survives the patch. The same observation also fits a workload that issues zero partial clears or spends negligible time in them.

   A GL trace or clear-type counter is the cheapest discriminating check. Until then, “consistent with a gain from full-target clears” is supported; the causal statement is not.

5. **SLOPPY — proved: the new flag interaction lacks regression coverage.**

   The exact diff changes only `GrGLCaps.cpp`; `git diff-tree --no-commit-id --name-status -r HEAD` outputs only that file. Existing `ClearTest` coverage exercises `kYes` at [ClearTest.cpp:342](tests/ClearTest.cpp:342) and [ClearTest.cpp:411](tests/ClearTest.cpp:411), not the new `kNo` truth table. The pull-request body marks ClearTest and SkQP `not run` at [pr-body.md:14](pr-body.md:14).

   Add caps-state coverage for default, `kNo`, and disabled correctness workarounds, including the iOS build condition.

### Missing-case assessment

- **Proved:** no later override resets the partial flag. [GrCaps.cpp:137](src/gpu/ganesh/GrCaps.cpp:137) resets only color and stencil flags.
- **Proved:** ordinary partial color and stencil paths consult the combined predicate at [SurfaceFillContext.cpp:268](src/gpu/ganesh/SurfaceFillContext.cpp:268) and [SurfaceDrawContext.cpp:869](src/gpu/ganesh/SurfaceDrawContext.cpp:869). `ClearOp` combining therefore supplies no bypass.
- **Proved:** the change introduces no fallible operation, shared mutable runtime state, allocation, ownership transfer, or cleanup duty. Error, concurrency, ownership, and cleanup paths add no defect.

### Conjecture

**Hypothesis:** the same broad renderer classification may unnecessarily disable mipmaps on Apple A4–A6. [GrGLUtil.cpp:193](src/gpu/ganesh/gl/GrGLUtil.cpp:193) maps those devices to `kPowerVR54x`, while [GrGLCaps.cpp:4037](src/gpu/ganesh/gl/GrGLCaps.cpp:4037) disables mipmaps outside an iOS guard. Retained iOS evidence showing broken SGX54x mipmapping falsifies the defect hypothesis. The cheapest test is the existing mipmap rendering test on one A5 or A6 GL device with the capability forced on in an instrumented build.

### Verdict

The partial-clear routing is sound for non-iOS SGX54x contexts with correctness workarounds enabled and a final enabled scissor. The unguarded iOS behavior change blocks acceptance. `git show --check --oneline HEAD` passes, and the worktree remains clean. Builds, unit tests, and device checks were not run under the review boundary.