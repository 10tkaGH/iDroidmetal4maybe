# Andarium / Metal 4 compatibility

**Status: not implemented.** The current GPU path must not advertise Metal 4 yet. This note records the verified gap and the implementation order; it does not claim that Andarium runs.

## What Andarium actually checks

Andarium's host checks the default Metal device with:

> MTLCreateSystemDefaultDevice()?.supportsFamily(.metal4) ?? false

The check is in [Andarium's AppEntry.swift](https://github.com/imxieyi/Kernarium/blob/66be6aed2249be376ee43760ae4b54e72cc95b9e/Andarium/Andarium/Live/AppEntry.swift). If the guest iOS device returned by iDroid says **false**, Andarium's Home screen refuses to start the guest.

Returning **true** is not enough. Andarium's graphics path uses the Metal 4 programming model. A device that claims the family but returns **nil** for its Metal 4 objects will pass the first check and then fail when the application creates or uses them.

## Verified gaps in the pinned sources

The current gpu/sources.lock pins:

- reims-vgpu at abc5591f05303feed659d4236edfdef15c03aec7
- metal2vulkan at ea3ae5c095719234b213ec521b67e16b5dffc6d5

In the pinned reims-vgpu guest bundle, the file guest/bundle/src/RgfxMetalDevice+Unsupported.mm explicitly refuses the Metal 4 device entry points, including newMTL4CommandQueue, newCommandBuffer, newCommandAllocator, newCompilerWithDescriptor:error:, newArgumentTableWithDescriptor: and newArchiveWithURL:error:. These methods are deliberate unsupported responses, not missing capability bits.

The pinned metal2vulkan docs/METAL-COVERAGE.md marks **369 items** in “Metal 4's command model” as missing. Its examples include MTL4 command queues and buffers, command allocators, argument tables and the compiler. The translator therefore cannot currently carry the full Metal 4 command model to Vulkan.

Sources:
- [Pinned reims-vgpu unsupported Metal 4 entry points](https://github.com/steelbrain/reims-vgpu/blob/abc5591f05303feed659d4236edfdef15c03aec7/guest/bundle/src/RgfxMetalDevice+Unsupported.mm)
- [Pinned metal2vulkan API coverage](https://github.com/steelbrain/metal2vulkan/blob/ea3ae5c095719234b213ec521b67e16b5dffc6d5/docs/METAL-COVERAGE.md)
- [The source pins used by this repository](../../gpu/sources.lock)

## Implementation order

1. **Audit Andarium's real call surface.** Trace the Metal 4 calls made by its Vulkan/Metal rendering stack (including KosmicKrisp), identify the first calls after the family check, and record the minimum end-to-end subset. Do not infer the required API from the family check alone.
2. **Implement the guest Metal objects.** Add the required MTL4 queue, command buffer, allocator, compiler/pipeline and argument-table objects to reims-vgpu. Preserve Metal's ordering, resource lifetime, synchronization, error and completion semantics; do not return dummy objects.
3. **Carry the commands to the host.** Extend the guest/ikernel/GPU-host protocol and implement the corresponding Vulkan operations in metal2vulkan. Reuse existing wire operations only where their semantics are demonstrably equivalent; otherwise version the protocol and test both ends.
4. **Report capabilities truthfully.** Derive each advertised capability from the implemented path and the active Vulkan device. Do not set the Metal 4 family bit just to bypass Andarium's launch check. A Vulkan device's marketing name or API version alone does not prove the needed features.
5. **Add layered tests.** Cover object creation and refusal paths, command recording/submission, compute and render work, resource binding, fences/completion, surface presentation, device loss and cleanup. Add a guest-side Metal 4 smoke app before attempting a full Andarium boot.
6. **Validate on the target GPU.** Run the GPU capability probe and the Metal 4 smoke suite on the Mali-G720 MC7 device, then boot Andarium and verify that its Android guest renders through the hardware path. A successful launch or a supportsFamily result alone is not acceptance.

## Definition of done

Metal 4 is considered supported only when the guest reports the family based on a working implementation, the required Metal 4 smoke tests pass on the target Vulkan driver, and Andarium can boot its Android guest and render without relying on an accidental CPU fallback. Until then, keep the Metal 4 family unsupported and describe Andarium compatibility as work in progress.

## Audit findings for the first working slice

The Andarium/Kernarium source snapshot also documents the rendering path as guest Mesa → Virgl/Venus → Mesa Zink → KosmicKrisp → Metal. KosmicKrisp is the Vulkan-to-Metal backend; in this project, its Metal calls land on the guest `RgfxMetalDevice`, whose current implementation must translate them to the Android Vulkan device (MediaTek Mali-G720 MC7).

The source audit found concrete Metal 4 use beyond the family check:

- Andarium's host gate is `drawsGuestGraphics()` in `Andarium/Andarium/Live/AppEntry.swift`; on a physical device it returns the result of `supportsFamily(.metal4)`.
- Kernarium's GPU tests create `MTL4CommandAllocator` and `MTL4CommandBuffer`, call `beginCommandBufferWithAllocator:`, obtain compute encoders, encode buffer copies, and end the command buffer.
- Maintained KosmicKrisp patches create `MTL4CommandQueue` with a descriptor and feedback queue. They also depend on queue submission/completion behavior, command-allocator storage lifetime and reset, and Metal shared-event signaling.
- Other maintained KosmicKrisp patches exercise `MTL4ArgumentTable` and the Metal 4 compiler/pipeline path. These are not optional if the corresponding Zink/KosmicKrisp paths are reached.

Useful upstream evidence (the Andarium/Kernarium snapshot audited here):
- [Andarium's Metal 4 launch gate](https://github.com/imxieyi/Kernarium/blob/66be6aed2249be376ee43760ae4b54e72cc95b9e/Andarium/Andarium/Live/AppEntry.swift)
- [KosmicKrisp command-storage tests](https://github.com/imxieyi/Kernarium/blob/66be6aed2249be376ee43760ae4b54e72cc95b9e/tests/unit/gpu/kosmickrisp_command_storage_tests.mm)
- [KosmicKrisp command-queue and completion patch](https://github.com/imxieyi/Kernarium/blob/66be6aed2249be376ee43760ae4b54e72cc95b9e/dependencies/patches/mesa/kosmickrisp-retire-and-recycle-one-time-command-storage-on-completio.patch)
- [KosmicKrisp Metal argument-table use](https://github.com/imxieyi/Kernarium/blob/66be6aed2249be376ee43760ae4b54e72cc95b9e/dependencies/patches/mesa/kosmickrisp-initialize-Metal-descriptors-only-once.patch)
- [Kernarium graphics architecture](https://github.com/imxieyi/Kernarium/blob/66be6aed2249be376ee43760ae4b54e72cc95b9e/docs/graphics.md)

This is a verified starting surface, not a claim that every call made by every Andarium workload has been enumerated: KosmicKrisp and Mesa are dependency sources, and their complete runtime call graph still needs tracing against the exact dependency revisions Andarium ships.

### First implementation milestone

Do not start by flipping the Metal 4 family bit. The first vertical slice should be:

1. Add guest-side Metal 4 queue, command-buffer and allocator wrappers with real ownership and error behavior.
2. Reuse the existing command-stream machinery only for operations whose ordering and lifetime semantics match; otherwise add versioned wire messages and host handlers.
3. Implement command submission and completion on the Android Vulkan host, including allocator reset/reuse only after GPU completion.
4. Add a small guest test that creates a queue, allocator and command buffer, records a compute copy, submits it, waits for completion and verifies the copied bytes.
5. Add the Metal 4 compiler and argument-table path required by KosmicKrisp, then run the real Zink/KosmicKrisp initialization sequence.

The target acceptance device is the MediaTek Mali-G720 MC7 in the Xiaomi Mi 15T. Adreno results do not count as target validation. The current repo has not yet implemented this slice, built it, or run it on that device.


## Work started on `ci/metal4-detached-encoder-check`

The current branch has three incremental changes in the pinned `reims-vgpu` patch series:

- **0024 — detached command streams:** adds an `RgfxEncoder` that can record before a queue is selected, then bind to queue and command-buffer IDs at submission.
- **0025 — regression test:** checks that detached streams cannot publish before binding, bind only once, preserve the assigned IDs, and reject segment encoders.
- **0026 — allocator storage:** adds the `Rgfx4CommandAllocator` object and device factories. It owns detached encoder streams, reports their allocation size, and releases them on `reset()`. A unit test covers allocation accounting and reset.

The GPU patch workflow has confirmed that all 26 patches apply and read back as saved, and the toolchain check passes. The per-commit compile job is still running. A separate macOS workflow is queued to compile and run the guest serialiser and command-object tests; the Objective-C++ implementation is not yet verified by that build.

This is still only the allocator/storage layer. The branch does **not** yet implement the Metal 4 command-buffer and command-queue objects, the Metal 4 compute/render encoder surface, host Vulkan submission/completion for those objects, or truthful Metal 4 capability reporting. No installable APK or successful Andarium boot has been produced.

Keep `.metal4` unsupported until the full command-buffer/queue path and the Android Vulkan host implementation pass end-to-end tests on the MediaTek Mali-G720 MC7.
