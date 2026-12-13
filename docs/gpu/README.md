# GPU Documentation

Engineering notes, root-cause investigations, and driver workaround references for iDroid's
hardware rendering stack (`reims-vgpu`, `metal2vulkan`, `gpu-host`, and Android Vulkan
drivers). For build instructions, architecture overview, and test commands, see
[gpu/README.md](../../gpu/README.md).

## Documents

- [Andarium / Metal 4 compatibility](andarium-metal4.md) — verified gaps in the pinned guest
  Metal driver and Metal-to-Vulkan translator, implementation order, capability rules and
  end-to-end acceptance criteria. This is a status/engineering plan, not a support claim.
- [Mali-G720 / MediaTek validation](mali-g720.md) — what the v0.6 GPU patches now cover, what
  remains unverified on the Xiaomi 15T's Mali-G720 MC7, and the device-side acceptance checklist.
- [In-place attachment reads (`[[color(n)]]`) on Adreno](in-place-attachment-reads.md) —
  root-cause analysis of the App Library / Today View speckle on Adreno 840 (four stacked
  causes, including the Qualcomm FlexRender single-subpass bug), the four-part fix in
  `gpu/patches/metal2vulkan`, ruled-out alternatives (such as
  `VK_KHR_dynamic_rendering_local_read`), compatibility invariants, and performance notes.
- [The Adreno 740 through Mesa's Turnip](adreno-740-turnip.md) — why Qualcomm's driver for the
  Snapdragon 8 Gen 2 is below metal2vulkan's floor, how `gpu-host --driver` loads Turnip through
  libadrenotools, the optional calibrated timestamps, and the `TP_UBWC_FLAG_HINT` mismatch behind
  diamond-shaped black dots.
- [Stretched Photos thumbnails on the Adreno 750](adreno-narrow-unsigned-to-float.md) — the
  Qualcomm compiler fold of `float(narrow load) >= c` behind the Photos grid's lost aspect fill
  (#915), its probe, and why metal2vulkan converts a narrow unsigned integer as signed.
- [Frame rate on PowerVR C-Series (Pixel 11 Pro, Tensor G6)](powervr.md) — measuring without
  root, `gpu-host`'s performance hint session (83–93 frames a second on a Home Screen drag
  without it, 100–109 with it), the fewer bytes synced and copied in per frame (announced
  host writes), and the D-Series on the Pixel 10 Pro (101–109 on the same drags).
