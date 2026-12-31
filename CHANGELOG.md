# Changelog

All notable changes to `bvh_mocap` (`Blood-Libs/bvh-mocap`) will be documented in this file.

## [0.1.0] - 2026-12-31

### Added
- **Spans, Axes & Diagnostics (`error.blood`):**
  - `@derive(Copy, Eq, Show)` `Span`, `Axis`, and line/offset-annotated `BvhError`
    covering hierarchy, braces, limits, offsets, channels, motion matrix counts,
    and bounds errors.
- **Fast ASCII Float Scanner & Formatter (`float_fast.blood`):**
  - Zero-allocation `scan_f64_at`, `parse_f64_fast`, `parse_f32_fast`, and
    `parse_u64_fast` implementing Clinger's exact `f64` fast path with scientific
    notation (`e`/`E`) and finite-value validation.
  - Deterministic `push_f64_formatted` supporting fixed and compact decimal output.
- **Core Model (`types.blood`):**
  - `Vec3`, `Mat3` (3×3 right-handed rotation matrices), `ChannelType` (all 6 BVH
    DOFs), `Channel`, `BvhLimits`, `JointData`, and owned `Bvh` container with
    navigation (`root_joint`, `root_indices`, `find_joint`, `children_of`), frame
    editing (`get_motion`, `set_motion`, `push_frame`, `insert_frame`,
    `remove_frame`, `clear_frames`), timing helpers (`duration`, `fps`,
    `frame_time_nanos`), and `validate()`.
- **Zero-Allocation Streaming Parser (`stream.blood`):**
  - `BvhStream` (`next_joint`, `read_motion_header`) and `FrameCursor`
    (`next_value`, `read_frame_into`, `finish`) proven under
    `@budget(max_heap_allocs: 0)`.
  - Supports case-insensitive keywords, `\r\n`/`\n`/tabs, freeform multiline
    formatting, joint names with spaces or colons, multiple `ROOT` hierarchies,
    `CHANNELS 0`, and leaf/root `End Site` blocks.
- **Owned Parser (`parser.blood`):**
  - `parse_bytes`, `parse_str`, `parse_bytes_with_limits`, `parse_str_with_limits`,
    `parse_hierarchy`, and `Bvh.from_*` built directly over `BvhStream` + `FrameCursor`.
- **Forward Kinematics & Geometry (`kinematics.blood`):**
  - `eval_pose_world`, `eval_pose_from_values`, `eval_rest_pose` composing Euler
    rotations in each joint's exact declared channel order.
  - `BoundingBox`, `compute_frame_bounds`, `compute_animation_bounds`,
    `bone_length`, and `skeleton_total_bone_length`.
- **Canonical Writer (`writer.blood`):**
  - `BvhWriter`, `WriteOptions`, `IndentStyle`, `LineEnding`, `to_bvh`,
    `to_bvh_with`, and `to_bvh_bytes`.
- **Verification Suite (`parser_tests.blood`, `kinematics_tests.blood`, `property_tests.blood`):**
  - 28 BIR VM tests covering unit, integration, upstream parity, freeform
    formatting, forward kinematics, Euler order sensitivity, writer round-trips,
    `@budget(max_heap_allocs: 0)` proofs, `std.Tape` property tests, and zero-trap fuzzing.
