# `bvh_mocap` — Pure Blood Biovision Hierarchy (`.bvh`) 3D Motion Capture Codec

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/bvh-mocap/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/bvh-mocap/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-mit.svg" alt="MIT"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/bvh-mocap@v0.1.0 --name bvh_mocap`
> **Docs & Benchmarks:** [blood-libs.github.io/bvh-mocap/](https://blood-libs.github.io/bvh-mocap/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Geospatial, Geometry & 3D

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 0.495 ms | 1.197 ms | **Blood 2.42× faster** |
| WASM32 `Oz` gz | 5.8 KiB | 49.8 KiB | -88% |
| Native ELF / RSS | 157.6 KiB / 1892 KiB | 357.7 KiB / 2500 KiB | -56% ELF |
| LLVM Tests | 28/28 passed (0.63s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

Clean-room pure **Blood `v0.0.26`** codec for the **Biovision Hierarchy (`.bvh`)**
3D skeletal motion capture format — combining behavioral parity with
[`burtonageo/bvh_anim`](https://github.com/burtonageo/bvh_anim) (`0.4.0`), a
**zero-allocation streaming hierarchy & frame reader**, a fast ASCII float scanner,
exact Euler-order **forward kinematics**, and a canonical `.bvh` writer.

## Capabilities & Scope

- **Full `HIERARCHY` Parser (`stream.blood`, `parser.blood`):**
  - Case-insensitive keywords (`HIERARCHY`, `ROOT`, `JOINT`, `End Site`, `OFFSET`,
    `CHANNELS`, `MOTION`, `Frames:`, `Frame Time:`), Unix `\n` and Windows `\r\n`,
    tabs/multiple spaces, and freeform multiline formatting.
  - Joint names with spaces (`Left Upper Arm`) or namespaces (`mixamorig:Hips`),
    multiple `ROOT` skeletons in one file, `CHANNELS 0`, leaf joints with or without
    `End Site`, and `ROOT` joints with direct `End Site` (without clobbering root `OFFSET`).
  - All 6 channel types (`Xposition`, `Yposition`, `Zposition`, `Xrotation`,
    `Yrotation`, `Zrotation`) in arbitrary Euler order (`ZYX`, `XYZ`, `YXZ`, `ZXY`, ...)
    preserving exact flat `motion_index`.
  - Anti-DoS `BvhLimits` (`max_depth`, `max_joints`, `max_channels`, `max_frames`,
    `max_motion_values`).
- **Zero-Allocation Streaming Reader (`BvhStream` + `FrameCursor`):**
  - Streams `JointSpan` records in pre-order and `MOTION` scalar/frame values directly
    over borrowed `[u8]` slices with **zero heap allocations** (proven under
    `@budget(max_heap_allocs: 0)`).
  - Backed by `float_fast.blood` (Clinger exact `f64` fast path with scientific
    notation `e`/`E` and finite bounds checks).
- **Forward Kinematics & Skeleton Utilities (`kinematics.blood`):**
  - `eval_pose_world`, `eval_pose_from_values`, `eval_rest_pose`: computes 3D world
    positions `(x, y, z)`, orthonormal 3×3 `Mat3` rotations composing each joint's
    declared Euler channel order, and `End Site` world coordinates.
  - `compute_frame_bounds`, `compute_animation_bounds`, `bone_length`,
    `skeleton_total_bone_length`, `duration()`, `fps()`, and `validate()`.
- **Canonical Writer (`writer.blood`):**
  - `BvhWriter`, `WriteOptions`, `to_bvh`, `to_bvh_with`, `to_bvh_bytes` with
    configurable `IndentStyle` (`Tabs`, `Spaces`, `None`), `LineEnding` (`Lf`, `Crlf`),
    and per-section decimal precision (`offset_decimals`, `frame_time_decimals`,
    `motion_decimals`).

## Installation

Add `bvh_mocap` to your `package.blood`:

```blood
Package {
    name: "my_mocap_app"
    src: "."
    deps: [
        Dep { name: "bvh_mocap", git: "https://github.com/Blood-Libs/bvh-mocap", tag: "v0.1.0", caps: [] }
    ]
    caps: []
}
```

## Quick Start

### Parsing & Evaluating Forward Kinematics

```blood
let bvh: bvh_mocap.Bvh = bvh_mocap.parse_str(src)?
bvh.validate()?

let pose: bvh_mocap.SkeletonPose = bvh_mocap.eval_pose_world(bvh, 0u64)?
let bounds: bvh_mocap.BoundingBox = bvh_mocap.compute_animation_bounds(bvh)?
let roundtrip: str = bvh.to_bvh()?
```

### Zero-Allocation Streaming (`@budget(max_heap_allocs: 0)`)

```blood
let stream: bvh_mocap.BvhStream = bvh_mocap.BvhStream.new(raw)
loop {
    let .Some(joint) = stream.next_joint(raw)? else { break }
    let name_bytes: [u8] = joint.name_bytes(raw)
    let _ = (name_bytes.len(), joint.offset, joint.channel_count)
}

let hdr: bvh_mocap.MotionHeader = stream.read_motion_header(raw)?
let cursor: bvh_mocap.FrameCursor = bvh_mocap.FrameCursor.from_header(hdr)
loop {
    let .Some(val) = cursor.next_value(raw)? else { break }
    let _ = val
}
```

### Custom Canonical Writing

```blood
let opts: bvh_mocap.WriteOptions = bvh_mocap.WriteOptions.default()
    .with_indent(.Spaces { count: 4u8 })
    .with_line_ending(.Lf)
    .with_offset_decimals(.Some(4u8))
    .with_motion_decimals(.Some(3u8))
let text: str = bvh_mocap.to_bvh_with(bvh, opts)?
```

## Coverage & Parity Matrix vs `bvh_anim 0.4.0`

| Area | Feature | Status | Notes |
|---|---|---|---|
| Hierarchy | `HIERARCHY`, `ROOT`, `JOINT`, `End Site`, `OFFSET`, `CHANNELS` | Complete | Case-insensitive, multiline-safe, multiple `ROOT`s, spaces/colons in joint names |
| Channels | All 6 DOFs (`X/Y/Zposition`, `X/Y/Zrotation`) + `motion_index` | Complete | Arbitrary Euler order preserved per joint; supports `CHANNELS 0` |
| Motion | `MOTION`, `Frames:`, `Frame Time:`, flat motion matrix | Complete | `f64` precision + `parse_f32_fast` helper; exact count verification |
| Streaming | Zero-alloc `BvhStream` + `FrameCursor` (`next_value`, `read_frame_into`) | Complete | Proven `@budget(max_heap_allocs: 0)` (extends beyond `bvh_anim`) |
| Frame Editing | `get_motion`, `set_motion`, `push_frame`, `insert_frame`, `remove_frame`, `clear_frames` | Complete | Bounds-checked with structured `BvhError` |
| Forward Kinematics | `eval_pose_world`, `eval_rest_pose`, `Mat3` Euler chains, `BoundingBox`, bone lengths | Complete | Extends beyond `bvh_anim` with exact channel-order FK |
| Writer | `BvhWriter`, `WriteOptions`, `to_bvh`, `to_bvh_with`, `to_bvh_bytes` | Complete | Supports multi-root & leaves without `End Site` cleanly |
| Safety | `BvhLimits` (`max_depth`, `max_joints`, `max_channels`, `max_frames`, `max_motion_values`) | Complete | 0 `unsafe`, 0 panics/traps on adversarial inputs |
| Binary/C FFI | `bvh_anim` optional `ffi`/`cbindgen` C API & `bvh!` Rust proc/decl macro | Not applicable | Pure Blood library (`caps: []`, freestanding WASM32) |

## Known Limitations

- `BvhStream` enforces a maximum hierarchy depth of `MAX_STREAM_DEPTH = 64` and at most `MAX_JOINT_CHANNELS = 9` channels per single joint (covering all standard 6-DOF BVH skeletons with headroom).
- Scale channels (`Xscale`/`Yscale`/`Zscale`, non-standard vendor extensions outside the Biovision BVH spec) are not currently part of `ChannelType`.

## Verification

```bash
blood check
blood lint
blood test --engine vm
blood test --engine native
```

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.1.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against `bvh_anim` 0.4.0 using identical fixtures, identical FNV-1a 64-bit output checksums (`15918707525499683580`), ABBA interleaving, and `5×` liveness gates. Full harness and all 228 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** 223-bvh-mocap Benchmark Workload (Biovision Hierarchy `.bvh` 3D Motion Capture Parsing)

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 0.495 ms/call | 1.197 ms/call | **Blood 2.42× faster** |
| **Native Peak RSS** (`/usr/bin/time -v`) | 1892 KiB | 2500 KiB | -24% |
| **Native ELF binary** (stripped release) | 157.6 KiB | 357.7 KiB | -56% |
| **Release build time** (cold) | 1.7s | 7.1s | 4.2× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 0.998 ms/call | 1.641 ms/call | **Blood 1.64× faster** |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 19.2 KiB / **7.0 KiB** | 139.1 KiB / 57.6 KiB | -88% gzip |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 11.7 KiB / **5.8 KiB** | 100.2 KiB / 49.8 KiB | -88% gzip |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=28 executed=28 passed=28 failed=0 skipped=0 refused=0` (0.63s) | — | 0 failed, 0 refused |

> **Honest note:** **Blood is 2.42× faster natively** (`0.495 ms` vs `1.197 ms`) and **Blood is 1.64× faster in WASM32** (-88% `Oz` gz), with `0 unsafe`, `caps: []`, -56% native ELF, and -24% Peak RSS.
<!-- blood-libs:benchmarks:end -->

<!-- blood-libs:sponsor:start -->
## Sponsor

<p align="center">
  <a href="https://nerdofertas.com/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg">
      <img alt="Maintained and sponsored by Nerd Ofertas (nerdofertas.com)" src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg" width="100%">
    </picture>
  </a>
</p>

Maintained and sponsored by [Nerd Ofertas](https://nerdofertas.com/).
<!-- blood-libs:sponsor:end -->

## License

MIT — see [`LICENSE`](LICENSE) and [`NOTICE.md`](NOTICE.md).
