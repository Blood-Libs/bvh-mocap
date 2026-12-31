# NOTICE

`bvh_mocap` (`Blood-Libs/bvh-mocap`) is an independent, clean-room pure Blood
implementation of a Biovision Hierarchy (`.bvh`) 3D skeletal motion capture
parser, zero-allocation streaming frame reader, Euler-order forward kinematics
evaluator, and canonical `.bvh` writer.

## Upstream References Studied

- **Project:** `burtonageo/bvh_anim` (crate `bvh_anim` `0.4.0`)
  - **Repository:** <https://github.com/burtonageo/bvh_anim>
  - **Published crates.io `0.4.0` commit SHA:** `33ad55f0898d9d81d5226e7e0a8276bee6be7d6a`
  - **Repository `master` HEAD commit SHA studied:** `295a50ec70f55ef1335bafe97cf75cdd95d9029e`
  - **Original Author:** George Burton (`burtonageo@gmail.com`) and contributors
  - **Original License:** MIT License (`Copyright 2019-2020 George Burton`)
- **Format Specification:** Biovision Hierarchy (`.bvh`) Motion Capture Format
  - **Reference:** University of Wisconsin-Madison CS-838 Biovision BVH specification (Jeff Lander / Meredith & Maddock)

## Scope Implemented

- **Error Diagnostics & Byte Helpers (`error.blood`):**
  - `@derive(Copy, Eq, Show)` `Span`, `Axis`, and line/offset-annotated `BvhError`
    diagnostics covering malformed hierarchies, unbalanced braces, limit guards,
    invalid offsets/channels, and motion count mismatches.
- **Fast Zero-Alloc ASCII Float Scanner & Formatter (`float_fast.blood`):**
  - Clinger exact `f64` fast path (`mantissa <= 2^53 - 1`, `|exp10| <= 22`) with
    scientific notation (`e`/`E`), overflow/NaN/Inf rejection, `parse_f64_fast`,
    `parse_f32_fast`, `parse_u64_fast`, and fixed/compact decimal formatting.
- **Skeleton & Animation Model (`types.blood`):**
  - `Vec3`, `Mat3` (3×3 rotation matrices in right-handed coordinates), `ChannelType`
    (all 6 DOFs: `Xposition`..`Zrotation`, case-insensitive parsing), `Channel`
    preserving exact `motion_index`, `BvhLimits`, `JointData`, and owned `Bvh`
    container with frame indexing, mutation (`push_frame`, `insert_frame`,
    `remove_frame`, `set_motion`, `clear_frames`), and `validate()`.
- **Zero-Allocation Streaming Reader (`stream.blood`):**
  - `BvhStream` + `FrameCursor` streaming `HIERARCHY` joints in exact pre-order
    and scalar/frame motion values with **zero heap allocations** (proven under
    `@budget(max_heap_allocs: 0)`).
  - Supports case-insensitive keywords, `\r\n`/`\n`/tabs, freeform multiline
    layouts, joint names containing spaces or colons (e.g. `mixamorig:Hips`),
    multiple `ROOT` hierarchies, `CHANNELS 0`, leaf joints with or without
    `End Site`, and `ROOT` joints with direct `End Site`.
- **Owned Parser (`parser.blood`):**
  - `parse_bytes`, `parse_str`, `parse_bytes_with_limits`, `parse_str_with_limits`,
    `parse_hierarchy`, and `Bvh.from_*` built directly over `BvhStream` + `FrameCursor`.
- **Forward Kinematics & Geometry (`kinematics.blood`):**
  - `eval_pose_world`, `eval_pose_from_values`, and `eval_rest_pose` composing
    Euler rotations in each joint's exact declared channel order (`ZYX`, `XYZ`,
    `YXZ`, `ZXY`, etc.) and propagating `End Site` world positions.
  - `compute_frame_bounds`, `compute_animation_bounds`, `bone_length`, and
    `skeleton_total_bone_length`.
- **Canonical Writer (`writer.blood`):**
  - `BvhWriter`, `WriteOptions` (`Tabs`/`Spaces`/`None`, `Lf`/`Crlf`, fixed or
    compact decimal precision), `to_bvh`, `to_bvh_with`, and `to_bvh_bytes`.

This repository contains no code copied verbatim from any upstream crate; all Blood
source files are original implementations written in Blood `v0.0.26` and licensed
under the MIT License (see `LICENSE`).
