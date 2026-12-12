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
