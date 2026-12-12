# Mali-G720 / MediaTek validation

## Status

The GPU patch series in this repository already contains the compatibility changes shipped
with iDroid v0.6 that matter to Mali-G720-class drivers:

- `metal2vulkan/0028` guards unowned texture descriptors when the Vulkan driver has no
  `VK_EXT_robustness2::nullDescriptor`.
- `metal2vulkan/0034` makes Vulkan `logicOp` and `dualSrcBlend` optional at device admission.
  A pipeline that actually requires an unavailable operation is rejected individually.
- `metal2vulkan/0029` and `reims-vgpu/0016` cover the ARM Android non-coherent imported-memory
  path; the other Mali floor adjustments are in the existing patch series.

This is meaningful progress for Mali-G720. It does **not** prove that every Mali-G720 device
works, and it does not mean the Xiaomi 15T has been tested. The exact MediaTek Vulkan driver,
its remaining feature set, memory-import behaviour, and pipeline coverage still matter.

## What the v0.6 release establishes

iDroid v0.6 release notes explicitly name Mali-G720 and Immortalis-G925 drivers that lack
`nullDescriptor`, `logicOp`, and `dualSrcBlend`, and describe the compatibility changes
that let those missing features stop disqualifying the whole device. The release reports
hardware rendering on Mali-G615 and Mali-G925-class devices as well.

The Xiaomi 15T's Mali-G720 MC7 belongs to the relevant GPU family, but a family name alone is
not a driver test. Do not mark the device as verified until it boots with the hardware GPU
path and survives the checks below.

## Device validation checklist

Collect evidence from the actual phone, not from a different Dimensity device:

1. Record the Vulkan physical-device name, vendor/device IDs, driver name and driver version,
   Vulkan API version, and the enabled/available feature set.
2. Confirm the runtime admits the physical device. In particular, check that missing
   `nullDescriptor`, `logicOp`, or `dualSrcBlend` no longer causes whole-device rejection.
3. Confirm the host log identifies the Mali Vulkan device and that the GPU host stays alive
   through iOS boot. A CPU-rendered boot is not a pass.
4. Confirm the iOS Home Screen and Settings render through the GPU, then exercise scrolling,
   app switching, rotation, camera preview, and video/texture-heavy views.
5. Repeat after a cold app start and inspect `files/gpu-host.log` for Vulkan errors,
   device-lost events, failed imports, and pipeline refusals.
6. Record frame rate and thermal behaviour separately from correctness. A high FPS result
   cannot compensate for corrupted rendering or a host crash.

A successful result should identify the exact Xiaomi 15T firmware/build, Android kernel,
MediaTek Vulkan driver version, Vulkan device properties, and logs. Until that evidence exists,
the status is **patch-level support present; Xiaomi 15T device validation pending**.

## Relevant source

- [iDroid v0.6 release](https://github.com/tiann/iDroid/releases/tag/v0.6)
- [Mali feature-floor patch](../../gpu/patches/metal2vulkan/0034-logicOp-and-dualSrcBlend-leave-the-floor.patch)
- [Guarded null-descriptor patch](../../gpu/patches/metal2vulkan/0028-Guard-unowned-texture-descriptors-when-the-device-la.patch)
- [GPU patch overview](../../gpu/README.md)
